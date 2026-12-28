<img src="icon/icon.svg" width="128" alt="">

# Calque

A clipboard history for macOS, written entirely in [Blood](https://github.com/anomalyco/blood).

⌘C and ⌘V work as usual. ⌘⇧V opens the last 30 days of what you copied, and Return pastes your choice into the app you came from. *Calque* is French for tracing paper.

![The panel over a desktop, with clips grouped by day](docs/panel.png)

*Sample clips.*

## What it does

- **Eight kinds of clips:** text, links, images, colors, code, commands, Markdown and files, each with its own preview.
- **Finding things:** search the text, the app or the site a clip came from, or filter by kind. Typing "images" or "links" filters too.
- **Grouped by day**, with the app each clip was copied from. A link shows the logo of its site.
- **Pins** stay at the top, and longer than the 30 days.
- **Passwords** that an app marks as concealed or transient are never stored.
- **Light and dark**, in French on a Mac in French and in English on any other.

## Install

You need a Mac with Apple silicon and macOS 26 or later.

```sh
curl -fL https://github.com/AzaWoodyy/calque/releases/latest/download/Calque.zip -o /tmp/Calque.zip
ditto -xk /tmp/Calque.zip /Applications
open /Applications/Calque.app
```

To open Calque at each login, add it in System Settings > General > Login Items. If another app holds ⌘⇧V, free that shortcut first.

The app is not notarized by Apple. If you download it with a browser instead, macOS blocks it until you allow it in System Settings > Privacy & Security.

To update a downloaded copy, stop it with `pkill -x Calque`, run the three commands above, then reset its paste permissions so macOS asks again:

```sh
tccutil reset Accessibility com.azawoodyy.calque
tccutil reset PostEvent com.azawoodyy.calque
```

### The permission to paste

Pasting into the app you came from needs the Accessibility permission. Without it, Return only copies.

The downloaded app is signed ad hoc, and macOS ties the permission to one build. After an update, reset it as shown above so macOS asks again.

If you build Calque yourself, `install` resets that permission automatically. To keep it from one local build to the next, create a certificate once in Keychain Access > Certificate Assistant > Create a Certificate..., named `Calque Local Signing`, of type Code Signing. `calque.bundle.main` then signs with it. At the first build, choose Always Allow when macOS asks for the key, and at the first install give the permission one last time. The other side of it is that a program running under your account could sign itself as Calque with that key and get the same permission.

### Stop or remove it

Calque has no icon in the Dock or the menu bar. To stop it:

```sh
launchctl bootout gui/$(id -u)/com.azawoodyy.calque 2>/dev/null || pkill -x Calque
```

To remove it:

```sh
launchctl bootout gui/$(id -u)/com.azawoodyy.calque 2>/dev/null || pkill -x Calque
tccutil reset Accessibility com.azawoodyy.calque
tccutil reset PostEvent com.azawoodyy.calque
rm -rf /Applications/Calque.app ~/Library/LaunchAgents/com.azawoodyy.calque.plist
rm -rf ~/Library/Application\ Support/Calque   # the history itself, pinned clips included
```

If you made the `Calque Local Signing` certificate, remove it and its private key in Keychain Access.

## Build it yourself

You need [Blood](https://github.com/anomalyco/blood) 0.0.25:

```sh
curl -fsSL https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
```

`package.blood` pins that version. If a newer Blood refuses it as too old, run `blood toolchain install 0.0.25`, then `export BLOOD_TOOLCHAIN=0.0.25`.

Then, in a clone of this repository:

```sh
blood build --release calque.main -o calque
blood run calque.bundle.main -- install   # makes dist/Calque.app, installs it, starts it now and at each login
```

Run both again after a change.

## Your data

- **The history** stays on the Mac, in `~/Library/Application Support/Calque`. It is not encrypted: any program running under your account can read it.
- **The network** serves only the logos of the sites you copy links to. Calque asks the site itself, over https, and keeps the logo. A site without one is asked again every six hours, and at each start of the app.
- **What a site learns** is that someone at your address wants its logo, never which page you copied. A page may name a logo kept on another host, which is then asked too.
- **Never asked:** links with an address, a port, a login or a local ending such as `.local`.
- The https code is Blood's own and still young: the process that uses it never opens the history.

## Shortcuts

| Keys | Action |
|---|---|
| ⌘⇧V | Open the history |
| Return | Paste |
| ⇧Return | Paste without formatting |
| ⌘Return | Copy only |
| ↑ and ↓ | Move |
| ⌘↑ and ⌘↓ | First and last clip |
| Tab and ⇧Tab | Next and previous filter |
| ⌘P | Pin |
| ⌘O | Open |
| ⌘⌫ | Delete |
| Escape | Close the menu, clear the search, then close |

## Work on it

Run the tests with `blood test`. To see the panel with sample clips:

```sh
blood build calque.demo.main -o /tmp/calque-demo && /tmp/calque-demo -
```

Calque waits in about 5 MB. Keeping a clip, cleaning the history and showing the panel each run in a process of their own, which ends with the work and gives its memory back.

| File | Holds |
|---|---|
| `app.blood` | What the panel shows, and what each key does to it |
| `view.blood` | The panel: search, list and preview |
| `clip.blood` | What a clip is, and how its kind is recognised |
| `when.blood` | The date groups, and how a moment is written |
| `lang.blood` | French and English |
| `store.blood` | The history: one SQLite file, and one folder for the images |
| `sites.blood` | The logos of the sites, fetched by a separate process |
| `mac.blood` | What Calque asks of macOS: the pasteboard, the desktop, the paste |
| `daemon.blood` | What stays in memory: ⌘⇧V, the pasteboard's count, and the start of the other processes |
| `run.blood`, `main.blood` | The window, and the start of each process |
| `fake.blood`, `demo.blood` | A pretend Mac for the tests, and the panel with sample clips |
| `bundle.blood` | The app, its icon, its signature and its installation |
| `icon/` | The icon, and its simpler drawing for 16 and 32 pixels |
| `docs/` | The pictures of this page |

## License

[MIT](LICENSE). The text is set in [Geist](https://github.com/vercel/geist-font), which keeps its own license, the [SIL Open Font License](fonts/OFL.txt).
