## Open the settings

Either of these edits your installed addon:

- the gear next to Leechio in Stremio's **Addons** list
- `http://127.0.0.1:7000/configure` in a browser on the same PC

Saved logins and keys are never shown again. Their fields stay empty and say **saved**. Leave them empty to keep what you have.

## Movie categories

Choose which TorrentLeech categories to search. There are shortcuts for **Recommended**, **HD only**, **4K only**, **All** and **Clear**. Recommended is everything except Cam and TS/TC. If you tick nothing, the recommended set is used.

These categories apply to movies only.

## Foreign

TorrentLeech keeps non-English titles in their own section. There are separate switches for foreign movies and foreign TV series, both on by default.

## Anime

From version 0.1.4, anime opened from the Kitsu catalogue works too. There's nothing to switch on: TorrentLeech's **Anime** category is always searched.

## Results per title

The most streams listed for one movie or episode. The default is 100.

## Start with my computer

Runs Leechio in the background after you sign in. Your PC may take a minute or two to start it.

## Reading the stream list

Streams are sorted by seeders.

| Mark | Meaning |
|---|---|
| 🏷 | TorrentLeech category |
| 👤 | seeders |
| 💾 | size of the whole release |
| 🧩 | piece size, when known. Smaller pieces usually start sooner |
| 📦 | the episode file inside a season pack |
| 🆓 | freeleech |

## Downloads page

`http://127.0.0.1:7000/status` shows what you've played since Leechio last started, with download and upload speed.

| State | Meaning |
|---|---|
| Streaming | you're watching and data is arriving |
| Waiting for data | you're watching and nothing is arriving right now |
| Downloaded | the whole video file is on disk |
| Paused | not downloading. It can still upload |
