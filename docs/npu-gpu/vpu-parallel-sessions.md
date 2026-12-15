---
date:
  created: 2026-12-15
tags:
  - vpu
  - v4l2
  - encode
  - decode
  - devfreq
  - orange-pi
---

# Video encode and decode on the Orange Pi 6 Plus: capacity, sessions and the clock governor

A month ago I was sure this VPU could decode exactly one stream at a time, and I had a table to prove it. One GStreamer HEVC decode ran fine. Start two and one of them froze for good: no error, nothing in `dmesg`, and the driver's scheduler cheerfully listing the frozen session as healthy. Three decodes, two frozen. Put a decode next to a couple of encodes and the decode froze too. That looked like a hardware limit, so I wrote it down in my notes on this board as "decode serialises" and moved on to more interesting things.

It wasn't a hardware limit. It was this:

```bash
gst-launch-1.0 -q filesrc location=/opt/video_h265.mp4 ! qtdemux ! h265parse ! v4l2h265dec ! fakesink sync=false
```

When I finally ran it again, three times per session count instead of once, it stalled two times out of three with *one* session. Nothing concurrent about that. Two sessions produced the same "one passes, one stalls" I had blamed on concurrency, which is roughly what you get from tossing twice a coin that lands heads one time in four. Meanwhile the board's reference V4L2 client, `mvx_decoder`, ran one, two and three decodes side by side on the same board, minutes apart, and got every byte right every time. One draw per count was all it took to turn a flaky GStreamer element into a hardware spec.

The same notes said encode scales to about 18 streams. That part survived, more or less, and this page is mostly about what the "more or less" hides: how many sessions the VPU on the CIX P1 runs, how much it encodes and decodes, and what moves those numbers when you plan a video pipeline around it. Unless I say otherwise, every figure below comes from the board's reference V4L2 clients driving V4L2 directly, with every output compared byte for byte against a single-session reference[^method]. The camera side is a different story, which [the ISP article](isp-architectures.md) covers, and capture runs out long before the encoder does.

## Four slots, more sessions

