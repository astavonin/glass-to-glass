---
date:
  created: 2026-12-21
tags:
  - encode
  - libx264
  - ffmpeg
  - libcamera
  - thermal
  - raspberry-pi
---

# What software encode costs on a Raspberry Pi 5

The Raspberry Pi 5 has no hardware video encoder. Whatever the codec, H.264 or HEVC, every stream this board sends is encoded in software (libx264 on this page) on the same four Cortex-A76 cores that also run capture, the network stack and whatever you wanted the board for in the first place. So before putting cameras on it, I wanted three numbers: what encoding costs, how many streams fit, and what breaks first when they don't.

My first answer came from `testsrc2`. Two synthetic 1080p30 streams into libx264, measure the CPU, done: it's the benchmark everyone runs, because it needs no camera and gives the same answer every time. When I finally ran the real path, two CSI cameras through the ISP into the same encoder with the same settings, the synthetic method turned out to overstate it by 1.7 to 1.8 times. Same encoder, same preset, same thirteen x264 fields in the stream. Most of that gap is still unexplained. I come back to it near the end, because it matters more to people who benchmark than to people who build.

Everything below was measured on a Raspberry Pi 5 Model B Rev 1.1, kernel `6.12.47+rpt-rpi-2712`, rpicam-apps 1.9.1 on libcamera `v0.5.2+99-bfd68f78`, ffmpeg 7.1.2, with the stock fan running unless I say otherwise and nothing plugged into USB[^bench].

