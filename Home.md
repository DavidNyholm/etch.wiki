# etch wiki

etch is a small, header-only C++23 logger: `std::format` messages with file and line and no macros, a lock-free async queue, colour console, rotating files, JSON Lines with typed fields for programs and models, MSVC and GCC 14, no dependencies. The [front page](https://github.com/DavidNyholm/etch#readme) has the quick start; these pages have the rest.

- [Build and use](Build-and-use): requirements, presets, FetchContent, `find_package`, the demo
- [What it looks like](What-it-looks-like): the API in a few lines and the output it produces
- [Features](Features): everything it does, and what it does not
- [Who reads what](Who-reads-what): what a person should look at, what a program or a model should read
- [How it works](How-it-works): the design decisions and the measurements behind them
- [Performance](Performance): what a call costs on MSVC and GCC
- [How it is checked](How-it-is-checked): tests, injected bugs, the pre-push scan, the game, the review rounds
- [Branches and layout](Branches-and-layout): `main` versus `beta`, and the file tree
- [Roadmap](Roadmap): what is left

For a program or an agent reading these pages, every page is plain Markdown at `https://raw.githubusercontent.com/wiki/DavidNyholm/etch/<Page-name>.md`, for example `https://raw.githubusercontent.com/wiki/DavidNyholm/etch/Who-reads-what.md`.