A session here is one open encode or decode stream: one `open()` of `/dev/video0` or `/dev/video1` with its own state. The VPU holds a fixed number of sessions in hardware at a time, each in a slot the driver calls an LSID[^lsid], and it reads how many slots it has from a register called `NLSID` when the module loads ([`mvx_hwreg.c:559`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/dev/mvx_hwreg.c#L559)). On this board it's 4, and the driver says so at boot:

```text
MVX dev: Linlon v5276 identified. cores=4, nlsid=4, id=0.
```

That number looks like a session limit. It isn't. When a session has work and all four slots are taken, the scheduler looks for a slot whose session no core is currently working on, saves that session's slot registers, hands the slot to the waiting session and restores the old one later ([`mvx_scheduler.c:62-86`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/dev/mvx_scheduler.c#L62-L86) picks the slot, [`mvx_lsid.c:222-227`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/dev/mvx_lsid.c#L222-L227) saves its registers and [`mvx_lsid.c:150-192`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/dev/mvx_lsid.c#L150-L192) writes them back). It's context switching in the driver, over four hardware contexts. The scheduler's debugfs file shows the state. At idle it looks like this:

```text
$ sudo cat /sys/kernel/debug/amvx_dev0/sched
Core LSID                     : 0000ffff
Job queue                     : 0f0f0f0f

scheduled:
   LSID                       : 0
   LSID                       : 1
   LSID                       : 2
   LSID                       : 3
pending:
```

Start eight encodes and each `LSID` line gets one `Client session` under it, while the other four sessions sit under `pending:`. Nothing ties a waiting session to a particular slot: it takes whichever slot goes idle first, and the session it displaces gets back in the queue the next time it has work. I pushed it to 24 concurrent encodes and 16 concurrent decodes, across four runs and two reboots, and every output was byte-identical to its sequential reference.

Two details of how a session gets there matter for sizing. Opening a node doesn't claim a slot: `open()` sets up the session and its default formats, but takes no LSID and joins no queue. That happens at `STREAMON`, which asks for the firmware for the session's codec ([`mvx_session.c:4077-4079`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/if/mvx_session.c#L4077-L4079)); once it's loaded, the session registers with the scheduler ([`mvx_session.c:3043`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/if/mvx_session.c#L3043), registration at [`mvx_session.c:3075`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/if/mvx_session.c#L3075)). And `/dev/video0` and `/dev/video1` are two faces of one device. One function registers both nodes on the same V4L2 device ([`mvx_ext_v4l2.c:174-197`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/if/v4l2/mvx_ext_v4l2.c#L174-L197)), every session from either node registers through the same device context and its one scheduler ([`mvx_dev.c:355-380`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/dev/mvx_dev.c#L355-L380)), so every streaming session, decode or encode, waits in the same queue for the same four slots ([`mvx_scheduler.c:623-651`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/dev/mvx_scheduler.c#L623-L651)).

![Decode and encode sessions from both video nodes enter one shared pending queue at STREAMON and take any free or idle slot of the four](img/vpu-scheduler.svg)

The `Core LSID` line in that file is the register behind the "is anyone working on this slot" check: one 4-bit field per core, holding the slot that core is busy with right now. It's tempting to read it as occupancy, and it isn't one. I've seen it read `00000000`, all four cores on slot 0, while four sessions held slots. Count the `Client session` lines under `scheduled:` instead.

## How much it encodes and decodes

The two V4L2 nodes don't support the same codecs. Decode covers more of them than encode does:

| Codec | Decode (`/dev/video0`) | Encode (`/dev/video1`) |
| --- | --- | --- |
| H.264, HEVC, VP8, VP9 | yes | yes |
| JPEG, Motion-JPEG | yes | yes |
| AV1 | yes | no |
| MPEG-2, MPEG-4 Part 2, H.263 | yes | no |

The batch throughput numbers below are 1080p, H.264 for encode and HEVC for decode, on one 300-frame clip. The live test uses a synthetic source instead, and I'll say so where a figure comes from somewhere else.

### What "aggregate" means here

The capacity test starts N encode sessions at once and lets each one push its 300 frames through the VPU as fast as it will take them. Nothing paces the input. Aggregate fps is every frame from every session, divided by the time until the last session finishes. Each session is its own process, so that time also includes starting it, opening the device and tearing down, a cost a real pipeline pays once. I didn't measure that cost for encode. Decode's is 60 to 90 ms per process, which would be a couple of percent of a run of several seconds, as from six sessions up, and a large share of a single session's 0.6 s; I'll come back to it. That's the only honest number this setup produces, because all N sessions share the same four slots and the speed of any one of them says little.

From six sessions upward the aggregate sits at about 525 fps and stops moving. Divide by 30 and you get roughly 17.5, which is where I'd be tempted to write "17 streams". But look at what that means per session at 24: 525 fps shared 24 ways is about 22 fps each. All 24 sessions completed, byte-exact, at an average that couldn't have kept 30 fps. So 17.5 is the engine's total capacity expressed in 1080p30 units, a frame-rate equivalent, and it says nothing yet about live streams. A real camera hands over a frame every 33 ms, each frame has a deadline, and a batch run hides everything that happens to that deadline.

For calibration: Orange Pi's spec list, as relayed by CNX Software, rates the encoder at 8Kp30[^rating]. At 7680×4320 that's about 1.0 Gpixel/s, and 525 fps at 1080p is 1.09 Gpixel/s, so the rating holds up.

### Live streams

To get an answer for live streams I ran a second test that paces every session at a real 30 fps. It counts how late the encoder gets and how long each frame spends crossing it, from the frame entering the encoder to the encoded frame leaving it. This one test runs through GStreamer (`videotestsrc ! v4l2h264enc`), because it needed a live source and per-frame timing. That subgraph is the GStreamer encode path that works reliably on this board: all 532 sessions in the test completed every frame.

With the VPU clock pinned (the next section explains why that matters), 18 sessions stay on schedule and 20 fall about 1.4 seconds behind over ten seconds of video. 18 × 30 is 540 fps, which is slightly above the batch maximum, so 18 sits right at the edge, and ten seconds is too short to show a drift of a percent or two. I plan for 17.

Keeping up and being fast are two different questions, though:

| Live 1080p30 sessions, clock pinned | Typical encoder latency | In frames at 30 fps | Frames slower than one frame period |
| --- | --- | --- | --- |
| 1 | 6 ms | 0.2 | almost none |
| 8 | 19 ms | 0.6 | about 5% |
| 12 | 34 ms | 1 | about half |
| 18 | 65 ms | 2 | nearly all |

**That latency is added delay, on every frame, for as long as the stream runs.** At 12 sessions the encoder alone puts a full frame between the camera and whoever is watching; at 18 it's two frames, and the slow ones reach 100 ms, three frames. Nothing is dropped and the stream keeps its rate, so a throughput test never shows it, but it comes straight out of the glass-to-glass budget. (Typical here means the median across sessions of each session's own median.) No session count gets literally every frame through within one frame period; even a single session misses a few in a thousand. If you need about 95% of frames encoded within their own period, plan for about 8 streams, not 17.

Whether that matters depends on where the decision happens. If something on the board looks at the raw frames, a detector on the NPU or a tracker, the encoder isn't in that path at all, and its queue costs you nothing. It matters when the decision is made downstream of the compressed stream: a remote operator steering a robot, an FPV pilot, a server doing inference on what the board sends. A ground robot at 2 m/s moves 13 cm during 65 ms of encode; a car at 50 km/h moves almost a metre, before the frame has even left the board, never mind the network, the decoder and the display. For that kind of system, size for latency first and take the 8-stream answer (or fewer, if 95% isn't enough), or spread the cameras over more than one board.

### Decode

Once it's streaming, one session decodes a 1080p HEVC frame in about 4 ms, which is roughly 250 fps[^decrate]. Four concurrent sessions reach about 464 fps in aggregate. I checked whether the raw output was quietly measuring the NVMe instead of the decoder by re-running the 300-frame decode and the mixed encode-and-decode runs with the output in RAM. The numbers didn't change.

### Bitrate

Every batch encode number above was measured at about 8.8 Mbps, and not because I chose it. The live test doesn't set a bitrate either, and I didn't record the one it got. The driver advertises a 500 kbps constant-bitrate default, but the reference client switches rate control off unless you ask for it, and the encoder then picks its own rate. Few real pipelines run 1080p at 8.8 Mbps, so the obvious question is whether the capacity numbers survive at the bitrate you'd actually use.

They do. At 1 Mbps the encoder writes about a ninth of the bytes and runs at the same speed, and throughput stays flat from 0.5 to 16 Mbps. So the 525 fps ceiling and the stream counts hold whatever bitrate you set. Setting it works too: `constant` mode lands within about 2% of the target and `variable` within about 4%. Two of the client's other modes, `cvbr` and `standard`, crash it before the first frame, so stick to those two.

## The clock governor

One encode session on this board delivers about 346 fps. Four deliver 484, and from six upward it's the 525 above. That curve looks like concurrency filling an engine, and it isn't. Pin the VPU clock and the same sweep reads 515 fps at one session and 527 at 24, within about 2% all the way across (one session may well be the fastest once process start-up is allowed for, but I only measured that start-up for decode, 60 to 90 ms against a 0.6 s run). The rise below six sessions is the clock, and the reason sits in three lines of the driver[^driver]:

[`driver/dev/mvx_dev.c:614-616`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/dev/mvx_dev.c#L614-L616)

```c
stat->current_frequency = scmi_device_get_freq(ctx->opp_pmdomain);
stat->busy_time = ctx->target_freq;
stat->total_time = stat->current_frequency;
```

The kernel's `simple_ondemand` governor sets a clock from busy time over total time. This driver hands it two frequencies instead, and the "busy" one is a clock the driver already decided it wants. Nothing measures how busy the engine is. The wanted clock comes from a load model: each session's frame size times the frame rate it *declared*, looked up in a table[^model]. A session that declares nothing is assumed to run at 60 fps, which at 1080p buys one session 480 MHz, two sessions 600 and four 800. Only around five sessions does the model ask for the full 1.2 GHz. Those are exactly the clocks I measured.

That has three consequences you'll feel.

**Single-session benchmarks understate the engine by about a third.** One unpinned session reaches 33 to 35% less than the same session pinned. Any figure quoted for this VPU from one session on a default setup is a figure about the governor.

**A live stream gets a low clock.** A paced 30 fps stream declares 30 fps and never runs faster, so the model never revises its guess. In the live test the unpinned clock sat at 300 MHz for one session and 800 MHz for eight. Nothing fell behind, but latency paid: 15 ms per frame at one session against 6 ms pinned[^dmesg].

**Every so often the clock falls to the floor for about a second.** In roughly one batch run in six, the VPU spends a second or so at 150 MHz in the middle of a busy encode. At six sessions and up, where a run lasts several seconds, a batch job loses 8 to 13% and you'd shrug. A short run at one to four sessions can lose about 30 to 50%, because the lost second is most of it. Live, at 16 and 18 sessions, the drop hit three of four unpinned runs, and each finished about a second behind its pinned twin with no spare capacity to catch up. The encoder's own latency numbers won't show it, since they only time a frame from encoder input to output; it shows up as the whole run finishing late. It isn't thermal (47 °C peak against a 60 °C trip point), and I haven't pinned down the trigger[^floor].

![Time at each VPU clock for one batch session and for 18 live sessions, governor default versus clock pinned](img/governor-residency.svg)

The figure is the governor's own accounting of how long each run spent at each clock[^transstat]. The single session spends more than half its time below full clock. At 18 live sessions, the unpinned run keeps the same ten seconds at 1.2 GHz, adds 1.3 seconds at the floor and finishes 1.5 seconds late. Most of the pinned run's small overrun is the test itself: the same pipeline with the encoder removed overruns by 0.2 to 0.3 s.

The fix is one line, and it doesn't survive a reboot, so put it with your boot-time tuning:

```bash
echo performance > /sys/class/devfreq/CIXH3010:00/governor
```

Pinned, I saw zero floor drops in 102 measurements, against ten in 48 comparable runs without it, and throughput stayed flat from one session to 24. The one cost I haven't measured is idle power at a held 1.2 GHz, and on a battery-powered device that's the number that decides it.

## Encode and decode together

Running encode and decode at the same time costs less than running them one after the other. With four sessions on each side at 300 frames, four decodes alone take 2.58 s, four encodes alone 2.48 s, and all eight together 3.81 s. That's 0.75 of the sum, and about one and a half times the longer leg on its own. At eight per side, with shorter 60-frame sessions, the mixed run costs about 0.9 of the sum. The ratios held across four runs and two reboots, and moving the decode output from NVMe to RAM changed the 0.75 by one part in a thousand.

For sizing that means two things. Budgeting a pipeline as "encode capacity plus decode capacity" is conservative at the counts I measured. Treating encode and decode as two independent engines is wrong at all of them. They were never two engines in the first place: both nodes feed the one scheduler, the same four slots and the same cores. Why the pair costs less than the sum is the part wall times can't settle. Idle engine time in each leg on its own, memory bandwidth and the CPU side are all candidates, and I can't separate them. And I never ran a connected decode-to-encode transcode chain, so none of this is a transcode number.

## Which software path

GStreamer's `v4l2h265dec` on this board stalls silently, even with one session, and I haven't found the reason. `v4l2h264enc` is better behaved but picky about what feeds it. The same 60 raw frames encode fine from `videotestsrc` with a capsfilter and fail with `not-negotiated` from `filesrc ! rawvideoparse`, and I didn't log the negotiation, so I can't tell you why. The only VA-API backend installed is an AMD `radeonsi` driver in a GPU compatibility directory, nothing that names the VPU, and there's no OMX plugin.

So for anything you need to rely on, drive V4L2 directly, the way the board's reference clients, `mvx_encoder` and `mvx_decoder`, do. Don't hard-code the node numbers either: video0 for decode and video1 for encode is only the order the driver registered them in, so find them by the names the driver gives them, `mvxdec` and `mvxenc` ([`mvx_ext_v4l2.c:175-188`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/if/v4l2/mvx_ext_v4l2.c#L175-L188)), which V4L2 exposes in `/sys/class/video4linux/video*/name`. Both nodes are multi-planar. Every fresh open starts at 64×64 `NM12` on both ports, so set the format explicitly instead of trusting what you read back. And if you measure through GStreamer anyway, remember my "decode serialises": a measurement through one vendor stack is a fact about that stack.

## Sizing a pipeline on it

Pin the clock first, then quote per-session numbers from a pinned run or from six or more sessions. At 1080p that gives about 17 live H.264 streams at 30 fps with roughly 65 ms of encoder latency each, or about 8 if roughly 95% of frames have to be encoded within their own frame period. Encode and decode share the engine sub-additively. And the camera side will run out long before the encoder does.

What I haven't measured is what a deployment actually looks like. That means a camera feeding the encoder end to end, a decode-to-encode transcode chain, live runs at the ceiling long enough to show a percent of drift, and the power cost of pinning. The first one is next, and it's where the glass-to-glass latency budget for this board gets its encode term.

[^method]: The evidence base is four instrumented runs of the same harness across two reboots and an NPU driver upgrade, plus a follow-up session for the pinned-clock, rate-control, live and RAM-output measurements. The batch runs drive V4L2 through the reference clients: throughput figures are medians of three or more repetitions per session count, and every output, encode and decode, is checked by MD5 against a sequential single-session reference (encode references are validated by frame count first, since compressed size isn't predictable). The live test is different. It runs through GStreamer into a null sink, hashes nothing, counts output buffers to confirm every frame arrived, times each frame at the encoder's input and output pads, and has two repetitions per configuration.

[^rating]: [Jean-Luc Aufranc, "Orange Pi 6 Plus – CIX P1 SBC offers up to 64GB LPDDR5 memory, 45 TOPS of AI performance", CNX Software, 15 October 2025.](https://www.cnx-software.com/2025/10/15/orange-pi-6-plus-cix-p1-sbc-64gb-lpddr5-45-tops-ai-performance/) The figure is Orange Pi's, relayed by CNX. I didn't find a primary CIX document, and the pixel conversion assumes 8K means 7680×4320.

[^lsid]: I couldn't find out what LSID stands for. CIX's driver uses it only as a name, and neither Arm's public Mali-V material nor the open-source work on other Mali-V hosts expands it. What the driver does show is what one is: a block of per-slot registers (core limits, the session's own page-table root, interrupt state) that the scheduler saves when a session leaves the slot and restores when it comes back ([`mvx_lsid.h:56-66`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/dev/mvx_lsid.h#L56-L66)).

[^decrate]: The harness times whole decoder processes, so its raw figure (about 237 fps at 300 frames) also pays for process start, device open, buffer setup and teardown, which a real pipeline pays once. Timing the same decode at 60 and 300 frames separates the two: about 60 to 90 ms fixed, about 4 ms per frame. The decode clock wasn't recorded, so treat 250 fps as a floor rather than the engine's ceiling.

[^driver]: CIX's published driver at commit `523663b`. The board's package passes `dpkg -V`, but I can't prove the installed module was built from exactly this tree. What I can show is that the clocks the code predicts are the clocks the board runs at, session count by session count.

[^model]: The model lives in [`mvx_scheduler.c`](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/dev/mvx_scheduler.c#L1028-L1091): macroblocks per frame times declared frame rate, doubled for an encoder ("the performance of encode is half that of decode", says the comment), summed over sessions and looked up in a [six-row table](https://github.com/cixtech/cix_opensource__vpu_driver/blob/523663b7970b5e5cdd583edbe85659827510d285/driver/dev/mvx_dev.c#L165-L172) from 150 MHz to 1.2 GHz. The driver does swap in the measured rate, but only after a 500 ms window and only when it beats the declared one by more than 20%, so a batch encode eventually climbs and a short job is half over by then.

[^dmesg]: Along the way `dmesg` fills with `Invalid frame period from client (1/30). Return 60/1`. It's noise: the check runs on the encoded-output side and stores nothing, while the input side took the 30 fps, as the clock residency shows.

[^floor]: The load model has three ways for a session to report zero demand, and reaching the 150 MHz tier needs every session to report zero at once. That's my best guess at the trigger, not a measurement. One more side effect of pinning: the load model also raises a minimum CPU clock on the VPU's behalf, and pinned it no longer does. VPU throughput didn't suffer for it.

[^transstat]: Two traps if you parse `trans_stat` yourself. The current clock's row is prefixed with `*`, and since the VPU idles at its floor between jobs, a parser that anchors on digits silently drops the 150 MHz row from every reading. I did exactly that once and retracted a correct finding because of it. And after roughly eleven days of uptime the time column grows wide enough to run into the transition count, so reset the counters before each measurement by writing to the file.
