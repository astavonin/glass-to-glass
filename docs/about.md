# About

Alexander Stavonin. I measure things and publish what the measurements say, including when they contradict what I published earlier.

The thread running through this site and the [Go Optimization Guide](https://goperf.dev) is the same one: performance claims are cheap, and almost nobody re-runs them. Here that means a Raspberry Pi 5 and an Orange Pi 6 Plus on a desk, the date and kernel in every result, and a command you can run yourself. Corrections stay visible with their own date rather than being quietly edited away — that convention exists because it has already caught me more than once, and the pages say so where it happened.

Architecture, distributed systems and automotive, mostly C++ and Go, for about twenty years. The [CV](https://docs.google.com/document/d/1B6FkmPzpCt1JsvCKw_fOGAZDPGMYh91Rvph19mPAgjQ/preview) has the detail.

I am on [LinkedIn](https://www.linkedin.com/in/astavonin/) and [GitHub](https://github.com/astavonin). [sysdev.me](https://sysdev.me) is the other venue — shorter, faster, less finished; a finding usually lands there first and moves here once it has been measured and cross-linked, leaving a redirect behind rather than a copy.

## Other projects

**[Go Optimization Guide](https://goperf.dev)** — free and open in English, source on [GitHub](https://github.com/astavonin/go-optimization-guide). Memory and the heap/stack split, goroutine scheduling, data structure choice, atomics and profiling — built around a single gRPC/TLS/HTTP-2 service taken through rising load, rather than around microbenchmarks.

**[Высокопроизводительный Go. Руководство по оптимизации](https://bhv.ru/product/vysokoproizvoditelnyj-go-rukovodstvo-po-optimizatsii/)** — the Russian translation of that guide. БХВ, 2026, 256 pages, ISBN 978-601-12-9654-0.

## Corrections

If something here is wrong, I would rather know. The fastest route is an issue on the [site repository](https://github.com/astavonin/glass-to-glass/issues); a measurement that contradicts one of mine is the most useful thing you can send, particularly if it names the board, the kernel and the command.
