# 💾 Backup & Sync

Backup & Sync is one page for backups and cloud sync. **Backup** makes encrypted, versioned backups of your folders, your computers and your VMware and Hyper-V machines, to a disk, another Ignis or the cloud. **Ignis Recovery** brings a failed computer back whole. **Cloud Sync** keeps folders in step with Google Drive, OneDrive, Dropbox, S3 and many more.

<img alt="Backup &amp; Sync: five backup tasks with their source, destination, schedule and last run, and the cloud sync tasks below them" src="../../assets/screenshots/apps/backup.png" width="100%">

## Installing

Install **Backup & Sync** from the [Extensions](../apps.md) page. It is a package: Backup and Cloud Sync come together, and one switch turns both on or off.

Some backups take space on your Ignis itself: backups from another computer over SSH, from an SMB share or from ESXi are first copied into a mirror, which takes as much space as the source.

## First steps

1. Open **Backup & Sync** and go to **Destinations**. Press **Add destination** and choose where backups go.
2. Every destination gets its own encryption password. The **Recovery kit** opens right after: **Copy** it or **Save as a file**, and keep it somewhere other than your Ignis.
3. Go to **Tasks** and press **New backup task** (it stays greyed out until there is a destination). Choose what to back up, **Where to**, **When** and **Versions kept**.
4. Press **Back up now** to make the first backup straight away.

> [!WARNING]
> Without the recovery kit's password nothing in a backup can be read, not after a reinstall and not by anyone. Lose your Ignis and the password together, and the backups are lost too.

## What you find on its page

The page has four tabs. The **?** on the page opens the full help. Right-click a row (or press and hold it on a touch screen) for its actions.

* **Tasks**: your backup tasks, and below them the **Sync tasks** of Cloud Sync. Each backup task has **Back up now** (or **Stop**), **Restore**, **Edit**, **Log** and **Delete**. **Machine backups in Schedules** lists the backups of your Ignis machines (as an OVA) and LXC containers that run as tasks on the **Schedules** page; **Open Schedules** goes there to change them.
* **Destinations**: where backups go, and below them the **Cloud connections** of Cloud Sync. **Check** reads back part of a backup and tells you whether it is in order.
* **VM hosts**: your VMware ESXi or vCenter and Hyper-V hosts.
* **Computers**: computers that send their own backups, their system backups, and the **Ignis Recovery** downloads.

### What you can back up

* **Folders on this appliance**: folders in your shares, on another storage volume or on a USB disk.
* **A computer or server, over SSH**: nothing is installed there. You add the key the page shows to that computer and press **Test the connection**.
* **A shared folder (SMB)**: a Windows share or another server's.
* **Virtual machines (ESXi, Hyper-V)**: the VMs of a host from **VM hosts**. Nothing is installed in the VMs.

### Where backups can go

**A folder on a volume or USB disk** (an empty folder), **A server over SFTP**, **Another Ignis**, **S3 or an S3-compatible service**, **Backblaze B2**, or **A Cloud Sync connection**.

**Connect a backup that is already there** attaches an existing backup with its password, for example after a reinstall.

### Restoring

**Restore** opens the restore panel. Pick a version and browse its folders. **Download** gives you one file; **Restore** puts a file or folder back into a folder you choose. A file with the same name there is replaced.

For a backed-up VM, **Restore** offers **Run it on this appliance**: it becomes a machine on the [Virtual Machines](../machines.md) page, on a private network. Or choose **Back to an ESXi or Hyper-V host** to restore it there as a new VM; the original is left as it is.

## Cloud Sync

Cloud Sync keeps folders on your Ignis in step with cloud storage: Google Drive, OneDrive, Dropbox, Box, pCloud, MEGA, S3, Backblaze B2, WebDAV, SFTP and many more.

1. Under **Destinations**, press **Add connection**, give it a **Name** and pick the **Provider**, then answer its questions one by one. For Google Drive, OneDrive, Dropbox and others, **Sign in** opens the provider's page. After you allow access, the tab ends on an address starting with `http://127.0.0.1:53682/` that cannot be opened. That is expected: copy the whole address, paste it into the field and press **Finish**.
2. Under **Tasks**, press **New sync task**. Choose the connection, the **Folder in the cloud** and the **Folder here** (in a share or on a storage volume).
3. Choose the **Direction**: **Upload: here to the cloud**, **Download: the cloud to here** or **Both ways**.
4. For one direction, choose **Deletions**: **Mirror** deletes on the other side what the original no longer has; **Copy** never deletes. With versions kept, replaced and deleted files go into a `.cloudsync-versions` folder instead.
5. Choose when it runs: by hand, every 15 minutes, every hour, every 6 hours or once a day.

## Connecting devices and apps

* **Your computers**: on **Computers**, **Add computer** gives you a ready setup script for Windows, macOS or Linux with [restic](https://restic.net). The [Ignis app](../../tools/README.md) backs up your computer too, and can make a system backup of the whole disk.
* A computer can add backups but never delete one, so a computer that is taken over cannot take its backups with it. Old versions are cleaned up on your Ignis.
* **Another Ignis**: add the first Ignis under **Computers** on the second one, then use its address, user and password as an **Another Ignis** destination. Good for a copy at a friend's house.
* **Hyper-V**: over WinRM on port 5986; the page shows the PowerShell commands to run once on the host.
* Computers and Hyper-V hosts send their data to your Ignis on port 8077. The firewall opens it on home networks while Backup runs.

### Ignis Recovery

To bring a whole computer back, start it from **Ignis Recovery**: the ISO for a CD or a VM, or the image for a USB stick, both on **Computers**, or over the network (**Network & Firewall › Network boot**, see [Network](../network.md)). It finds your Ignis, asks you to sign in, and lets you pick the computer, the backup and the disk. Everything on that disk is replaced, and the disk must be at least as large as the one that was backed up.

You can also open a partition of a system backup and take single files out of it.

## Good to know

* Only what changed since the last run is sent, and data that is the same in many files is stored once.
* At most two backup tasks and two sync tasks run at once; the others wait their turn.
* **Incomplete** means some files could not be read (open, locked or without permission); **Log** names them.
* **Download** with **Mirror** and no versions kept deletes files here that the cloud does not have, for good. The page asks before saving such a task.
* A two-way sync keeps both copies of a file changed on both sides: the older one gets a number in its name.
* Restoring a whole Windows disk onto different hardware may not start. The same computer, or one with a larger disk, works.
* Anyone may look at the page; changing anything or restoring needs the **Storage** permission.
* Failed or incomplete runs are reported under the bell.
* A system update or uninstalling keeps destinations, tasks, hosts, the computers' backups and the mirrors.
* Deleting a task leaves its backups at the destination, where **Restore** still finds them. **Remove** on a destination only makes Ignis forget it; the backups there stay.
* Deleting a sync task or a cloud connection never deletes anything in the cloud or in your folders.

[All apps](README.md) · [Extensions page](../apps.md)
