# 🔄 Ignis Sync

Ignis Sync keeps folders the same on your Ignis, your phones and your computers. It uses Syncthing: your devices connect to Ignis directly, end-to-end encrypted, with no account and no cloud service in between. A change on one side reaches the others.

<img alt="Ignis Sync: five synced folders with their state, and a device asking to connect at the top" src="../../assets/screenshots/apps/sync.png" width="100%">

## Installing

Install **Ignis Sync** from the [Extensions](../apps.md) page. It needs nothing else.

On each phone or computer you want to sync, install a Syncthing app:

* **Windows, macOS and Linux**: [Syncthing](https://syncthing.net/downloads/)
* **Android**: [Syncthing-Fork](https://github.com/Catfriend1/syncthing-android)
* **iPhone and iPad**: [Möbius Sync](https://www.mobiussync.com/)

## First steps

1. Open **Ignis Sync** and press the gear. It shows your Ignis's name, its device ID and the same ID as a QR code.
2. In the Syncthing app on your phone or computer, add a device: scan the code, or paste the ID (**Copy ID** copies it).
3. A notice **… wants to connect** appears at the top of the page. Press **Add device**. (**Ignore** stops that device from being asked about again.)
4. On the **Folders** tab, press **Add folder**. Give it a **Name**, pick the **Folder here** with **Browse**, and tick the device under **Shared with**.
5. Accept the folder in the app on your device. Syncing starts.

You can also start from Ignis: on the **Devices** tab, **Add device** takes the other device's **Device ID** (in the app: its settings, or "Show ID") and a **Name**.

## What you find on its page

The page has two tabs. Its settings sit behind the gear, and the **?** next to it opens the full help.

* **Folders**: each folder with its state (**Up to date**, **Syncing** with the amount left, **Scanning**, **Paused**, **Stopped**, or a number of files not synced), its size, its devices and how old versions are kept. Each folder has **Edit**, **Pause** or **Resume**, **Rescan** (look for changes now), **Leave out**, **Why** (only when files are not synced) and **Remove**.
* **Devices**: your paired phones and computers, and whether they are connected.

When a device offers a folder of its own, a notice **… offers the folder …** appears. **Accept** lets you choose where it goes on Ignis, **Share** adds the device to a folder you already have, and **Ignore** declines it. Folders are never accepted without you.

### A folder's settings

* **Folder here**: in a share or on a storage volume. Without one, a new folder is made for it. The place is chosen once: to move a folder, remove it and add it again.
* **This appliance**: **Sends and receives**, **Only sends** (changes on the devices are not taken here) or **Only receives** (changes made here are not sent).
* **Shared with**: the devices that get this folder.
* **Paused**: keeps the folder but stops syncing it.
* **Replaced and deleted files**: what happens to a file another device changed or deleted. The old copy goes into a `.stversions` folder inside the folder: **Kept for a number of days** (7 unless you change it, the default), **Kept as the last few versions**, **Kept in steps: hourly, daily, weekly**, or **Not kept**.
* **Leave out**: patterns that are not synced, one a line, such as `*.tmp` or `/Cache`.

### Settings (the gear)

* **This appliance's name on the devices**: what the apps call your Ignis. It starts as Ignis's host name, for example `ignis`.
* **Find devices on the same network**.
* **Find devices over the internet (Syncthing's discovery servers)**: lets a phone away from home find your Ignis. The discovery servers learn the device ID and address, not your files.
* **Use relays when no direct connection works**: traffic then passes through a public Syncthing relay, still end-to-end encrypted.
* **Upload limit** and **Download limit** in KB/s, 0 for no limit. Devices on the same network are not limited.

## Connecting devices and apps

* At home, devices find Ignis by themselves.
* Away from home, a device needs **Find devices over the internet**, and usually **Use relays**, on both sides.
* While Ignis Sync runs, the firewall opens TCP and UDP 22000 for the connections and UDP 21027 to find devices on the local network.

## Good to know

* Syncing is not a backup: a file deleted on one device is deleted everywhere. Keep old versions with **Replaced and deleted files**, or back up the folder too.
* A folder with files not synced: **Why** lists each file and the reason, often a name the other system does not allow, or a full disk.
* A device that shows **Not connected**: check that the app runs on it and that the device is not paused there or here.
* Each device keeps its own **Leave out** list, so a pattern set on Ignis does not stop another device from syncing that file with the others.
* A folder that stops, or has files it cannot sync, rings the bell once.
* Syncthing's own web interface is not reachable; this page is how you run it. Syncthing is updated together with the app.
* Your folders are ordinary folders, so you can also open them in [Drive & Shares](drive-shares.md) and back them up with [Backup & Sync](backup-sync.md).
* Updates and **Uninstall** keep Ignis's identity (its device ID and key), its pairings and its settings: paired devices still know your Ignis, and installing again brings back the same ID.
* **Remove** on a folder or a device never deletes files, on Ignis or on the devices.

[All apps](README.md) · [Extensions page](../apps.md)
