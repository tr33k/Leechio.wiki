```console
$ leechio seed --explain
WARNING: everything you play counts on your tracker account
```

Leechio is a real torrent client behind your player. Everything you play counts on your TorrentLeech account, so read this page.

## `uptime` When it uploads

| Situation | Uploading? |
|---|---|
| While you watch | Yes, the parts you already have |
| After you stop watching or close Stremio | Yes, as long as Leechio is still running |
| After a restart, shutdown or upgrade | **No**, until you play that title again |

It only uploads when someone else on that torrent wants a part you have. A well-seeded or old title may upload very little.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Idle: Leechio starts
    Idle --> Streaming: you press play
    Streaming --> Uploading: you stop watching
    Uploading --> Streaming: you play again
    Uploading --> Idle: restart, shutdown or upgrade
```

`Idle` means nothing is being uploaded.

## `stderr` Risks to your account

- **Restarts end seeding.** The files stay on disk, but Leechio doesn't load them again when it starts. If you haven't seeded long enough, this can leave you with a hit-and-run.
- **Partial downloads may not count.** If you watch half a film or skip ahead, you only have those parts. The tracker may not count that as seeding.
- **Ratio.** Downloading counts against you unless the release is freeleech.

Check TorrentLeech's current rules, and use your profile there to see what has really been counted.

## `ulimit` Upload speed

There's no upload limit setting. On a slow line, heavy uploading can slow down other things.

## `:51999` The BitTorrent port

Leechio works without any router changes. Forwarding **TCP port 51999** to your PC lets other peers connect to you, which usually means more upload. If your internet provider shares one public address between customers, forwarding won't work.

## `df -h` Disk space

Downloaded video stays in `%LOCALAPPDATA%\Leechio\engine\downloads` and is never cleaned up automatically. To free space, run **Stop Leechio**, then delete what's in that folder. You can't seed a title after deleting it.
