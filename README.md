# Calque

A clipboard history for macOS, written entirely in [Blood](https://github.com/anomalyco/blood).

⌘C and ⌘V work as usual. ⌘⇧V opens the history: one month of texts, links, images, colors, code, commands, Markdown and files, grouped by day. Pinned clips stay longer than a month.

| Key | Action |
|---|---|
| ⏎ | Paste (⇧⏎ without formatting, ⌘⏎ copy only) |
| ↑ ↓, ⌘↑ ⌘↓ | Move, first and last clip |
| Tab, ⇧Tab | Next and previous filter; typing "images" or "liens" filters too |
| ⌘P, ⌘O, ⌘⌫ | Pin, open, delete |
| Esc | Close the menu, clear the search, then close |

Passwords that an app marks as concealed or transient are never stored. Everything stays on the Mac, in `~/Library/Application Support/Calque`.

## Build and install

```sh
blood build calque.main -o calque
blood run calque.bundle.main              # makes dist/Calque.app
blood run calque.bundle.main -- install   # installs it, starts it now and at each login
```

Pasting into the app you came from needs the Accessibility permission; without it, ⏎ only copies. The app is signed ad hoc, so macOS asks for that permission again after each new build: remove Calque from the list, then add it back.

## Work on it

```sh
blood test
blood build calque.demo.main -o /tmp/calque-demo && /tmp/calque-demo -   # the panel with sample clips
```
