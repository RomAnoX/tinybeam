<p align="center">
  <img src="assets/icon.png" alt="TinyBeam icon" width="128">
</p>

<h1 align="center">TinyBeam</h1>

<p align="center">
  A tiny Raycast-style launcher for macOS, built with <a href="https://tinyjs.app">tinyjs</a>.<br>
  Press a global shortcut, then launch apps, find files or do math.
</p>

## Features

- **Launch apps.** Fuzzy search over `/Applications`, `/System/Applications` and `~/Applications`, with real app icons. The apps you open most float to the top.
- **Find files.** Type three or more letters to search with Spotlight. `⏎` opens the file, `⌘⏎` reveals it in Finder.
- **Do math.** `sqrt(9)+2^10` shows `1,027` as you type. `⏎` copies the result.
- **Menu bar only.** No Dock icon, just the tray icon and the shortcut.

## Keyboard

| Key | Action |
| --- | --- |
| `⌥Space` | Show or hide the launcher (changeable) |
| `↑` `↓` | Select a result |
| `⏎` | Open |
| `⌘⏎` | Reveal in Finder |
| `⌘,` | Open Settings |
| `Esc` | Clear the search, then close |

Typing "settings", "rebuild" or "about" also finds TinyBeam's own commands.

## Settings

Open Settings from the tray menu, the launcher (`⌘,`) or by searching for it.

- **Shortcut.** Click **Change shortcut** and press the new keys. It needs at least one modifier. If another app already uses the combination, the old shortcut stays.
- **Open at login.** Available in the built app, not in `tinyjs dev`.
- **App index.** Shows how many apps are indexed and rebuilds the list on demand.

## Run it

You need [tinyjs](https://tinyjs.app) installed.

```sh
tinyjs dev      # run with hot reload
tinyjs build    # package dist/TinyBeam.app
```

On an Intel Mac a plain build only runs on Intel. Add `--arch arm64` or `--universal` to build for other Macs.

## How it works

- The backend (`src/backend/main.js`) scans the app folders, reads icons with `plutil` and `sips` (cached in Application Support), searches files with `mdfind` and launches things with `open`.
- The page (`src/frontend/`) fuzzy-scores results locally and parses math with a small tokenizer and parser, never `eval()`.
- The shortcut and launch counts are saved with `tiny.store`.

## Credits

Based on the [`beam`](https://github.com/tarwin/tinyjsapp-examples/tree/main/beam) example from [tarwin/tinyjsapp-examples](https://github.com/tarwin/tinyjsapp-examples), with a new icon, a settings window, an About window and more.

## License

[MIT](LICENSE) for the changes in this repository. The upstream `beam` example doesn't state a license, so the original code remains under its author's rights.
