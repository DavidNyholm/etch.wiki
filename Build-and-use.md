# Build and use

Requirements, the presets, the demo, and the three ways to put etch into a project.

Needs CMake 3.28 or newer (4.2 for the Visual Studio 2026 preset) and a compiler with the C++23 library: MSVC 2022 17.10 or newer, GCC 14 or newer, or Clang with libc++ 20 or newer (18 and 19 need `-fexperimental-library` for `std::jthread`; without a time zone database timestamps fall back to UTC).

```bash
cmake --preset windows
cmake --build --preset windows
ctest --preset windows
build\windows\Debug\etch_demo.exe
```

On Linux use the `linux` preset in the same three commands and run `build/linux/etch_demo`. The `windows-release` and `linux-release` presets build optimised binaries (into `build\windows\Release` and `build/linux-release`), which is where `etch_bench` is worth running; `windows-ninja` uses Ninja with whatever compiler is on the path of a developer prompt.

The demo prints one line per severity in colour, four loggers with their own name colours, formatted values, a hexdump, a scope timer, a filtered line, writes a rotating log file, an async burst from four threads, a JSON Lines file and an agent-profile file with its run summary, and ends with a fatal line carrying a stacktrace. `--no-colour` turns colour off, `--colour` forces it on when piping to a file, `--burst N` sets the lines per thread in the async section. The log files land in the current directory as `etch-demo.log`, `etch-demo.log.1`, `etch-demo.log.2`, `etch-demo.async.log`, `etch-demo.jsonl` and `etch-demo.agent.jsonl`.

**Using it in a project.** Straight from GitHub, pinned to a release tag (`main` for the latest verified state):

```cmake
include(FetchContent)
FetchContent_Declare(etch GIT_REPOSITORY https://github.com/DavidNyholm/etch.git GIT_TAG v0.4.0)
FetchContent_MakeAvailable(etch)
target_link_libraries(app PRIVATE etch::etch)
```

Or `add_subdirectory` on a checkout, or `cmake --install` and then `find_package(etch 0.4 REQUIRED)`, or copy `include/etch` into your include path (on GCC, link `stdc++exp` yourself for `std::stacktrace`). The target carries `/utf-8` to MSVC consumers, because `std::print` only writes non-ASCII text to the Windows console correctly under that flag (`ETCH_MSVC_UTF8=OFF` opts out). `-DETCH_MIN_LEVEL=3` on the configure line compiles trace, debug and info out of every consumer at once, which is the only safe way to set it: the value must be the same in every translation unit of a program.

**Keep the reference.** `etch::get("net")` takes a lock and a map lookup, which is nothing on one thread and a contended lock on sixteen. Write `static etch::Logger& log = etch::get("net");` once per file or subsystem and log through `log`, rather than calling `get` on every line. A logger per request is the expensive form (it makes and later revokes its own sink list); `root.child("req")` or a shared logger with a context is the cheap one.
