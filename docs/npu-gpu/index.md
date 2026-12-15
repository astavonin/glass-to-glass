# Accelerators

Four pieces of fixed-function silicon sit on one of these boards — an image signal processor, a video codec, a neural accelerator and a GPU — and three of the four are reached only through closed vendor software. Every frame crosses at least one of them.

The pattern repeats: the documentation describes an interface, the driver implements something adjacent to it, and the measurement contradicts both.

## Pages

**[Two ISP Architectures: Pi 5 and Orange Pi 6 Plus](isp-architectures.md)** — the same MIPI camera on two boards: ten captures out of ten on the Pi 5, six out of ten on the Orange Pi with every failure a board reset, and ten out of ten from a USB camera on that same board. The difference is not the silicon. It is that one kernel describes its hardware and the other hands you a private ioctl and a closed daemon that already owns the capture node.

**[Video Encode and Decode on the Orange Pi 6 Plus](vpu-parallel-sessions.md)** — how many sessions the VPU runs, how much it encodes and decodes, and why a throughput curve that looked like concurrency scaling was the devfreq governor ramping the clock. It also retracts a month-old "decode serialises" note that was a GStreamer fault, not a hardware limit.

## The silicon

Measured on an Orange Pi 6 Plus, CIX P1 / CD8180 "Sky1", vendor image on kernel `6.6.89-cix`.

| | What it is | State |
|---|---|---|
| **ISP** | closed vendor daemon owning the capture device, one private ioctl on the sensor subdev, entities registered with zero pads and zero links | measured; compared against the Pi 5's kernel-described stack |
| **VPU** | Linlon v5276 — separate encode and decode engines; the four advertised slots are `NLSID`, a register distinct from `NCORES`, so four is a concurrency window rather than a cap | measured on real content, byte-exact against sequential references at every session count: **24 concurrent encode** sessions and **16 concurrent decode**, with a clean peak of **~525 fps** encode at 1080p — 17.5 frame-rate-equivalent 1080p30 streams, a throughput ratio rather than a paced real-time count. The two engines share one budget **sub-additively** (0.68–0.90× the sum of the legs). Throughput below five sessions is set by the devfreq governor, not the engine |
| **NPU** | Zhouyi V3 — 1 cluster, 3 cores, 4 TECs, 30 TOPS, KMD v5.11.0. Four 1 GiB address windows per ASID, carved by the driver; no per-process MMU, no demand paging, no preemption | measured: MobileNet v2 at **1.7–2.7 ms** with the CPU idle; Gemma 4 E2B at 2.51 GB zero-copy, prefill 47.3 tok/s, decode 15.38 tok/s, 52% of speculative drafts accepted |
| **GPU** | Immortalis-G720 MC10, 10 cores. Vulkan 1.3.296, OpenGL ES, 5 render nodes | present and working; nothing asked of it yet |

Two results change how you design around this hardware. The VPU's four advertised session slots are a concurrency window rather than a cap, so session count is not the thing to plan around — 24 at once is verified byte-exact. The real limit is pixel rate, and encode and decode spend it from a **shared but sub-additive** pool: running both costs 0.68–0.90× the sum of running each alone, so sizing a pipeline as encode-budget-plus-decode-budget is conservative rather than wrong. What has *not* been measured is a connected transcode chain, so no per-transcode figure is claimed here. And the NPU's real win is prefill plus leaving twelve CPU cores free, not raw decode throughput, because decode is bandwidth-bound on the same LPDDR regardless of what runs it.

A third result is a warning about method. Every accelerator here is reached through vendor software, which means "the hardware cannot do this" and "the one stack I tried cannot do this" look identical from outside. The VPU made that concrete: a self-consistent set of measurements said its decoder serialised, and every one turned out to be a fact about GStreamer rather than about the silicon. A second instance followed — the throughput curve that looked like concurrency scaling was the devfreq governor ramping, and normalising for clock removes it entirely.

## Related

- [Video Streaming](../video/index.md) — the pipeline these accelerators sit inside, and the capture path that feeds them.
- [CI](../ci/index.md) — how work on a board that panics gets tested without a person watching it.
