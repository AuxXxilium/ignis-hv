# 🗄️ Storage

Everything about disks and space is on the **Storage** page (in the **Host** group of the sidebar, beside **Monitor**). It has four tabs: **Storage** (your files: disk images, ISOs and machine folders), **Disks** (volumes, drives and adding storage), **Health** and **Analyzer**.

## Where your data lives

The installer set up one **data volume**, called **Appliance data** in the interface. It holds your machines, disk images, ISOs, containers, apps and settings, apart from the system, so an update never touches it. You can add more disks later as **storage volumes**.

## The Storage tab

<img alt="The Storage tab: the volumes at the top, and the disk images with a folder per machine" src="../assets/guide/storage.png" width="100%">

The cards at the top lead to **Appliance data**, its **Disk images** and **ISOs**, and each storage volume, with how full each is. Below them is a file browser for disk images, ISOs and machine files. Folders are named for what they hold; rest the pointer on a name to see its full path, and **Copy path** copies it.

### Disk images and ISOs

The toolbar acts on what you select, and each button shows its name when the pointer rests on it:

| Button | What it does |
| :-- | :-- |
| **+** (**New disk image**) | Makes an empty disk image |
| **Upload** | Uploads a file from your computer: an ISO, a disk image, an `.ova` |
| **New folder**, **Rename**, **Delete** | As in any file manager |
| **Convert** | Turns a disk from another hypervisor (`.vmdk`, `.vdi`, `.vhdx`) into `qcow2` or `raw`. The original is kept |
| **Move** | Moves a disk image to another volume, into its machine's folder there |
| **Expand** | Makes a disk image larger. Disks only grow, never shrink |

A right-click on a file, a folder or the list offers the same.

* **qcow2** grows as the guest writes, so the size you choose is a ceiling, and it can hold snapshots. **raw** is slightly faster but takes its full size at once. Choose qcow2 unless you have a reason not to
* A folder marked **Machine folder** belongs to the machine of that name: its disks, its UEFI settings and its TPM. It cannot be renamed
* A disk or ISO that a machine still uses cannot be deleted. Remove it from the machine first
* The largest file you can upload is 4 GB unless you change it under **System › Name & access › Uploads**. An upload that breaks off halfway leaves the old file untouched

## The Disks tab

<img alt="Storage › Disks: the volumes with their layout and settings, and the drives in the box" src="../assets/guide/storage-disks.png" width="100%">

**Disks** lists your storage volumes and every drive in the box.

**+** (**Add storage**) turns disks that Ignis does not use into a new volume. Only free disks are offered: anything Ignis runs from, or that holds a mounted volume or an array, is never listed.

> [!WARNING]
> Creating a volume erases the disks it uses, whole. A disk marked as already holding a filesystem or partitions holds somebody's data.

You choose a filesystem (ext4, XFS, btrfs or ZFS) and how the disks work together. Only what your number of disks allows is offered:

| Layout | What it means |
| :-- | :-- |
| **none** | One disk, one volume |
| **jbod** | A separate volume on each disk. Losing a disk loses only what was on it |
| **linear** | One volume across all the disks. Losing any disk loses the whole volume |
| **raid0** / ZFS **stripe** | Striped for speed and capacity, no redundancy |
| **raid1** / ZFS **mirror** | Every disk holds the same data |
| **raid5** / ZFS **raidz1** | Survives one disk failing (3 disks or more) |
| **raid6** / ZFS **raidz2** | Survives two disks failing (4 disks or more) |
| ZFS **raidz3** | Survives three disks failing (5 disks or more) |
| **raid10** | Striped mirrors: speed and redundancy, with an even number of disks (4 or more) |

When you pick the disks, the dialog suggests the layout that fits their number.

* **Look for existing storage** finds arrays and pools that an earlier installation left on the drives, and **Reclaim** mounts one again without erasing anything
* Removing a volume only unmounts it and stops listing it. It does not erase the disks. A volume a machine still uses cannot be removed
* A volume whose disks come late (a USB enclosure switched on after the start, a slow disk) is mounted as soon as they arrive

Machines, containers and backups can use any volume: a machine's disks go into its folder on the volume you pick. When a volume is not mounted, backups, exports and recordings meant for it are skipped with a message instead of filling the system disk.

