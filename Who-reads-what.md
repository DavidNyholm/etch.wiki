# Who reads what

The same logger serves a person at a terminal and a program (or a model) reading a file. Which parts are for whom.

The same logger serves two readers. A person scans a terminal or a log file after the fact. An agent (Claude Code, Codex, a CI job, a test) reads the output programmatically and must not depend on colour or timing. Set the project up so each gets what it needs.

**For a human reviewer**, the console sink in a terminal is the view, and these are the parts worth attention:

- **`warn` and above.** Set the console sink's level to `warn` once things work, and keep `info` for the file. A tinted message means something went wrong; a bold red one with a stacktrace is `fatal`, which flushes everything and leaves stopping to the caller.
- **The logger name colour.** Four subsystems logging at once are told apart by colour before you read a word. Give each subsystem its own logger with a short name (`etch::get("render")`).
- **Scope timers** (`log.scope("load level")`) for anything that might be slow. The "done in" line is the first place to look when a frame hitches; with a `min_duration` only the slow ones appear.
- **Hexdumps** when a parser or a network packet misbehaves. The ASCII column shows at a glance whether you are looking at text, a header or garbage.
- **`every()` and `once()`** on anything a loop would otherwise repeat every frame. One line a second with `suppressed=59` on it says more than sixty lines.
- **`DebuggerSink`** when the program runs under Visual Studio or x64dbg: the lines land in the Output window next to the debugger's own, without a console.
- **The counters** when logging itself is suspect: `dropped()` on an async sink, `write_failures()` on a file or console sink, `rotations()` on a file sink, and the `etch` warning that marks a gap in a file. A non-zero number is the explanation for a missing line.

**For an agent**, use the parts that are exact and machine-checkable, and avoid the parts made for eyes:

- **The run summary first.** `SummarySink::install("summary.json")` costs a few counters per record and leaves one JSON object at exit: how many records at each level and from each logger, what was dropped or refused, and the first and last error with file and line. That is the whole run in a few hundred characters; it answers "did anything go wrong" without the log being read at all.
- **A JSON Lines file** (`etch::open_agent_log(path)`, or `LineStyle{.format = etch::LineFormat::kJson}` on any `FileSink`) when the output must be read by a program after the fact. Every line is one object with the data behind the event: the payload behind a hexdump as hex, every stack frame as a short string, exact durations, the fields you attached. The text view renders those for eyes; the JSON view carries them once, as data, with the message being exactly the caller's text. For a model reading the log, the compact style is the one to use: `JsonStyle{.time = JsonStyle::Time::kEpochMillis, .thread = false, .pid = false}` leaves `ts`, `level`, `logger`, `file`, `line` and `msg`, about a fifth shorter than the default line and less than half of a line with path and function turned on. Absolute source paths (which can contain a user name) stay out of the file, frames included, unless you ask for them.
- **`MemorySink`** in tests. `records()` gives the level, time, thread, source location, message, fields, bytes, stack and duration of each record as data; `messages()` gives just the text. Assert on those, not on console output. That is how the suite under `tests/` works, and it is the cheapest sink in the benchmark (about 200 ns a call, formatting included).
- **`with()` fields** for anything a program will want to filter or aggregate on: `log.with({{"request_id", id}, {"took", elapsed}}).info("done")`. They survive as typed JSON values, not as text to re-parse.
- **Context fields** (`etch::context({{"request_id", id}})`) when every line of a request or a frame should carry the id, so a program can group a run by it; `with()` for what one call knows.
- **`ETCH_LEVEL=warn,net=trace`** to rerun a failing case with one subsystem turned up and nothing rebuilt; what to set is the logger names the summary's `by_logger` lists.
- **`CallbackSink`** to route records into anything else: a test probe, a channel to another process, a JSON writer. The callback runs under the sink's mutex; it may log through any logger, and a record it logs is delivered once it has returned, to every sink but the one it is running in.
- **A file sink with colour off** (it is off by default) when output must survive the process, and a `LineStyle` with `utc = true` so timestamps compare across machines (UTC lines end in `Z`). Lines are LF-terminated on every platform and the layout is fixed: `time LEVEL [logger] [thread] file:line: message key=value`. A line starting with a digit is a record and a line starting with whitespace continues it; the level column is always five characters, so it can be sliced, and `parse_level` reads it back.
- **`NO_COLOR=1`** or `ConsoleSink::ColourMode::kNever` when capturing the console in a pipe, so no escape sequences land in the capture. The demo's `--no-colour` flag does the same.
- **Levels as data.** `log.log(level, ...)` takes the level at runtime, `std::formatter<Level>` prints it (`INFO`), and `level_name()` gives the lower-case form JSON uses, so a severity mapped from an error code needs no switch.
- **Never scrape the colour.** It is for people. The thread number is stable within a run but not across runs.

For an agent working on etch itself: `ctest --preset windows` is the oracle, `python tools/mutate.py` checks the oracle has teeth, and `etch_bench` (Release) is how a performance claim is backed. A change to a header is done when all three say so.
