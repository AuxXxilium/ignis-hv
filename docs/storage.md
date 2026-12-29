# 🗄️ Storage

Everything about disks and space is on the **Storage** page (in the **Host** group of the sidebar, beside **Monitor**). It has four tabs: **Storage** (your files: disk images, ISOs and machine folders), **Disks** (volumes, drives and adding storage), **Health** and **Analyzer**.

## Where your data lives

The installer set up one **data volume**, called **Appliance data** in the interface. It holds your machines, disk images, ISOs, containers, apps and settings, apart from the system, so an update never touches it. You can add more disks later as **storage volumes**.

## The Storage tab

<img alt="Files: the disk images with a folder per machine, the shares and the volumes on the left" src="../assets/guide/storage.png" width="100%">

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

<img alt="Storage › Drives: the volumes with their free space and their drives, and a free drive" src="../assets/guide/storage-disks.png" width="100%">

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

### Which filesystem

| | ext4 | XFS | btrfs | ZFS |
| :-- | :-- | :-- | :-- | :-- |
| **Good for** | Everything, the safe default | Large files such as disk images | Your files, with checksums and compression | Most protection, if you have memory to spare |
| **Layouts** | none, jbod, linear, RAID 0, 1, 5, 6, 10 | as ext4 | as ext4 | none, stripe, mirror, raidz1, raidz2, raidz3 |
| **Notices damaged data** | No | No (only its own bookkeeping) | Yes, except in the disk images folder | Yes, disk images too |
| **Data check repairs it** | No, a RAID counts mismatches | No, a RAID counts mismatches | Yes, from a second copy | Yes, from a second copy |
| **Compression** | No | No | Yes: fast or strong | Yes: fast or strong |
| **Deduplication** | No | Weekly or daily run | Weekly or daily run | While writing, needs a lot of memory |
| **SSD cache** | Yes | Yes | Yes | Yes, as L2ARC and SLOG |
| **[Encryption](#encryption)** | Yes | No, XFS cannot shrink to make room | Yes | No |
| **Memory** | Little | Little | Little | Up to an eighth of the RAM (at most 4 GB) for its cache |

* TRIM and spin-down work on all four
* The **Appliance data** volume the installer makes is always ext4. It can be encrypted too
* btrfs keeps disk images in a folder without copy-on-write, because a disk image on top of copy-on-write gets very slow. That folder has no checksums. ZFS checksums disk images as well
* ZFS cannot take disks out of a pool later, and a raidz cannot be made wider

**How fast**, compared with ext4 on the same SSD (ext4 = 100%), with each filesystem set up the way Ignis sets it up:

| | Large reads | Small random reads | Small random writes |
| :-- | :-- | :-- | :-- |
| **ext4** | 100% | 100% | 100% |
| **XFS** | about 100% | about 90% | about 80% |
| **btrfs**, disk images folder | about 100% | about 100% | about 100% |
| **btrfs**, your files | about 65% | about 100% | about 15% (20% without compression) |
| **ZFS**, disk images | about 60% | about 35% | about 5% |

* Large writes are left out: the same filesystem wrote between 0.2 and 1.4 GB/s from one run to the next on this SSD, more than the filesystems differed from each other
* btrfs checks every block of your files and writes changes to a new place (copy-on-write), which costs small writes most. Its disk images folder does neither, so disk images on btrfs are as fast as on ext4
* ZFS checks every block, disk images too, and writes in records, so a small change costs a whole record. Ignis gives disk images records of 16 KB and keeps them in ZFS's cache, which almost doubles small random reads compared with larger records. Its strength is protection, not speed
* On hard disks, all of them are limited by the disks and much closer together

Measured with fio in December 2026 on an Intel Core i5-14400 with an NVMe SSD, in a virtual machine with 4 cores and 4 GB of memory: 1 MB blocks for large reads, 4 KB blocks with 4 jobs for small random ones, 20 seconds each, the middle of 3 runs. Reads and writes go the way Ignis's machines do them: straight to the disk on ext4, XFS and the btrfs disk images folder, through the cache on btrfs files and ZFS.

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

### Encryption

The **Encryption** card on the **Disks** tab encrypts **Appliance data** and every ext4 or btrfs volume, one switch each, like FileVault on a Mac. Nothing is copied or erased: the volume is encrypted where it is, while your machines keep running on it.

* Turned on, it starts at the next restart and then runs in the background. The card shows how far it got. A power cut in between does no harm: it carries on at the next start
* You get a **recovery key** once, 48 digits. **Download** or copy it and keep it somewhere other than the appliance. **New recovery key** replaces it, and the old one stops working
* The key is kept on the system disk, so the appliance still starts by itself. What it protects are disks that leave the appliance: sold, sent for repair, or stolen on their own. Its disks cannot be read on their own without the recovery key
* A volume on the system disk itself, such as **Appliance data** on a single disk, takes its key along when that disk leaves. The card says so for such a volume. After a reinstall, only the recovery key opens it
* With the recovery key, an encrypted volume opens on any Linux (`cryptsetup open`) and on a new Ignis
* Turned off, the volume is decrypted in the background while it stays in use
* An SSD cache and a RAID stay as they are: the volume is encrypted once, above them, so the cache only ever holds encrypted blocks

It uses AES-XTS with 256-bit keys, the method FileVault, BitLocker and Linux's own disk encryption use. Most processors from the last ten years compute it in hardware (AES-NI). On one without it, the card warns you: the volume still works, but much slower.

**What it costs**, encrypted compared with the same volume unencrypted:

| | Large reads | Small random reads | Small random writes |
| :-- | :-- | :-- | :-- |
| **ext4**, processor with AES-NI | no difference | no difference | about -10% |
| **btrfs** disk images folder, with AES-NI | no difference | no difference | no difference |
| **ext4**, without AES-NI | -83% | no difference | -25% |
| **btrfs** disk images folder, without AES-NI | -84% | -45% | -35% |

* Measured as described under [Which filesystem](#which-filesystem), on a fast NVMe SSD: the worst case. With AES-NI an encrypted volume still read 6.4 GB/s. Where a column says no difference, encrypted and unencrypted runs differed by less than the runs of the same volume did
* Without AES-NI (the same processor with its AES instructions hidden from the virtual machine), an encrypted volume read about 1 GB/s and wrote about 0.3 GB/s at most. That is still faster than a hard disk or a SATA SSD (about 0.5 GB/s), so there you will hardly notice it
* 128-bit keys instead of 256-bit ones made no difference with AES-NI and read about 30% faster without it, so Ignis keeps 256-bit keys

## Shares

Shared folders for your computers (SMB like a NAS, SFTP, FTPS) and Drive in the browser come with the **Drive & Shares** app. See [Drive & Shares](apps/drive-shares.md).

## Storage Health

<img alt="Storage › Check: the data check, a healthy RAID 1 array and its filesystems" src="../assets/guide/storage-health.png" width="100%">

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
