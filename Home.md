```
██╗     ███████╗███████╗ ██████╗██╗  ██╗██╗ ██████╗
██║     ██╔════╝██╔════╝██╔════╝██║  ██║██║██╔═══██╗
██║     █████╗  █████╗  ██║     ███████║██║██║   ██║
██║     ██╔══╝  ██╔══╝  ██║     ██╔══██║██║██║   ██║
███████╗███████╗███████╗╚██████╗██║  ██║██║╚██████╔╝
╚══════╝╚══════╝╚══════╝ ╚═════╝╚═╝  ╚═╝╚═╝ ╚═════╝
```

**A TorrentLeech addon for Stremio.** Open a movie, an episode or an anime from Kitsu, pick a release, and it plays while it downloads. It runs on your own PC, and you need your own TorrentLeech account.

[![Release](https://img.shields.io/github/v/release/tr33k/Leechio?style=flat-square&color=e5a13a)](https://github.com/tr33k/Leechio/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-444?style=flat-square)
![Host](https://img.shields.io/badge/runs%20on-127.0.0.1-444?style=flat-square)

> [!WARNING]
> **Experimental project, for educational purposes only. Use it at your own risk.**
> Use it only if you have enough upload credit and bonus points, or a VIP account. Read [Seeding and ratio](Seeding-and-ratio) before you start.

## `$ ls docs/`

| Page | What's inside |
|---|---|
| [`install`](Installation) | get it onto your PC |
| [`setup`](Setup) | add your login and connect it to Stremio |
| [`config`](Settings) | choose what shows up |
| [`seed`](Seeding-and-ratio) | protect your account |
| [`doctor`](Troubleshooting) | when something doesn't work |

## `$ leechio --trace`

What happens between pressing play and seeing a picture:

```mermaid
sequenceDiagram
    participant S as Stremio
    participant A as Addon :7000
    participant T as TorrentLeech
    participant E as Engine :7100
    participant P as Peers
    S->>A: streams for this title?
    A->>T: search
    A-->>S: list of releases
    S->>A: play this one
    A->>T: fetch .torrent
    A->>E: add torrent
    E->>P: request the pieces needed first
    P-->>E: data
    E-->>S: video, while it downloads
```

## `$ leechio --requirements`

- [x] Windows, 64-bit (other systems can [run it from source](Installation))
- [x] The Stremio desktop app on the same PC
- [x] A TorrentLeech account

## `$ leechio --not-supported`

- TVs and phones. Only the PC running Leechio can use it.
- Other trackers.
- It isn't made by or connected to TorrentLeech or Stremio.

Questions and ideas go in [Discussions](https://github.com/tr33k/Leechio/discussions).
