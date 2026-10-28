# Branches and layout

Which branch to build, and where everything lives in the tree.

`main` holds verified states only: every commit on it has passed the full suite on Windows and Linux, the injected-bug script, and a review round. Day-to-day work happens on `beta`, which is merged into `main` once a batch of features is done and checked. If you want the latest, build `beta`; if you want something that is known to work, build `main`.

## Layout

```
include/etch/etch.hpp        include this; pulls in the rest
include/etch/level.hpp       Level (with off), names, parsing, ETCH_MIN_LEVEL, std::formatter<Level>
include/etch/record.hpp      Field conversions, Record, Palette, LineStyle, timestamp cache, format_line
include/etch/json.hpp        JSON Lines: json_escape (UTF-8 validating), format_json, format_record
include/etch/sinks.hpp       Sink, ConsoleSink, FileSink (with its lock file), MemorySink, CallbackSink
include/etch/delivery.hpp    handing a record to the sinks; records logged from inside a sink's write
include/etch/debugger_sink.hpp  DebuggerSink: OutputDebugStringW on Windows, silent elsewhere
include/etch/context.hpp     Context: per-thread fields on every record while it lives
include/etch/async_registry.hpp  the registry of live async sinks, fork bookkeeping, the worker's markers
include/etch/async_sink.hpp  AsyncSink: lock-free ring + worker thread; flush_all, shutdown, prepare_fork
include/etch/agent.hpp       AgentProfile, open_agent_log, SummarySink
include/etch/sink_set.hpp    SinkSet: the shared sink list and the per-thread cache that lets a log call skip the lock
include/etch/logger.hpp      Logger, Entry (with, every, once), ScopeTimer, hexdump, children
include/etch/default_logger.hpp  default_logger(), get(), ETCH_LEVEL and apply_level_spec, the free functions
examples/demo.cpp            every feature, in order
bench/bench.cpp              what one call costs the calling thread
tests/check.hpp              the test harness (TEST, CHECK, CHECK_EQ)
tests/support.hpp            shared test helpers: capturing logger, scratch dir, fixed record
tests/test_*.cpp             the suite, one file per area (levels/logger, format, sinks, async, delivery from inside a sink, JSON, agent, context/levels, rate limit, field values, the two Windows SDK include orders)
tests/main.cpp               test entry point
tools/mutate.py              tests against deliberate bugs
tools/prepush.py             pre-push hook: refuses local paths, secrets and local files
```
