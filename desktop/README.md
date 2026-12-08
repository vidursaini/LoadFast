# LoadFast for Mac

> A text expander for macOS, written in Rust. Part of [LoadFast](../README.md).

LoadFast for Mac is a fork of [espanso](https://github.com/espanso/espanso), the open-source text expander created by [Federico Terzi](http://federicoterzi.com). Almost all of the engine is espanso's work. LoadFast changed the branding, added its own snippet UI (`loadfast-ui-new/`, built with Tauri), and ships a signed, notarized macOS build. Version 1.1.0 is the final release and works fully offline.

If you want an actively maintained text expander, use [espanso](https://espanso.org) itself.

#### What is a Text Expander?

A *text expander* is a program that detects when you type
a specific **keyword** and replaces it with **something else**.
This is useful in many ways:

* **Save a lot of typing**, expanding common sentences.
* Create **system-wide** code snippets.
* Execute **custom scripts**
* Use **emojis** like a pro.

## Building

The macOS build guide is in [docs/src/ch03-02-macos.md](docs/src/ch03-02-macos.md). To make the signed, notarized Mac app, run [`loadfast/scripts/bundle-macos.sh`](loadfast/scripts/bundle-macos.sh); it needs your own Apple Developer ID.

## License

espanso is Copyright (C) 2019-2022 Federico Terzi. LoadFast's changes are Copyright (C) 2025-2026 Vidur Saini. The whole app is licensed under the [GPL-3.0 license](LICENSE), so any modified version you share must stay open source under the same license.

## Thanks

* [espanso](https://github.com/espanso/espanso) and its contributors, for the engine this app is built on.
* [libxdo](https://github.com/jordansissel/xdotool), [xclip](https://github.com/astrand/xclip), [libxkbcommon](https://xkbcommon.org/) and [wl-clipboard](https://github.com/bugaevc/wl-clipboard), used by espanso's Linux and Wayland ports.
* [wxWidgets](https://www.wxwidgets.org/), the cross-platform GUI library.
