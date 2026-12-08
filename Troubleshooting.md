```console
$ leechio doctor
find your symptom below
```

## `ERR_01` No Leechio streams in Stremio

1. Check that Leechio is running: `http://127.0.0.1:7000/configure` should open.
2. If you use cookies, they may have expired. Copy new ones ([Setup](Setup)) and save.
3. For movies, check that the release's category is ticked ([Settings](Settings)).
4. The title may simply not be on TorrentLeech.

## `ERR_02` No streams for anime

You need version 0.1.4 or newer. If you upgraded and Stremio still shows nothing, remove Leechio under **Addons** and add it again. Your addon address is at the bottom of the settings page.

## `ERR_03` Nothing happens after restarting the PC

Leechio opens no window, and Windows can take a minute or two to start it. Wait, then open `http://127.0.0.1:7000/configure`. If it doesn't load, tick **Start with my computer** on the settings page.

## `ERR_04` A video is slow to start

The first start has to find peers and fetch the first pieces. A release with more seeders and a smaller piece size usually starts sooner.

## `ERR_05` Playback keeps buffering

The release may need more speed than your connection or its seeders can give. Try a smaller release or one with more seeders.

## `ERR_06` Stremio won't accept the address

Use the desktop app. Stremio's website can't add plain `http` addresses.

## `ERR_07` It doesn't work on my TV or phone

That isn't supported. Only the PC running Leechio can use it.

## `ERR_08` TorrentLeech shows "leeching", not "seeding"

You don't have the whole torrent yet. That happens after watching part of a film, or one episode of a season pack, and some torrents hold extra files besides the video. Press **Download full copy** on the [downloads page](http://127.0.0.1:7000/status). See [Seeding and ratio](Seeding-and-ratio).

## `tail -f` See what is going wrong

Run **Stop Leechio**, then start it in PowerShell so you can read its messages:

```powershell
cd "$env:LOCALAPPDATA\Leechio"; .\runtime\node\node.exe src\index.js
```

Try again in Stremio and watch the window. Press **Ctrl+C** when you're done.

## `git blame` Asking for help

Post in [Discussions](https://github.com/tr33k/Leechio/discussions) with your Leechio version, what you tried to play and what happened.

**Never post your cookies, password, RSS key or addon address.** Check screenshots and copied messages first.
