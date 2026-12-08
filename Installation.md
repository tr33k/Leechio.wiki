```console
$ leechio install --help
install, upgrade, remove, or run from source
```

## `01` install --windows

1. Download `Leechio-Setup.exe` from the [latest release](https://github.com/tr33k/Leechio/releases/latest).
2. Run it. Windows SmartScreen says "unknown publisher" because the installer isn't code-signed. Choose **More info**, then **Run anyway**.
3. Tick **Start automatically when I log in to Windows** if you want that. You can change it later.

Node.js and Python come with the installer, so there's nothing else to install. It installs for your user only, in `%LOCALAPPDATA%\Leechio`, and doesn't need administrator rights.

Leechio runs in the background without a window. The Start menu has two entries:

- **Leechio** starts it and opens its page in your browser.
- **Stop Leechio** shuts it down.

Next: [Setup](Setup).

## `02` upgrade

Download the newer `Leechio-Setup.exe` and run it over your current copy. It stops the running copy for you and keeps your settings. If Leechio isn't running afterwards, start it from the Start menu.

## `03` uninstall

Remove **Leechio** under Windows **Settings > Apps**. The uninstaller asks whether to delete your saved login and downloaded video too. Choose **No** to keep them for a later install.

Before deleting downloads, check that you've [seeded them long enough](Seeding-and-ratio).

## `04` run --from-source

You need Node.js 18 or newer and Python 3.10 to 3.13. Python 3.12 is the safe choice.

```
git clone https://github.com/tr33k/Leechio.git
cd Leechio
npm run setup
npm start
```

Then open `http://127.0.0.1:7000/configure`.
