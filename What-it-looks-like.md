# What it looks like

The API in a few lines, and what comes out of the text and JSON sinks.

```cpp
#include <etch/etch.hpp>

etch::info("hello {}", "world");                          // default logger: "main", console
etch::get("render").warn("fps {:.1f}", fps);              // a named logger sharing its sinks

etch::Logger log{"game", {std::make_shared<etch::ConsoleSink>()}};
log.warn("fps dropped to {:.1f}", fps);                   // file:line captured, no macro
log.hexdump(etch::Level::kDebug, "packet", buffer);       // any contiguous container
auto timer = log.scope("load level");                     // "load level: done in 12.3 ms"
log.fatal("out of memory");                               // highlighted, flushed, stacktrace
log.with({{"fps", 41.7}, {"entities", 1204}}).warn("slow");  // structured fields
```

```
2026-10-21 16:16:48.195 INFO  [demo] [1] demo.cpp:69: frame 1442 took 16.67 ms
2026-10-21 16:16:48.195 WARN  [demo] [1] demo.cpp:73: runtime level from data: code 31
2026-10-21 16:16:48.195 INFO  [net] [1] demo.cpp:76: hello from the net subsystem
2026-10-21 16:16:48.195 DEBUG [demo] [1] demo.cpp:94: PacketHeader (24 bytes)
  0000  45 43 54 48 02 00 01 80  39 05 00 00 68 65 6c 6c  |ECTH....9...hell|
  0010  6f 2c 20 77 6f 72 6c 64                           |o, world|
2026-10-21 16:16:48.240 DEBUG [demo] [1] demo.cpp:102: pretend to load a level: done in 45.489 ms
2026-10-21 16:16:48.249 FATAL [demo] [1] demo.cpp:203: simulated fatal error, exit code would be 3
  stacktrace:
    section_fatal at examples/demo.cpp:203
    main at examples/demo.cpp:223
```

A line that starts with a digit is a record; a line that starts with whitespace continues the one above. That holds for etch's own dump and stack lines and for a message with newlines in it, which continues indented. Control characters and escape sequences inside a message are written as `\e`, `\x01` and so on, so a logged chat message cannot clear your terminal or forge a record.

With `LineStyle{.format = etch::LineFormat::kJson}` on a file or console sink, the same records come out as JSON Lines, one object per record, with the data the text view renders: the payload behind a hexdump, the stack frames, exact durations, and the fields as a nested object.

```
{"ts":"2026-10-21T16:16:48.195Z","level":"warn","logger":"json","thread":1,"pid":4120,"file":"demo.cpp","line":154,"msg":"frame budget exceeded","fields":{"fps":41.7,"level_name":"forest","entities":1204}}
{"ts":"2026-10-21T16:16:48.195Z","level":"debug","logger":"json","thread":1,"pid":4120,"file":"demo.cpp","line":186,"msg":"PacketHeader (24 bytes)","bytes":"45435448020001803905000068656c6c6f2c20776f726c64"}
```

In a terminal the timestamp, thread and location are dimmed, the level tag is coloured, each logger name gets a stable colour of its own (hashed from the name), warnings are yellow, errors red, and a fatal line is bold red on a red tag. Only the sixteen standard colours are used, so it looks the same in Windows Terminal, conhost and any Linux terminal. The whole palette is one struct on the sink's `LineStyle`, so every colour can be changed.