### Settings of a volume

You choose these when you make a volume, and change them later with **Settings** in the volume's menu. Each is offered only where the volume's filesystem and disks can do it:

* **TRIM** (on SSDs): **Trim weekly (Sunday 03:00)** tells the SSDs which blocks are free, so they stay fast. **Trim now** in a volume's menu trims every volume whose TRIM is on, at once
* **Compression** and **Deduplication**: **Deduplicate now** runs deduplication at once, and its timer shows up on the **Schedules** page
* **Spin down when idle** stops a spinning disk after a time without use. It suits a disk of backups or media; a disk that holds a running machine is never idle long enough

### SSD cache

An **SSD cache** keeps the blocks a volume reads and writes most on fast SSDs. The volume stays on its disks, and the cache is added (**Add cache**) and removed (**Remove cache**) while the volume is in use. Only SSDs that are free are offered; nothing on a disk in use is ever touched. The SSDs you pick are erased.

| Kind | What it does |
| :-- | :-- |
| **Read cache** | One SSD or more. Writes go to the disks and the cache at the same time, so losing a cache SSD loses nothing |
| **Read-write cache** | Writes land on the SSDs first and reach the disks later, so it is always mirrored: 2 SSDs, or 4, 6 or 8 as RAID 10. Removing it writes everything back first |

It works on ext4, XFS and btrfs volumes. On a ZFS volume the SSDs join the pool instead: a read cache becomes an L2ARC, a read-write cache a mirrored log device (SLOG), which only speeds up synchronous writes such as databases and NFS.

## Shares

Shared folders for your computers (SMB like a NAS, SFTP, FTPS) and Drive in the browser come with the **Drive & Shares** app. See [Drive & Shares](apps/drive-shares.md).

## Storage Health

<img alt="Storage Health: the data check, a healthy RAID 1 array and its filesystems" src="../assets/guide/storage-health.png" width="100%">

**Health** shows what a disk's own verdict alone does not: the errors the filesystems, arrays and pools have recorded, storage errors in the system log, each disk's error log and self-tests. Opening the page never wakes a disk that has spun down. Everyone signed in can read it; starting a test needs the storage permission.

### The data check

A mirror or a RAID 5 keeps a second copy of everything, but only the copy that is read is ever looked at. A sector going bad on the other disk goes unnoticed until the first disk fails, which is when a damaged array turns into lost data. The **data check** reads every copy and compares them, so damage is found while there is still a good copy.

* **Check all now** starts one at once. It gives way to your machines and takes hours on large disks
* **Check on the first Sunday of each month** schedules it, which is what most people want. The task appears on the **Schedules** page
* btrfs and ZFS repair what they find from the other copy. A RAID array counts **mismatches**: a few after a check can come from writes in flight, a number that grows from check to check means a disk is returning bad data

### Disks

* **Read disk logs** asks every awake disk for its health verdict, its error log and its last self-test. A sleeping disk is skipped, not woken
* **Bad sectors**: **unreadable** ones the disk could not read yet, **replaced** ones it moved to spares. A number that keeps rising means a disk to replace
* **Cable errors** usually mean a cable or a port, not the disk
* **Self-test**: a short one takes minutes, a long one most of a day. **Surface scan** reads every sector from Ignis and names the ranges it could not read

Spin-down and TRIM are set on the **Disks** tab (see [Settings of a volume](#settings-of-a-volume)).

A failing disk, an array missing a disk, filesystem errors and unreadable sectors also appear under the bell, and by email if you set that up (see [System › Email & notifications](system.md#email--notifications)).

## Storage Analyzer

**Analyzer** shows what uses the space on your volumes:

* **Space by folder**: a map of the folders; click one to look inside
* **By kind of file** and **By last change**
* **Biggest files** and **Biggest folders**
* **Duplicates** (files of 1 MB or more that are the same), **Empty folders**, and files **Not changed for three years**
* **Growth**: how the used space grew day by day

It scans every night (02:30 unless you set another time) and when you press **Scan now**, at the lowest priority so your machines do not notice it. A right-click on a file or folder opens it in Storage, copies its path, or moves a file in a share to that share's recycle bin, from where Drive can restore it. Every list can be saved as CSV.

---

[Back to the guide](README.md) · Next: [Network](network.md)
