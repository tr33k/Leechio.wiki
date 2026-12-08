```console
$ leechio seed --explain
WARNING: everything you play counts on your tracker account
```

Leechio is a real torrent client behind your player. Everything you play counts on your TorrentLeech account, so read this page.

## `uptime` When it uploads

| Situation | Uploading? |
|---|---|
| While you watch | Yes, the parts you already have |
| After you stop watching or close Stremio | Yes, even if you only watched part of it |
| After a restart or upgrade | Yes, once Leechio is running again (version 0.1.5 and later) |
| While your PC is off or Leechio is stopped | No |
| After you press **Stop** or **Delete**, or a limit is reached | No |

It only uploads when someone else on that torrent wants a part you have. A well-seeded or old title may upload very little.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Streaming: you press play
    Streaming --> Seeding: you stop watching
    Seeding --> Streaming: you play again
    Seeding --> Stopped: Stop, ratio limit or time limit
    Stopped --> Seeding: Resume
    Stopped --> Streaming: you play again
```

## `left=0` "Why does my tracker say leeching?"

A tracker lists you as seeding only when you have the **whole torrent**.

| You have | Your tracker lists you as |
|---|---|
| Part of a film | leeching |
| One episode of a season pack, even all of it | leeching |
| Every file in the torrent | seeding |

You still upload the parts you have while listed as leeching. To get the rest, press **Download full copy** (or **Download whole pack**) on the downloads page. It checks there's room on disk first, carries on after a restart, and can be cancelled. Downloading counts against your ratio unless the release is freeleech.

## `config.seed` Limits

Set these under **Seeding** on the settings page. They apply to every title, and `0` (the default) means no limit.

| Setting | Meaning |
|---|---|
| Upload speed (MB/s) | Cap for all torrents together |
| Seed for (hours, days or weeks) | A title stops after seeding this long |
| Stop at ratio | A title stops once uploaded divided by downloaded reaches this |

A title stops at whichever limit it reaches first, and never while you are watching it. **Resume** on the downloads page seeds it with no limit. Raising or removing a limit starts the titles it had stopped.

## `stderr` Risks to your account

- **Stopping early.** Stopping, deleting or a low limit can leave you with a hit-and-run. Seeding also pauses while your PC is off.
- **Partial downloads.** If you watch half a film or skip ahead, you only have those parts, and the tracker doesn't list you as seeding. See above.
- **Ratio.** Downloading counts against you unless the release is freeleech.

Check TorrentLeech's current rules, and use your profile there to see what has really been counted.

## `ulimit` Upload speed

Uploading is unlimited unless you set a cap. On a slow line, heavy uploading can slow down other things, including your own playback.

## `:51999` The BitTorrent port

Leechio works without any router changes. Forwarding **TCP port 51999** to your PC lets other peers connect to you, which usually means more upload. If your internet provider shares one public address between customers, forwarding won't work.

## `df -h` Disk space

Downloaded video stays in `%LOCALAPPDATA%\Leechio\engine\downloads` and is never cleaned up automatically. To free space, press **Delete** on a title on the [downloads page](http://127.0.0.1:7000/status). You can't seed a title after deleting it.
