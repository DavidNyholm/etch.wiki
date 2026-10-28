# Performance

What one log call costs, measured on both platforms, and how to measure it yourself.

Measured with `etch_bench` from 0.4.0 on an AMD Ryzen 7 7800X3D with nothing else running, Release builds: Windows 11 with MSVC 2026 Insiders, and Ubuntu 24.04 with GCC 14.2 under WSL 2 (4 virtual CPUs). Every call is timed on its own with the cycle counter (fenced reads; the cost of the reads themselves is measured first and taken off, about 10 ns per sample), 200,000 calls per row, with the measured values stored to a volatile so the optimiser cannot delete them. Each row gives the mean, the median and the 99th percentile on the calling thread, and the heap allocations the call made there. Two runs per platform; where they differed the cell shows the range. Run it yourself to get your own numbers.

"Burst" rows use a ring far larger than the run, so the queue never fills and the row measures the enqueue alone. "Sustained" rows use the default 4,096-slot ring, so once the worker falls behind the caller waits, which is what an application that logs this hard would pay.

| per call, nanoseconds | MSVC mean | median | p99 | GCC 14 mean | median | p99 | allocs |
|---|---|---|---|---|---|---|---|
| Format the message (`std::format`, two placeholders) | 95 | 90 | 120 | 61 | 60 to 70 | 70 | 1 |
| Log to a sink that does nothing | 149 | 150 | 180 to 250 | 102 | 110 | 110 to 120 | 1 |
| Log below the level | 0 | 0 | 10 | 5 | 10 | 10 to 20 | 0 |
| Log to the memory sink | 193 to 197 | 190 to 200 | 290 | 124 to 128 | 130 | 150 to 160 | 2 (GCC: 2.5, vector growth) |
| Async into a sink that does nothing, burst | 261 to 264 | 260 to 270 | 370 to 400 | 177 to 180 | 150 | 470 to 490 | 1 |
| Async into a text file, burst | 165 to 171 | 150 | 230 to 310 | 125 to 126 | 110 | 250 to 280 | 1 |
| Async into a text file, sustained | 534 to 587 | 160 | 280 to 290 | 382 to 384 | 110 | 220 to 230 | 1 |
| Async into a JSON file, sustained | 493 to 517 | 160 | 270 | 676 to 703 | 110 | 230 | 1 |
| Four threads at once into a sink that does nothing, each thread timing its own calls | 150 to 173 | 140 to 160 | 280 to 300 | 96 to 118 | 100 | 150 to 160 | 1 |
| Four threads at once through the async sink, burst, each thread timing its own calls | 395 to 410 | 410 to 440 | 660 to 690 | 288 to 351 | 230 to 290 | 690 to 730 | 1 |

What the worker pays, end to end per line including its write, from the same runs:

| per line on disk | MSVC | GCC 14 |
|---|---|---|
| Text file, burst | 617 to 650 ns | 427 to 435 ns |
| Text file, sustained | 581 to 635 ns | 427 ns |
| JSON file, sustained | 541 to 564 ns | 727 to 753 ns |
| Four threads, 100,000 lines, 8.3 MB file (the demo) | 60 ms | 48 ms |

How to read the sustained rows: the median call is still a plain enqueue (160 ns on MSVC, 110 ns on GCC), but a few calls in a thousand find the ring full and wait for the worker; those waits run from several microseconds to about a millisecond and lift the mean to three or four times the median. The 99.9th percentile is the honest number for a frame budget: 5 to 8 µs on Windows, 2 to 7 µs under WSL. An application that logs in bursts with quiet time between them sees the burst rows and never waits.

Two numbers that changed since 0.3: four threads logging into a sink that does nothing fell from a mean of about 350 ns (median 255 ns, p99 375 ns) to 150 to 173 ns (median 140 to 160 ns, p99 280 to 300 ns) on MSVC, which is the lock-free sink list doing its job: the shared lock that every call took before is now a per-thread lookup and a compare-and-swap. And libstdc++'s `std::format` came in at 61 ns here against 77 ns last time, on a quiet machine rather than a loaded one.

One oddity in the table, left as measured: a single thread enqueuing into the async sink costs more when the sink behind it does nothing (260 ns) than when it writes a file (150 ns). The likely reason is that the idle worker drains the ring as fast as the caller fills it, so the two threads keep touching the same slots and the same head and tail counters, while a worker busy writing falls behind and leaves the caller alone with its cache lines. That has not been checked; it is what the tail of the first row suggests.

Most of the gap between the columns is the standard library: libstdc++'s `std::format` costs about two thirds of MSVC's, and that is the largest single item in a call. The rest is the two environments (a VM with four virtual CPUs versus the host), which this benchmark does not separate. The JSON file row is the exception, slower under GCC; the benchmark does not say why.

For scale, the first versions of this logger took 15.8 µs to format a full line and 20 µs for a synchronous file write; the mutex-and-condition-variable queue that preceded the lock-free ring cost the caller 400 to 600 ns alone and 1.7 µs under four-thread contention.

One assumption behind every async row: the worker has a core to itself. A server with more busy threads than logical CPUs starves it (one normal-priority thread among seventeen), and then the drop policy drops most of a run and the block policy adds to the tail of every request; raising the worker's priority removed both in a sixteen-thread server test. A worker priority option is on the roadmap for 0.5.0.

Not measured: Clang or libc++, or the console sink (it flushes every line on purpose, so it is bound by the terminal).
