# 🧱 SAN Manager

SAN Manager offers storage to other computers over iSCSI. A Windows PC, a Linux server or a VMware or Proxmox host connects to it and sees a disk that behaves like a local one, which it formats with its own file system.

<img alt="SAN Manager on its Overview tab: four targets, five LUNs, two connected initiators, the address to connect to and the sessions" src="../../assets/screenshots/apps/san.png" width="100%">

## Installing

Install **SAN Manager** from the [Extensions](../apps.md) page. It needs nothing else, but it needs space: each disk you offer is either a file on a storage volume or a whole disk or partition of your Ignis.

## A few words first

* A **LUN** is one disk you offer.
* A **target** is what the other computer connects to. It presents one or more LUNs.
* The other computer's iSCSI program is the **initiator**. Windows has one built in (iSCSI Initiator), and so do Linux, VMware and Proxmox.

## First steps

1. Open **SAN Manager** and go to **LUNs**. Press **Create LUN** and choose **File on a volume**: pick the **Volume** and the **Size (GiB)**, and choose **Thin** (takes space only as data is written) or **Thick** (reserves all the space now).
2. Go to **Targets** and press **Create target**. Give it a **Name** and tick the LUN.
3. Under **Who may connect**, keep **Any initiator** or choose **Only these initiators** and enter their names. Switch on CHAP if you want a password (see below).
4. On the other computer, connect to the address shown under **Connect to** on the **Overview** tab, for example `192.168.1.10:3260`. The new disk appears there; format it.

## What you find on its page

The page has three tabs. The **?** on the page opens the full help. The badge in the header shows **Running** and how many are connected, or **Off** when the app is turned off.

* **Overview**: tiles for the **Targets**, the **LUNs**, the initiators **Connected** and the space **Provisioned** (with how much is in use). **Connect to** lists your Ignis's addresses with port 3260, each with **Copy**. **Sessions** shows which initiator is connected now, from where, to which target.
* **Targets**: **Create target**, and **Edit** on each one. A target has a **Name** and an **IQN** (filled in from the name; change it only before an initiator knows it), the **Enabled** switch, its **LUNs**, **Who may connect** and CHAP.
* **LUNs**: **Create LUN**, and **Edit** to change the name, the targets and the size of a file LUN (it can grow, never shrink).

### Two kinds of LUN

* **File on a volume**: a disk image on a storage volume, from 1 GiB to 64 TiB.
* **Disk or partition**: a whole disk or partition of your Ignis. Disks that cannot be handed over are greyed out with the reason (the disk Ignis runs from, a storage volume, a disk passed through to a machine, and so on). **Read-only** lets the initiator only read it.

> [!WARNING]
> A disk is handed over as it is: whatever it holds now is what the initiator sees, and what the initiator writes replaces it.

### CHAP

**Require CHAP** makes the initiator give a user name and a secret of 12 to 16 characters (**Generate** makes one). **Mutual CHAP** has the target prove itself to the initiator too, with a second, different secret. A saved secret is never shown again.

## Connecting devices and apps

* **Windows**: open **iSCSI Initiator**, enter `192.168.1.10` under **Quick Connect**, connect to the target, then set up the new disk in **Disk Management**.
* **VMware, Proxmox and Linux**: add `192.168.1.10` (port 3260) as an iSCSI portal or target.
* For **Only these initiators**, enter each initiator's name exactly as it shows it (`iqn.…`, `eui.…` or `naa.…`).
* The firewall opens port 3260 while SAN Manager serves.

## Good to know

* A LUN with an ordinary file system (NTFS, ext4, XFS) belongs to **one computer at a time**. Two initiators writing to it at once destroy it. Only cluster file systems, such as VMFS or a Windows cluster's shared volumes, are made for that.
* iSCSI is not encrypted: CHAP checks who connects, but the data crosses the network in the clear. Use it only on a network you trust, never across the internet.
* After a LUN grows, the initiators see the new size once they rescan their disks.
* Each LUN keeps its serial number, so after a restart Windows and VMware see the same disk again, not a new one.
* An initiator that connects but sees no disk: check its name in the target's list, the CHAP user name and secret, and whether the LUN shows **Unavailable**.
* The **Schedules** page offers **Copy a file LUN**: the LUN's file is copied to a folder with the date and time in its name, and older copies are removed by count, age or size. A copy runs only while no initiator is connected (on the same btrfs volume it can run at any time).
* Turning the app off takes every target down and keeps all data. **Uninstall** removes the targets only; the LUN files and disks stay.
* **Delete LUN** offers to delete the file as well (ticked). A disk itself is never touched.

[All apps](README.md) · [Extensions page](../apps.md)
