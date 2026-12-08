```console
$ leechio setup
login  ->  rss key  ->  stremio  ->  play
```

Start **Leechio** from the Start menu. The settings page opens in your browser.

## `[1/4]` Add your login

Pick one of the two tabs.

### `--password`

Your TorrentLeech username and password. This doesn't work if you have two-factor login (2FA) turned on.

### `--cookies` (works with 2FA)

1. Log in to torrentleech.org in your browser.
2. Press **F12** and open **Application > Cookies** (in Firefox, **Storage > Cookies**).
3. Copy the values of `tluid` and `tlpass` into Leechio.

Logging out of the website cancels these cookies. If you do, copy new ones.

On first setup, **Test login** checks your details without saving anything.

## `[2/4]` Add your RSS key

On TorrentLeech, go to **Profile > Edit profile** and copy your RSS key. Leechio uses it to download `.torrent` files.

## `[3/4]` Add it to Stremio

1. Press **Install in Stremio**. The addon address is copied to your clipboard.
2. In the **Stremio desktop app**, open **Addons**.
3. Paste the address into the search box and press **Install**.

The address looks like `http://127.0.0.1:7000/<random code>/manifest.json`. Stremio's website can't add it, so use the desktop app.

**Keep this address private.** Anyone who has it and can reach your PC can use your account through it.

## `[4/4]` Play something

Open a movie or episode in Stremio and pick a stream that starts with **Leechio**. The first start of a title can take a while, especially with few seeders.