!!! note "Two ways to count CPU"

    The **busy share** is the fraction of time the four cores weren't idle, all four averaged together: what `top` would tell you, divided by four. Its catch is that it doesn't say how fast the cores were running. The `ondemand` governor moves them between 1500 and 2400 MHz on its own, so 30% busy at 1800 MHz and 30% busy at 2400 MHz are different amounts of work.

    The **scaled share** fixes that by multiplying the busy share by the mean clock over 2400 MHz. It's the share of what the board can do flat out, and it's the number that compares across runs. Unless a figure says busy, every CPU percentage on this page is a scaled share. [Two cameras](#what-two-cameras-cost) shows a run where the two disagree.

| Question | Answer, on these scenes |
| --- | --- |
| Two CSI cameras, 1080p30, libx264 `ultrafast` | 24.5–26.8% of the CPU one day, 37.5% the next |
| Paced 1080p30 encodes of a camera clip that keep pace, one 20 s run | 4 for one scene, 3 for the other |
| The same cameras beside four such encodes | 447 and 354 of 600 frames, nothing in any log |
| Decoding 1080p30 next to it | HEVC in hardware 0.6% per stream, H.264 in software 4.9% |
| Heat with the fan running | 63.7 °C peak at full load for 300 s, no throttle bit |
| Heat with the fan held off | soft-limit bit after 355 s, 84 °C after 432 s |

## There is no encoder

Not a slow one, not a hidden one behind a vendor ioctl. None. Of the 33 V4L2 video nodes on this kernel, 32 belong to the camera front end and the ISP back end, and the last one is a decoder:

```text
     16 pispbe not-m2m capture-codecs=none output-codecs=none
     16 rp1-cfe not-m2m capture-codecs=none output-codecs=none
      1 rpi-hevc-dec m2m capture-codecs=none output-codecs=S265
m2m nodes with a codec format on the capture queue (encoders): 0
m2m nodes with MJPG or JPEG on the output queue (JPEG decoders): 0
device-tree nodes naming a codec, JPEG, H.264, HEVC or encoder block:
/axi/codec@800000 -> brcm,bcm2712-hevc-dec raspberrypi,hevc-dec
```

That's a sweep of every `/dev/video*` node's formats on both queues, plus every device-tree node whose compatible string mentions a codec. An encoder would be a memory-to-memory node with H.264 or HEVC on its capture queue. There isn't one, and the device tree doesn't describe one either. I'm spelling this out because "the Pi 5's V4L2 M2M encoder" keeps turning up in blog posts and generated answers. This board doesn't have one.

The second line of absence matters if you were planning a USB webcam: no node takes MJPEG or JPEG, so a webcam's compressed stream gets decoded on the CPU too. And the one decoder speaks `S265`, HEVC slice data, which is why the decode section further down is about HEVC.

## What two cameras cost

The camera path is `rpicam-vid`, the ISP, and libx264 through rpicam-apps' libav encoder:

```bash
rpicam-vid --camera 0 -n -t 20000 --width 1920 --height 1080 --framerate 30 \
  --codec libav --libav-video-codec libx264 --low-latency -o cam0.mkv
```

`--low-latency` is what makes this a sensible live setting. It picks preset `ultrafast`, tune `zerolatency`, four slices and one reference frame ([`libav_encoder.cpp:82-112`](https://github.com/raspberrypi/rpicam-apps/blob/6782818adcb8b5559c2657bb144e78d69607681f/encoder/libav_encoder.cpp#L82-L112)), and the stream says the same thing back:

```text
cabac=0 ref=1 deblock=0:0:0 me=dia subme=0 trellis=0 threads=4 sliced_threads=1 slices=4 bframes=0 keyint=30 rc=crf crf=23.0
```

Constrained Baseline, CRF 23, a keyframe every second. Both cameras, the IMX708 Camera Module 3 and the IMX477 HQ Camera, run at 1080p30 at the same time, and I measured three 20 s runs back to back:

| Run | Busy share | Mean clock | Scaled share |
| --- | --- | --- | --- |
| 1 | 34.3% | 1873 MHz | 26.8% |
| 2 | 31.9% | 1848 MHz | 24.5% |
| 3 | 30.8% | 2086 MHz | 26.8% |

Look at run 3. Lowest busy share of the three, and it's tied for the most expensive. The `ondemand` governor happened to spend 43% of that window at 2400 MHz, so the same work took a smaller slice of faster cycles. That one run is the whole case for scaling.

For scale, the two cameras running with no encoder, frames thrown at `/dev/null`, cost 1.7%. I didn't count delivered frames on that run, so read it as the cost of two capture processes running rather than proof that both streamed, but it's enough to say the encoder is essentially all of the bill.

The more important lesson came a day later. Same board, same command, same cameras:

| Day | Scaled share | IMX708 stream | IMX477 stream |
| --- | --- | --- | --- |
| First day | 24.5–26.8% | 2.30–2.41 Mbit/s | 5.51–7.75 Mbit/s |
| Next day | 37.5% | 4.82 Mbit/s | 16.57 Mbit/s |

At CRF the encoder spends bits on whatever the scene gives it, and the second day's scenes gave it two to three times as much. The CPU followed. The cameras didn't move, so I think it could be the light: a dimmer room means more sensor gain, more noise, and noise is exactly what an encoder can't predict from the previous frame. But I didn't record exposure or gain on either day and I don't remember what the room looked like, so that's a guess. I'm not going to turn two days into a rule about content, but I'd stop quoting any CPU figure for software encode as if it belonged to the board. It belongs to the scene. Your 1080p30 is not my 1080p30.

??? note "Where the missing 11 frames go"

    Every 20 s camera run delivers 587 to 589 frames instead of 600, alone or paired, so it isn't the encoder falling behind. It's startup.

    With libcamera's debug log on, the IMX708's first sensor frame starts 150 ms after capture start and the last one 20009 ms after it: 597 frames start inside the run, so 3 slots never had a frame at all. Of the 597, libcamera marks the first 7 as startup frames, and rpicam-apps ignores any frame not marked successful ([`rpicam_app.cpp:1133-1135`](https://github.com/raspberrypi/rpicam-apps/blob/6782818adcb8b5559c2657bb144e78d69607681f/core/rpicam_app.cpp#L1133-L1135)). The log's first encoded frame follows `Frame start 7`. That leaves 590, and the file holds 589. One started frame goes missing and I can't tell you which one. The IMX477 works out the same way with a 207 ms start: 4, 7 and 1.

    The 7 is AGC and AWB convergence. The Raspberry Pi IPA takes the larger of the two algorithms' convergence frame counts, each raised by the mistrusted-frame count when it isn't zero ([`ipa_base.cpp:345-389`](https://github.com/raspberrypi/libcamera/blob/bfd68f786964636b09f8122e6c09c230367390e7/src/ipa/rpi/common/ipa_base.cpp#L345-L389)), and logs it:

    ```text
    Startup frames: 7 Invalid frames: 0
    ```

    Two cameras together lost at most one frame more than each alone, but that's one solo run per camera, a comparison rather than a bound. The largest gap between consecutive packet timestamps was 34.0 ms in every file against a 33.3 ms frame period, so nothing in the middle of the runs looks like a lost frame either. I haven't shown that those timestamps follow the sensor's frame spacing, though, so treat the gap as what the file says, not what the sensor did.

## How many encodes fit

Cameras are a bad instrument for a stream-count sweep: there are two of them, and as the last section showed, the scene changes under you. So for the count I recorded 300 raw frames, 10 s of each camera's scene, and ran one sweep per clip: N separate `ffmpeg` processes, all encoding the same clip at the same time with the same x264 settings, looped to 20 s and paced at 30 fps by `-re`. N went up by one until a stream fell behind. Nothing else ran on the board, no cameras either, and the encoders shared all four cores (each libx264 runs four slice threads, and the scheduler puts them wherever it likes):

```bash
ffmpeg -re -stream_loop -1 -f rawvideo -pix_fmt yuv420p -video_size 1920x1080 -framerate 30 -i imx708.yuv -t 20 \
  -c:v libx264 -preset ultrafast -tune zerolatency -crf 23 -g 30 -slices 4 -progress p1.txt out1.mkv
```

The pass mark is the **final speed**, the last `speed=` that ffmpeg writes to `-progress`. Because `-re` paces the input, a stream that keeps up finishes near 1.00x however much CPU is spare (1.02x, in practice). It's a pass/fail reading, not a margin. Below 1.00x the stream took longer than its own duration.

| N | IMX708 clip (5.65 Mbit/s), scaled share | final speed | IMX477 clip (17.93 Mbit/s), scaled share | final speed |
| --- | --- | --- | --- | --- |
| 1 | 14.1% | 1.02x | 17.9% | 1.02x |
| 2 | 38.1% | 1.02x | 48.3% | 1.02x |
| 3 | 62.6% | 1.02x | 75.0% | 1.02x |
| 4 | 87.6% | 1.02x | 91.4% | 0.906–0.921x |
| 5 | 94.6% | 0.863–0.873x | | |

So the answer is a total for the whole board, not per core and not per type: four concurrent 1080p30 encodes of the IMX708 scene, or three of the busier IMX477 scene. I didn't run a mix of the two clips; on these figures a mix should land between them. Both edges are closer than the final speeds make them look: at N = 4 on the IMX708 clip one stream's progress dipped to 0.794x mid-run before catching up, and at N = 3 on the IMX477 clip the lowest reading was 0.997x. Another fresh IMX708 clip, captured for the decode runs below, also kept four on pace at 80.1% and fell behind at five. Each count is one 20 s run. That's what one run did, not a sustained capacity, and I wouldn't plan for the edge.

Notice what didn't happen at the first count that fell behind. **Every stream still delivered 600 of 600 frames.** ffmpeg's stderr held one line per stream, the harmless `Estimating duration from bitrate` notice from the raw demuxer, and nothing about drops, duplicates or lateness. The kernel log gained nothing. `get_throttled` read `0x0` before and after. The overload is visible in exactly one place, the speed, and a file-based pipeline would happily take longer than 20 seconds to write 20 seconds of video and report success.

For a sense of what a hardware encoder buys, the [Orange Pi 6 Plus](../npu-gpu/vpu-parallel-sessions.md) kept 18 paced 1080p30 H.264 sessions on schedule over ten seconds of video, with its VPU clock pinned[^opi6]. That test fed GStreamer's `v4l2h264enc` from a synthetic `videotestsrc`, the very kind of source this page is about to distrust, and libx264 `ultrafast` isn't the VPU's encoder at the VPU's quality. None of those differences closes four against eighteen. And the bigger difference is where the work lands: the Orange Pi does it on a separate engine, while here the encodes are the CPU.

## What fails first, and how quietly

Three things go wrong on this board under encode load, and none of them announces itself.

### The cameras lose frames, and nobody tells you

This is the one I'd build around. I ran the two cameras on the same command as before, three ways, 20 s each:

| Beside the cameras | Board | IMX708 | IMX477 | Largest gap |
| --- | --- | --- | --- | --- |
| nothing | 37.5% scaled | 589 / 600 | 588 / 600 | 34.0 ms |
| four `openssl speed sha256` processes | 99.9% busy at 2400 MHz | 589 / 600 | 587 / 600 | 34.0 ms |
| four paced libx264 encodes of a clip | 95.6% busy at 2400 MHz | **447 / 600** | **354 / 600** | 100.0 ms |

A four-core SHA-256 burn pinned the board flat and the cameras didn't notice. Four clip encodes put slightly less load on it and the IMX477 lost 41% of its frames. The clip encodes themselves fell to 0.82–0.83x. And the logs:

```text
camera 0 imx708: 447/600 frames, largest frame gap 100.0 ms, 3.13 Mbit/s; log 32 lines, matching drop 0, underrun 0, overrun 0, error 0, late 0
camera 1 imx477: 354/600 frames, largest frame gap 100.0 ms, 9.47 Mbit/s; log 33 lines, matching drop 0, underrun 0, overrun 0, error 0, late 0
kernel log: 2 new lines; get_throttled 0x0 before, 0x0 after
```

The two kernel lines are the `Using a link rate of 900 Mbps` notices the unloaded run printed too. Nothing in rpicam-vid, nothing in the kernel, no throttle bit. I don't know why encodes starve the cameras and a burn doesn't. The burn and the encodes differ in more ways than CPU time (memory traffic, cache footprint, thread count), and I measured none of them, so I'm not going to guess. What I'd take from it is operational: **count the frames in the camera's output**, because nothing else will tell you, and don't put more encode work beside live cameras than the stream-count table above says fits on its own.

### Encodes fall behind while delivering every frame

Covered above, and worth one more sentence because it's the same trap in a different place: frame counts and logs stay clean, and the final speed is the only signal. If your pipeline doesn't watch it, it doesn't know.

### Heat, with and without the fan

With the stock fan running, there's no story. Four paced encodes plus four SHA-256 processes held the board at 99.1% busy at 2400 MHz for 300 seconds. The SoC peaked at 63.7 °C, the fan never went past state 2 of its 4, the Arm clock never read below 2400 MHz, and `get_throttled` never set a bit. Raspberry Pi says the Arm cores start throttling between 80 and 85 °C[^thermal]. The fan keeps this load more than 16 °C short of that.

Without the fan it's a different board, and getting there took a detour. The CPU thermal zone offers one policy, `step_wise`, and refuses `user_space`:

```text
zone cpu-thermal, policy step_wise, available policies: step_wise; fan trips 50000 60000 67500 75000 mC, hysteresis 5000 mC, critical trip 110000 mC
write user_space to the policy: tee: /sys/class/thermal/thermal_zone0/policy: Invalid argument; policy now step_wise
```

But the four fan trip points are writable. Raised to 85–88 °C, they kept the fan at state 0 and 0 rpm for the whole run; after a 300 s run, writing them back had the fan at state 1 five seconds later. I ran the same load with a 600 s limit and a watchdog that stops everything at 84.0 °C, a degree short of the vendor's limit:

| Time | SoC | `get_throttled` |
| --- | --- | --- |
| 60 s | 64.2 °C | `0x0` |
| 301 s | 79.0 °C | `0x0` |
| 315 s | 80.1 °C, the first sample at 80 °C or above | `0x0` |
| 355 s | 79.0 °C | `0x80000`, soft limit has occurred |
| 378 s | 80.7 °C | `0x80008`, soft limit active |
| 432 s | 84.0 °C, watchdog stops the load | |

Two things in there surprised me. The soft-limit bit didn't set at 80 °C: six samples read 80.1–80.7 °C with nothing set before it appeared. And once it was active, the two clock readings disagreed. `vcgencmd measure_clock arm` dipped as low as 2311 MHz, 3.7% under maximum, while cpufreq's own residency put 100% of the window at 2400 MHz. cpufreq's accounting didn't reflect the firmware's soft limit at all. So a scaled share measured in a window like that uses a clock the cores weren't running at, and anything you compute from cpufreq on a hot board flatters it. No frequency-capping or throttled bit ever set up to 84 °C, and the four encodes were at 0.985–1x when the watchdog stopped them. What happens at 85 °C I didn't measure, deliberately.

So: six minutes without a fan to the first throttle bit at full load, and the encodes still keep pace when it arrives. Keep the fan anyway.

## Adding decode and transcode

The decoder is easy to miss, because ffmpeg's obvious route to it doesn't work. Both V4L2 wrappers fail to open:

```text
[hevc_v4l2m2m] Could not find a valid device
[hevc_v4l2m2m] can't configure decoder
[vist#0:0/hevc] [dec:hevc_v4l2m2m] Error while opening decoder: Invalid argument
```

`h264_v4l2m2m` fails the same way. The route that works is `-hwaccel drm`, which drives the stateless HEVC decoder: the debug log says `Hwaccel V4L2 HEVC stateless V4`, picks `drm_prime` frames, and the node it opens belongs to `rpi-hevc-dec`. Hand it H.264 under the same flag and it logs no hwaccel line, picks no `drm_prime` format and decodes anyway, on the CPU, because there is no H.264 decoder for it to find.

So I gave decode two legs: an HEVC encode of a camera clip through `-hwaccel drm`, and an H.264 encode of a fresh clip decoded in software. Both files were encoded once by software on the board, so neither is a camera path, and everything is paced at 30 fps to ffmpeg's null muxer.

| Paced 1080p30 decode, median of three runs | One stream | Two streams |
| --- | --- | --- |
| HEVC through `-hwaccel drm` | 0.6% | 3.6% |
| H.264 in software | 4.9% | 9.9% |

The hardware path is nearly free, and its 600 frames hash to the same MD5 as a software decode of the same file. Software H.264 isn't expensive either.

Next to encodes, decode costs roughly what it costs alone. Two decode legs beside two encodes came to 1.00–1.11 times the sum of the same legs run separately for HEVC and 1.11–1.23 for H.264, though the H.264 encodes-alone baseline ran at a lower clock than the mixed runs, so part of that excess is the scaled share's clock assumption showing. The interesting result is at the top. Four encodes alone keep pace. Add one decode leg and they still do. Add two and, in every run in both start orders, **the four encodes fall below 1.00x while the decodes stay at 1.03x**: 0.952–0.989x with HEVC legs, 0.932–0.97x with H.264. The decodes win the contention and the encodes lose it, whichever starts first.

Chains are a decode feeding libx264 in the same process, `-re -hwaccel drm -i in.mp4` followed by the same x264 options, so a transcode with nothing in between. One and two HEVC chains cost 13.8% and 38.9%, 0.95 and 0.91 of their legs run separately; one and two H.264 chains cost 17.3% and 50.1%. How many keep pace:

| Clip | Raw encodes | HEVC hardware decode → libx264 | H.264 software decode → libx264 |
| --- | --- | --- | --- |
| HEVC decode clip | | 3 on pace, slowest of 4 at 0.987x | |
| H.264 decode clip | | | 3 on pace, slowest of 4 at 0.881x |
| one fresh clip, all three sweeps | 4 on pace, 5 at 0.921–0.938x | 4 on pace, 5 at 0.85–0.862x | 3 on pace, 4 at 0.877–0.897x |

On the fresh clip the hardware decoder bought one extra chain over software decode. On the other two clips, each its own capture, both kinds stopped at three. One extra stream on one clip out of three is what the hardware decoder is worth to a transcode on this board, and the 0.987x against 0.881x at four tells you which side is nearer the edge. Across all 112 decode and chain runs, 17 of them with something falling behind, the logs, the kernel and `get_throttled` stayed as clean as everywhere else.

## Why your benchmark will disagree

If you only want the sizing, skip to the next section. This one is for whoever measures this board next and gets a different number.

Here's the synthetic method, re-run with the camera path's preset, tune, slices, CRF and GOP:

```bash
ffmpeg -re -f lavfi -i testsrc2=size=1920x1080:rate=30,format=yuv420p -t 20 \
  -c:v libx264 -preset ultrafast -tune zerolatency -crf 23 -g 30 -slices 4 s1.mkv
```

Two of those cost 44.7% at a mean 2379 MHz, both delivered 600 of 600 frames at 15.83 Mbit/s, and the stream carries the same thirteen x264 fields as rpicam-vid's. Against the cameras' 24.5–26.8% that day, it's 1.7 to 1.8 times too high.

The obvious suspect is frame synthesis. It isn't, or not much of it. Two `testsrc2` sources with no encoder cost 4.7%, two cameras with no encoder 1.7%, so synthesis explains 3 of the 17.9–20.2 points of excess. The other 14.9–17.2 points are unattributed, and there's no shortage of candidates: a different program driving libx264, a different clock (2379 MHz against 1848–2086), and two to seven times the bits of that day's camera scenes. The full option strings differ in one field as well, `chroma_me=0` in rpicam-vid's encoder against `chroma_me=1` in ffmpeg's, because rpicam-apps sets `me_cmp = 1` to turn chroma motion estimation off. I didn't separate any of them.

And it doesn't always overstate. At identical ffmpeg options, two paced streams cost 38.1% for the IMX708 clip at 5.65 Mbit/s, 44.7% for `testsrc2` at 15.83, and 48.3% for the IMX477 clip at 17.93. The busy camera scene cost more than the synthetic one (`testsrc2` ran a day before the clips). Three sources line up the same way by cost and by bitrate, which is suggestive and nowhere near a law. What I'd say with confidence is narrower: `testsrc2` is one scene, and it's someone else's.

The other two ways to disagree with me are already above. A busy share without its clock reads backwards across runs, and the same cameras on the same command cost half as much again a day later. Measure your own scene, scale by the clock, and quote both.

## Sizing a pipeline on it

Measure your scene's scaled share per stream at your settings, because mine won't transfer. On these scenes one `ultrafast` 1080p30 stream costs 14 to 18% of the board and the CPU keeps four paced encodes on pace at best, three on a busy scene. Leave the cameras well clear of that, since past it they drop frames silently, and watch two numbers in production that nothing else will report: frames in the camera's output and ffmpeg's speed. Decode HEVC through `-hwaccel drm` if you control the format; it's close to free. And keep the fan on, because without it this load reaches the soft limit in six minutes and cpufreq stops telling you the truth about the clock.

What I haven't measured is most of what a real deployment adds. Every run here is 20 s, apart from the heat runs at 300 and 432 s, so nothing is sustained. No frame crosses a network: outputs went to local files or a null muxer. HEVC encode isn't here, since only software could do it. And the USB webcam from my older notes isn't either. With no JPEG decoder on this board its MJPEG has to be decoded on the CPU on top of the encode, which is exactly the load the camera-starvation result says to be careful with, but I had no webcam attached for these runs and won't carry its numbers over. Latency is the one that matters most for glass-to-glass, and none of these throughput runs measures it: that's the next measurement on this board.

[^bench]: Four Cortex-A76 cores under one cpufreq policy, `ondemand` governor stepping 1500–2400 MHz in 100 MHz steps; the stock PWM fan with four speed states above off; `lsusb` shows only the root hubs. The busy share is 1 − (Δidle + Δiowait) / Δtotal over the aggregate `cpu` line of `/proc/stat`, measured from 5 s to 17 s after the processes launch, and counts every process on the board. The scaled share multiplies it by the mean clock from cpufreq's `time_in_state` residency over the same window, divided by 2400 MHz.
[^opi6]: [Video encode and decode on the Orange Pi 6 Plus](../npu-gpu/vpu-parallel-sessions.md#live-streams), "Live streams". At 20 sessions that test fell about 1.4 s behind.
[^thermal]: [Frequency management and thermal control](https://github.com/raspberrypi/documentation/blob/691dd2728542b8fe9942d92e195616a04547ee27/documentation/asciidoc/computers/raspberry-pi/frequency-management.adoc), Raspberry Pi documentation: "When the core temperature is between 80°C and 85°C, the Arm cores will be progressively throttled back." The `get_throttled` bit meanings are in the [vcgencmd section](https://github.com/raspberrypi/documentation/blob/691dd2728542b8fe9942d92e195616a04547ee27/documentation/asciidoc/computers/os/graphics-utilities.adoc).
