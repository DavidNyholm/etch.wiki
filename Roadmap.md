# Roadmap

What is left, in the order it is worth doing.

Done so far: the logger and sinks, the lock-free async queue, colour with per-logger names, Linux (GCC 14 under WSL), JSON Lines with typed fields, five review rounds, the fixes from a game built on it, the agent profile and the run summary. What is left, in the order it is worth doing:

1. **Continuous integration.** A GitHub Actions matrix (MSVC, GCC 14, Clang with libc++) that configures, builds, runs CTest and the mutation script on every push. Cheap, and it turns "tested on two machines" into a claim anyone can check.
2. **Clang and libc++.** Never built. libc++ 20 should work as is; 18 and 19 need `-fexperimental-library` for `std::jthread`, and the time zone fallback path has never run for real.
3. **Rate limiting.** `log.every(5s).warn(...)` and `log.once().info(...)`, with the number of suppressed calls reported when the next line gets through. The one thing every game loop wrote by hand.
4. **A crash handler**, opt-in: an unhandled-exception filter and signal handler that log a fatal and flush. It needs care, because a crash inside a sink holds that sink's mutex; a try-lock with a timeout is the way through.
5. **Benchmark percentiles.** p50, p99 and worst case per call, plus allocation counts, next to the averages. The tail is what a game loop feels; the average hides it.
7. **A JSON header line per file.** Schema version, pid, base timestamp and a thread table, so each line can carry a millisecond delta instead of a full timestamp. Repeated on rotation so every file stands alone.
8. **Shrink the record.** Fields, bytes, stack and duration behind one optional extras object, so the 200-byte record (and the default ring) drop by nearly half and the move into the queue copies less.
9. **A slim header.** `etch/log.hpp` with the logger, the levels and the record only, for translation units that log and nothing else: about half of the 1.3 s per file that `etch.hpp` costs is the standard headers the sinks and JSON pull in.
10. **Deferred formatting.** Queue the arguments instead of the formatted text, so the caller pays only a copy. Needs an explicit snapshot rule for argument types that hold pointers or references, with eager formatting as the fallback. The biggest possible speed-up, and the biggest change; last on purpose.
