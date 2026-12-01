# ⬇️ Download Station

Download Station downloads web links, torrents and magnet links straight onto your Ignis, into a folder you choose. The downloads run on Ignis, so they carry on with your browser closed and your PC off, and pick up where they stopped after a restart or an update.

<img alt="Download Station: a queue of eight downloads with progress bars, their state, speed and time left, and Pause all, Resume all and Clear finished above" src="../../assets/screenshots/apps/downloads.png" width="100%">

## Installing

Install **Download Station** from the [Extensions](../apps.md) page. It needs nothing else.

With [Drive & Shares](drive-shares.md) you can save downloads into a share, so you reach them over the network and in Drive. Make sure the folder you download to has enough free space.

## First steps

1. Open **Download Station** and press the gear. Under **Download to**, pick where new downloads go: **Downloads**, the folder of a share, or **Another folder…** on a storage volume.
2. Press **+** (**Add**) at the top. Paste one link a line on **Links**, or choose files on **Torrent file** or **Metalink file**.
3. Check **Save to** and press **Add**. The download appears in the list.

You can also drop .torrent and metalink files anywhere on the page.

## What you find on its page

The **?** on the page opens the full help, and the gear opens the settings. The badge in the header shows **Running**, or **Stopped** when the app is turned off.

* **The list**: every download with its name, progress, size, state, speed and time left. **All**, **Downloading**, **Paused**, **Finished** and **Errors** choose what it shows, and the search line filters by name.
* **Pause** and **Resume** on a row, or **Pause all** and **Resume all** for the whole queue. A failed download has **Retry**, which carries on where it stopped.
* **Details** (or a click on the row): **General**, **Files**, and for a torrent also **Peers** and **Trackers**.
* **Remove** takes a download off the list. Its files stay, unless you tick **Also delete what was downloaded**.
* **Clear finished** takes every finished, failed and removed download off the list. Their files stay.
* **Open folder in Drive** (in a download's details or its right-click menu) opens the folder in Drive, when it is in a share you can open.

### Adding downloads

* **Links**: http, https, ftp, sftp or magnet, one a line. **Load links from a file** adds the lines of a .txt or .lst file.
* **Torrent file**: **Choose .torrent files** (up to 8 MB each).
* **Metalink file**: **Choose metalink files** (.meta4 or .metalink). Each file it names is fetched from its mirrors and checked against its checksum.
* **Show options**: for links behind a login, **User name** and **Password**, a cookie, a referer, a **User agent** and **More headers, one a line**. They apply to this add only and are not kept.
* **Save as** gives one link's file another name. **These links are mirrors of one file: fetch it from all of them at once** makes up to 50 links one download.
* **Add paused** queues the downloads without starting them.

### Settings (the gear)

* **Download to**: the default folder.
* **Queue**: **Downloads at once** (3 unless you change it, up to 20), and the **Download limit** and **Upload limit** in KB/s (0 = none).
* **BitTorrent**: how long a finished torrent keeps seeding (**Seed until share ratio**, 1.0 by default, or **Seed at most** some minutes), the **Listening port** (51413 by default) and **Find peers without a tracker (DHT)**.

Changing the port, DHT or the seeding time restarts Download Station: every download pauses for a moment, none is lost.

## Downloading at night

The **Schedules** page has **Pause all downloads**, **Resume all downloads** and **Set the speed limits**. For a slower night window, add two **Set the speed limits** tasks: one in the evening, one in the morning.

## Connecting devices and apps

* For torrents with few peers, the listening port (51413) must be reachable from the internet. The firewall on Ignis opens it while Download Station runs; a router in front of Ignis needs it forwarded too.
* A magnet link without trackers stays at **Getting info** until a peer sends its torrent; that needs DHT on.

## Good to know

* A file with the same name in the folder is never overwritten: the new one gets a number added to its name.
* **Also delete what was downloaded** deletes the files for good, also a finished torrent that is still seeding.
* HTTPS links are checked: a link with a self-signed certificate is refused.
* For a link that needs a login, use **User name** and **Password** under **Show options**, not an Authorization header.
* Downloads can go only into **Downloads**, a share or another storage volume.
* Finished downloads from before the last restart stay listed (the last 500), but without their details.
* Your downloads are ordinary files in the folder they were saved to; Download Station keeps no copy of its own.
* An update keeps the queue, the settings and the list of finished downloads. **Uninstall** removes them, but never the downloaded files.

[All apps](README.md) · [Extensions page](../apps.md)
