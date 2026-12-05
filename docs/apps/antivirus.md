# 🛡️ Antivirus

Antivirus scans your shares, and if you like the system itself, for viruses, trojans and other malware with ClamAV, the open-source scanner. It scans when you start a scan, on a schedule, and, if you want, every new file as it arrives. Infected files go into a quarantine, and the virus definitions update themselves.

<img alt="Antivirus on its Overview tab: the virus definitions, a clean last scan, two files in quarantine and the scanner loaded and watching new files" src="../../assets/screenshots/apps/antivirus.png" width="100%">

## Installing

Install **Antivirus** from the [Extensions](../apps.md) page. It scans the shares you made in [Drive & Shares](drive-shares.md); you can add other folders to scan as well.

* When it first starts, it downloads the virus definitions (about 110 MB).
* Memory: the scanner takes about 1 GB while it runs. With **Keep the scanner loaded** on, it keeps that memory all the time.

## First steps

1. Open **Antivirus**. The **Overview** tab shows whether the virus definitions are there yet.
2. Press **Scan everything** to scan every share once. Or pick one place in the list beside it (a share, **System** or **Another folder…**) and press **Scan this folder**.
3. For regular scans, add a **Scan for viruses** task on the **Schedules** page, for example every night.
4. If you want files checked as they arrive, open the settings (the gear) and switch on **Scan new files as they arrive**.

## What you find on its page

The page has four tabs. Its settings sit behind the gear, and the **?** next to it opens the full help.

* **Overview**: the **Virus definitions** with their last and next update and their size, the **Last scan**, what is **In quarantine** and the **Scanner** state. Start a scan here, in one line: **Scan everything**, or one share, **System** or another folder. **Update now** fetches new definitions at once.
* **Findings**: the infected files found, the newest first.
* **Quarantine**: the files that were moved away. **Restore** puts a file back; **Delete for good** removes it. **Not a threat** tells the scanner never to report that signature again.
* **History**: every scan, with when it ran, how long it took and what it found.

A finding's **...** menu (or a right-click on its row) also has **Exclude this folder**, which leaves the folder the file is in out of every future scan.

### Settings (the gear)

* **What a full scan covers**: **Every share**, **More folders**, and **Leave out disk images and ISOs** (on by default: a machine's disk is one huge file the scanner cannot usefully look into).
* **Leave out these folders** and **Leave out these kinds of files**, such as `*.iso`, `*.vmdk` or `backup-*`. They apply to every kind of scan.
* **When a virus is found**: **Move them into the quarantine** or **Only report them**.
* **Scan new files as they arrive**, in all shares or only the ones you tick. It needs **Keep the scanner loaded**.
* **Virus definitions**: **Update automatically** (every 24 hours unless you change it) and **Update before each scan**.
* **Limits**: **Largest file to scan**, **Most to read inside one file**, **Archives within archives** and **Look inside archives** (ZIP, RAR, 7z, TAR and documents with embedded files).
* **Never report these signatures**: the list made with **Not a threat**. **Report again** takes one back.

### Scanning the system

**System** in the scan list checks Ignis itself: its programs, settings and apps. What it finds there is reported, but never moved into the quarantine, because moving a system file could stop your box from working.

## How it tells you

When it finds something, the bell at the top says so. If **System › Email & notifications** sends security messages by email or webhook, you get them there too (see [System](../system.md)).

## Good to know

* It finds viruses; it does not block files. A new file can be opened until it has been scanned, which takes a few seconds.
* Scans run at low priority, so your machines and containers keep their speed.
* Files larger than the limits in the settings are skipped.
* Without **Keep the scanner loaded**, every scan first loads the definitions, which takes 10 to 20 seconds.
* Definitions also update on a schedule with an **Update the virus definitions** task on the **Schedules** page.
* Changes in the settings wait in the bar at the bottom until you press **Save** or **Discard**.
* Antivirus also watches shares you add or choose after it started.
* Your files stay where they are. Only infected files are moved into quarantine, with a note of where each came from. **Restore** puts a quarantined file back in its place (next to the original name if a new file has taken it).

[All apps](README.md) · [Extensions page](../apps.md)
