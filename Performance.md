# Performance

What one log call costs, measured on both platforms, and how to measure it yourself.

Measured with `etch_bench` on an AMD Ryzen 7 7800X3D, Release builds: Windows 11 with MSVC 2026 Insiders, and Ubuntu 24.04 with GCC 14.2 under WSL 2 (4 virtual CPUs). These are the costs of one log call on the calling thread, averaged over 200,000 calls, with the measured values stored to a volatile so the optimiser cannot delete them; run it yourself to get your own numbers. "Burst" rows use a ring larger than the run, so they measure the enqueue alone; "sustained" rows use the default ring, so once the worker falls behind the caller waits, which is what an application that logs this hard would pay.

| per call | MSVC | GCC 14 |
|---|---|---|
| Format the message (`std::format`, two placeholders) | about 112 ns | about 77 ns |
| Log to a sink that does nothing | about 145 to 160 ns | about 115 to 140 ns |
| Log below the level | 1 ns | 0 ns |
| Log below the level with fields, `with(level, {...})` form | about 10 ns (the values are still built) | about 10 ns |
| Log to the memory sink | about 200 ns | about 130 to 150 ns |
| Log through the async sink into a text file, burst (ring never fills) | about 175 to 195 ns | about 150 ns |
| Same, sustained with the default 4,096-slot ring (the caller waits whenever the worker is behind) | about 450 to 580 ns | about 390 to 440 ns |
| Same, sustained, JSON file | about 600 ns | about 730 to 925 ns |
| End to end per line including the worker's write, text file | about 460 to 620 ns | about 390 to 450 ns |
| Four threads logging at once into a sink that does nothing, measured inside each thread | about 350 ns (median 255 ns, p99 375 ns) | not yet measured |
| Four threads logging at once through the async sink, measured inside each thread | about 450 to 500 ns | about 360 to 480 ns |
| Four threads, 100,000 lines, 8.3 MB file (the demo) | about 60 ms | about 41 ms |

The sustained rows are the honest ones for an application that logs flat out: the caller cannot outrun the worker for long, so its cost becomes the worker's cost per line. An application that logs in bursts with quiet time between them sees the burst row. The ranges are run-to-run variation on a desktop with other things running.

Most of the gap between the columns is the standard library: libstdc++'s `std::format` costs about half of MSVC's, and that is the largest single item in a call. The rest is the two environments (a VM with four virtual CPUs versus the host), which this benchmark does not separate.

Before the two changes described above the full line took 15.8 µs to format and a synchronous file write 20 µs; the mutex-and-condition-variable queue cost the caller 400 to 600 ns alone and 1.7 µs under four-thread contention.

Since 0.4.0 the benchmark times every call on its own with the cycle counter (fenced reads, with the cost of the reads themselves measured and taken off) and reports the mean, median, 99th and 99.9th percentiles, the worst call and the heap allocations per call. The tail is where a game loop feels a logger: a call to a sink that does nothing has a median near 150 ns and a 99.9th percentile around 10 microseconds on Windows, and every call allocates once (the formatted message). The table above still shows the means from 0.3; it will be redone with all columns on a quiet machine.

Not measured: Clang or libc++, or the console sink (it flushes every line on purpose, so it is bound by the terminal).
