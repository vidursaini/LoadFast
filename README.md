# LoadFast

A free, open-source text expander. Type a shortcut, and LoadFast replaces it with the full snippet: an email reply, your address, a code block, anything you type often.

LoadFast started as a paid app. It shut down in December 2026, and the final versions are free and run entirely on your own computer. There is no account, no server and no tracking.

## What's in this repo

| Folder | What it is | License |
| --- | --- | --- |
| [`chrome-extension/`](chrome-extension) | The Chrome extension (TypeScript, React, WXT). Snippets live in the browser. | [MIT](chrome-extension/LICENSE) |
| [`desktop/`](desktop) | The Mac app (Rust, Tauri). A fork of [espanso](https://github.com/espanso/espanso) by Federico Terzi. | [GPL-3.0](desktop/LICENSE) |

The two apps don't share code and are built separately. Each folder has its own README with build instructions.

## Download

- **Chrome:** [Chrome Web Store](https://chromewebstore.google.com/detail/iibpnffadbhhidgohbpollachjbllnle)
- **Mac:** [LoadFast 1.1.0 (.dmg)](https://github.com/vidursaini/LoadFast/releases/tag/desktop-v1.1.0), signed and notarized by Apple

## History

This repo combines two earlier repos, `LoadFast-Chrome-Extension` and `LoadFast-Desktop`, with their full commit history. Tags from the desktop repo start with `desktop-`.
