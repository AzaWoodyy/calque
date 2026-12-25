# Calque

A clipboard history for macOS, written entirely in [Blood](https://github.com/anomalyco/blood).

⌘C and ⌘V work as usual. ⌘⇧V opens the history: one month of texts, links, images, colors, code, commands, Markdown and files, grouped by day. Pinned clips stay longer than a month.

![The panel, with sample clips](docs/panel.png)

The interface is in French on a Mac in French, and in English on any other.

| Key | Action |
|---|---|
| ⏎ | Paste (⇧⏎ without formatting, ⌘⏎ copy only) |
| ↑ ↓, ⌘↑ ⌘↓ | Move, first and last clip |
| Tab, ⇧Tab | Next and previous filter; typing "images" or "links" filters too |
| ⌘P, ⌘O, ⌘⌫ | Pin, open, delete |
| Esc | Close the menu, clear the search, then close |

Passwords that an app marks as concealed or transient are never stored. The history stays on the Mac, in `~/Library/Application Support/Calque`. It is not encrypted: any program running under your account can read it.

A link shows the logo of its site. Calque asks that site for it over https, from a separate process, and keeps it. A site without one is asked again every six hours, and at each start of the app. The site learns that someone at your address wants its logo, never which page you copied. A page may name a logo kept on another host, which is then asked too. Links with an address, a port, a login or a local ending such as `.local` are never asked. The https code is Blood's own and still young: the process that uses it never opens the history.

## Build and install

You need macOS 26 or later and [Blood](https://github.com/anomalyco/blood) 0.0.23. If another app holds ⌘⇧V, free that shortcut first.

```sh
blood build calque.main -o calque
blood run calque.bundle.main              # makes dist/Calque.app
blood run calque.bundle.main -- install   # installs it, starts it now and at each login
```

Pasting into the app you came from needs the Accessibility permission; without it, ⏎ only copies. By default the app is signed ad hoc and the permission only holds for one build: `install` clears the old one, and macOS asks again at the first paste.

To keep the permission from one build to the next, create a certificate once: Keychain Access › Certificate Assistant › Create a Certificate…, named `Calque Local Signing`, of type Code Signing. `calque.bundle.main` then signs with it. At the first build, choose Always Allow when macOS asks for the key; at the first install, give the permission one last time. The other side of it: a program running under your account could sign itself as Calque with that key and get the same permission.

Calque has no icon in the Dock or the menu bar. To stop it until the next login:

```sh
launchctl bootout gui/$(id -u)/com.azawoodyy.calque
```

To remove it:

```sh
launchctl bootout gui/$(id -u)/com.azawoodyy.calque
tccutil reset Accessibility com.azawoodyy.calque
tccutil reset PostEvent com.azawoodyy.calque
rm -r /Applications/Calque.app ~/Library/LaunchAgents/com.azawoodyy.calque.plist
rm -r ~/Library/Application\ Support/Calque   # the history itself, pinned clips included
```

If you made the `Calque Local Signing` certificate, remove it and its private key in Keychain Access.

## Work on it

```sh
blood test
blood build calque.demo.main -o /tmp/calque-demo && /tmp/calque-demo -   # the panel with sample clips
```

## License

MIT, see `LICENSE`. The text is set in [Geist](https://github.com/vercel/geist-font), under the SIL Open Font License (`fonts/OFL.txt`).
