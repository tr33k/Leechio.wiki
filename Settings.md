```console
$ leechio config --list
what you can change, and how to read what you get
```

## `config.open`

Either of these edits your installed addon:

- the gear next to Leechio in Stremio's **Addons** list
- `http://127.0.0.1:7000/configure` in a browser on the same PC

Saved logins and keys are never shown again. Their fields stay empty and say **saved**. Leave them empty to keep what you have.

## `config.movies`

Choose which TorrentLeech categories to search. There are shortcuts for **Recommended**, **HD only**, **4K only**, **All** and **Clear**. Recommended is everything except Cam and TS/TC. If you tick nothing, the recommended set is used.

These categories apply to movies only.

## `config.foreign`

TorrentLeech keeps non-English titles in their own section. There are separate switches for foreign movies and foreign TV series, both on by default.

## `config.anime`

From version 0.1.4, anime opened from the Kitsu catalogue works too. There's nothing to switch on: TorrentLeech's **Anime** category is always searched.

## `config.results`

The most streams listed for one movie or episode. The default is 100.

## `config.autostart`

Runs Leechio in the background after you sign in. Your PC may take a minute or two to start it.

## `man streams`

Streams are sorted by seeders.

| Mark | Meaning |
|---|---|
| 🏷 | TorrentLeech category |
| 👤 | seeders |
| 💾 | size of the whole release |
| 🧩 | piece size, when known. Smaller pieces usually start sooner |
| 📦 | the episode file inside a season pack |
| 🆓 | freeleech |

## `GET /status`

`http://127.0.0.1:7000/status` lists every title you've played and not deleted, with download and upload speed, amount uploaded, ratio and seeding time. You can search by name, filter by state and sort the list. Each one has **Stop sharing**, **Resume sharing** and **Delete**, and partial ones have **Download full copy**. Seeding limits are on the settings page; see [Seeding and ratio](Seeding-and-ratio).

| State | Meaning |
|---|---|
| Watching | you're playing it now |
| Checking files | Leechio is checking what's on disk |
| Seeding | you have the whole torrent and are sharing it |
| Sharing 40% | you're sharing the part you have |
| Downloading | fetching the full copy you asked for |
| Stopped | you stopped it, or it reached a limit |
