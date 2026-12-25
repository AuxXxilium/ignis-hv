# 🖥️ Virtual machines

A virtual machine is a whole computer inside Ignis: its own processor cores, memory, disks, network card and screen. Windows, Windows Server, Linux and many other systems run in one. Everything about machines is on the **Virtual Machines** page.

<img alt="The Virtual Machines page: the list of machines beside the page, and six machines, four of them running" src="../assets/guide/machines.png" width="100%">

Each machine is a card: its name and description, its state, what it has (cores and memory, firmware, network, disks, passthrough) and, when a guest agent runs inside it, its own name and addresses. A coloured edge shows the state: green while it runs.

## Creating a machine

1. Put the installer ISO of your operating system on Ignis: **Storage › ISOs**, then **Upload** (see [Storage](storage.md))
2. On **Virtual Machines**, press **+** (**New machine**) in the page header
3. Pick the **Guest OS** first: **Windows 11**, **Windows 10**, **Older Windows (7, 8.1)**, **Windows Server**, **Linux** or **Other / not set**. The machine is filled in for that system, for example Windows 11 with a TPM 2.0, Secure Boot, 4 cores, 8 GB of memory and a 64 GB disk
4. Give it a name, and pick the installer ISO on **Storage & Boot**. The editor makes the system disk with the machine, so a new machine needs only the ISO
5. **Save**, then **Start** it and open its screen with **Display**

<img alt="A new machine: the Guest OS picked first, with cores, memory and firmware filled in for it" src="../assets/guide/vm-new.png" width="100%">

Nothing has to be right the first time. Change anything the guest system filled in, and every setting can be changed later, while the machine is stopped. A new machine never overwrites the disk of an existing one with the same name.

Every machine keeps its files in a folder of its own, named after it: its disks, its UEFI settings and its TPM. On the **Storage** page these folders are marked **Machine folder**.

## The machine editor

<img alt="The machine editor on its General tab, for a Windows 11 machine with TPM 2.0 and Secure Boot" src="../assets/guide/vm-editor-general.png" width="100%">

The editor has these tabs:

| Tab | What you set there |
| :-- | :-- |
| **General** | **Guest OS**, name and description, **Architecture**, **Cores**, **CPU** model, **Memory (MB)**, **Firmware** (BIOS or UEFI), **TPM**, **Secure Boot**; with **Extended settings** on also **Chipset** and **System UUID** |
| **Storage & Boot** | The disks: a new disk image, an **Existing image** or a whole **Physical disk**, each with its **Interface**, **Format** and size. Also the **CD/DVD drives** (**Add drive** adds another one, for example for the Windows drivers) and what to **Boot from** |
| **Network** | Network adapters: the **Network** they are on, the **Model**, the **MAC address** and a **VLAN** |
| **Display** | The **Display adapter** and the **Serial console** |
| **Passthrough** | Real PCI devices and USB devices for this machine |
| **Access** | Who may reach this machine (see [Users](users.md#who-reaches-which-machine)) |

**Extended settings** in the editor's header shows the settings that have a good default for almost every machine: sockets, core pinning, core type, the memory reservation, chipset, system UUID and more. With it on, a **Test devices** tab appears as well. **Start automatically** in the header starts the machine when Ignis starts (see below).

The **?** in the editor's header explains each tab in detail.

### Architecture

**x86-64** is the host's own architecture and runs at full speed. **ARM** and **RISC-V** machines are emulated: they run, but roughly ten to fifty times slower. They are for trying an image, not for daily use.

### Cores and sockets

**Cores** is how many processors the guest sees. **Pin** beside it opens a map of the host's cores, to tie the machine to the ones you pick; normally you leave it alone.

With **Extended settings** on, **Sockets** says how many separate processor chips the guest believes it has. Leave it at one socket unless a licence counts sockets. On a processor with performance and efficiency cores (Intel from the 12th generation, some AMD), **Core type** can keep a machine on one kind of core.

### CPU models

**CPU** sets which processor the guest sees:

* **Host passthrough**: every feature of your own processor. The fastest choice, and the default
* **Host + nested virtualisation**: the same, and the guest can run virtual machines of its own
* **Generic (qemu64)**: a plain processor that runs almost anywhere
* **A named generation**, from Intel Core 2 to Xeon 6 and from AMD Phenom II to Ryzen 9000 (Zen 5): the guest keeps seeing that processor when you move it to other hardware. Ignis checks which of them your host can offer

### Memory

**Memory (MB)** is how much memory the guest sees. Ignis keeps 2 GB of the host's memory for itself, so a machine can be given at most the rest: the hint under the field says how much, and how much is free right now. A machine set higher than this host can give (for example one imported from a bigger host) asks you to lower it before it starts.

Two more settings sit beside it with **Extended settings** on:

* **Reservation**: **None** shares the host's memory with every other machine; the host hands it out as the guest uses it. **Reserve** claims all of it before the guest starts, and refuses to start the machine if the host cannot cover it. **Reserve and lock** also keeps it from ever being swapped out. A reserved machine takes a little longer to start
* **Return freed memory**: memory the guest frees (after a large copy or a build, for example) goes back to the host while the machine runs. **Automatic** does this for Linux guests; **On** and **Off** decide it for this machine. A Windows guest needs the virtio balloon driver for it. It is never used with a reservation or with a passed-through PCI device; the hint under the field says what applies to this machine

How the host itself makes its memory go further (compressed swap, and merging identical memory of several machines) is on **System › Kernel & memory**. See [System › Kernel & memory](system.md#kernel--memory).

### BIOS or UEFI

**UEFI (OVMF)** is the modern choice and is needed for most graphics card passthrough and for Windows 11. **BIOS (SeaBIOS)** starts older systems.

### Windows 11: TPM and Secure Boot

Windows 11 installs without any workaround:

1. Set **Firmware** to **UEFI (OVMF)**
2. Set **TPM** to **TPM 2.0**. The TPM is kept with the machine, so what Windows stores in it (BitLocker keys, for example) survives a restart
3. Optionally set **Secure Boot** to **On (Microsoft keys)**: only signed boot loaders start then, which means Windows and the Linux systems that boot through shim (Ubuntu, Debian, Fedora, openSUSE and most others). It needs the **q35** chipset
4. Check that **Guest OS** on **General** says **Windows**. This is the one setting that makes Windows noticeably faster in a machine. A new machine with **Windows 11** picked gets all of this filled in for you

> [!TIP]
> Keep your BitLocker recovery key somewhere else. A disk sealed to the machine's TPM needs that TPM to open.

### Windows and the virtio drivers

A new machine gets fast virtio devices, and Windows has no drivers for them. The Windows installer then shows **no disk to install to**. That is not a fault:

1. Download the virtio-win ISO (the **?** of the editor links to it) and upload it to **Storage › ISOs**
2. Add it as a second drive with **Add drive** on **Storage & Boot**
3. In the Windows installer choose **Load driver** and pick `vioscsi` from that drive for the disk
4. After the installation, install everything on the drive: the network driver, the balloon driver and the guest agent

A new machine with a Windows **Guest OS** starts with exactly that: its disk on **SATA** and its network card an **e1000**, which Windows has drivers for built in. Switch them to virtio once the drivers are in, for more speed.

## Installing an operating system

1. Start the machine with the ISO in its CD/DVD drive
2. Press **Display** to open its screen and install as on a real PC
3. When the installation is done, remove the ISO from the drive in the editor, or leave the drive empty

A running machine's menu has **CD/DVD drives**: insert an ISO, change it or eject it without stopping the machine. Only the drives the machine was started with can take a disc.

Install the **guest agent** in every machine if you can (on Linux the package is usually `qemu-guest-agent`, on Windows it comes with the virtio-win ISO). The card then shows an **Agent** badge, the guest's own name and its addresses, and **Shut down** works more reliably.

## The screen in the browser

**Display** opens the machine's screen in a window of its own. Its toolbar has **Send Ctrl+Alt+Del**, **Fit to window**, the keyboard layout of the machine (pick one when it differs from yours, so what you type arrives as typed), **Shut down**, **Reset**, **Power off** and **Reconnect**. If your browser blocks the window, allow pop-ups for your Ignis address.

The screen can only be opened by someone signed in to Ignis who may use that machine's console.

## Starting and stopping

The buttons on a card show their icon; rest the pointer on one to see its name.

| Button | What it does |
| :-- | :-- |
| **Start** | Starts the machine |
| **Display** | Opens its screen |
| **Shut down** | Asks the guest to shut down cleanly, through the guest agent or the power button |
| **Edit** | Opens the editor (the machine has to be stopped to change it) |
| **…** | The menu with the rest: **Power off**, **Reset**, **Pause** and **Resume**, **CD/DVD drives**, **Snapshots**, **Clone**, **Export JSON**, **Export OVA**, **Reset firmware**, the **Serial console** or **QEMU log**, **Delete**. A right-click on the card opens it too |

**Power off** is like pulling the cord and **Reset** like pressing the reset button: both lose unsaved data in the guest.

Each running machine's card shows its CPU and memory use as it happens. **Live updates** in the account menu says whether the page keeps refreshing or pauses after a while.

### Start automatically

**Start automatically** in the editor's header starts the machine when Ignis starts, and the field beside it says how many seconds after (0 to 600). Machines start in that order, the soonest first: a router at 0, what depends on it later. While a machine waits, its card counts down. When Ignis shuts down, it shuts the machines down cleanly first.

## Snapshots and backups

A **snapshot** keeps a machine's disks as they are, so you can go back to that moment. Open **Snapshots** in the machine's menu to take one, go back to one or delete one. The machine has to be stopped for it.

* Disks in the **qcow2** format keep snapshots inside the image and cost almost nothing
* **raw** disks copy the whole file for each snapshot
* A machine with a **physical disk** cannot have snapshots

> [!IMPORTANT]
> A snapshot is not a backup: it lives in the same file on the same host. For a real backup, use **Export OVA** or a backup task.

A **backup** is a complete copy of the machine as an `.ova` file in a folder you choose, ideally on another volume or disk. Make them on a timetable on the **Schedules** page with the action **Back up as an OVA**, and Ignis deletes old ones by count, age or size. A running machine is shut down for its backup and started again afterwards. See [System › Schedules](system.md#schedules).

**Backup & Sync** can also back up your machines' folders elsewhere; see [Backup & Sync](apps/backup-sync.md).

## Cloning a machine

**Clone** in the menu of a stopped machine copies it with all its disk images under a new name. The copy gets its own identity and an empty TPM of its own, and opens in the editor. Physical disks are not copied, and passed-through PCI devices only if you tick that.

## Importing and exporting

**Import** in the page header brings in a machine from a file that is already on Ignis (upload it on the **Storage** page first):

* an appliance (`.ova`, or an `.ovf` with its disks)
* a VMware machine (`.vmx`) or a VirtualBox machine (`.vbox`)
* a single disk image, which becomes a new machine
* a definition another Ignis exported (`.json`); the dialog can also upload one from your computer

The disks are converted to `qcow2` into the new machine's folder, the originals are kept, and the machine opens in the editor so you can check it before its first start.

To move a machine elsewhere, a stopped machine's menu has **Export JSON** (the settings alone, for another Ignis) and **Export OVA** (the whole machine with its disks, which VMware, VirtualBox and Proxmox can import).

A disk copied from another hypervisor (`.vmdk`, `.vdi`, `.vhdx`) has to be converted before a machine can start from it. The editor offers that on the disk itself, and **Storage** has **Convert**.

## Making a disk larger

**Expand** on the **Storage** page, or on the disk in the editor, makes a disk image larger. Disks only grow, never shrink. Then enlarge the partition inside the guest: Disk Management on Windows, or your distribution's tools on Linux.

## Passthrough: real hardware for a machine

<img alt="The Passthrough tab of the editor: a graphics card with its audio part, and a USB receiver" src="../assets/guide/vm-editor-passthrough.png" width="100%">

A machine can drive a real device directly:

* **A graphics card** for gaming, video work or a desktop with full speed. It needs **UEFI**, and VT-d or AMD-Vi turned on in the BIOS. A card and its own HDMI audio belong together: give both to the same machine. **Display** on the Passthrough tab decides whether the browser console stays as well
* **Other PCI devices**: a network card, a disk controller, a TV card
* **USB devices**: a Zigbee stick, a licence dongle, a keyboard receiver. They are picked by their id and move to the machine while it runs
* Two USB devices with the same id are told apart by their serial number. If they have none of their own, leave each in its socket. A machine does not start with a device that another running machine or container is using. Changing a machine's USB devices needs the permission to pass devices through
* **A whole disk**: on the **Storage & Boot** tab of the editor, as a **Physical disk**. The guest formats it as its own, so anything on it is lost. See [The disk itself](#a-whole-disk-the-disk-itself) below

A device you pass through is taken from Ignis while the machine runs and given back when it stops. Do not pass through the disk controller that holds Ignis's own disks.

**Host devices**, the entry below the machine list on **Virtual Machines**, lists every PCIe and USB device of the host with its **Device group** and its state, and shows which devices can be given to a machine **On its own** and which only together with others (**Moves with others**). **Only those on their own** hides the rest. **Use in VM** and **Return to host** let you test that a device can be taken, without starting a machine. Where the Intel graphics card can split itself (SR-IOV), **Graphics card for several machines** above the list shares it: turn it on, choose the number of parts, restart, and give each machine one part in its settings. It is off by default, and Ignis shows what works less well with it before you turn it on.

<img alt="Host devices on Virtual Machines: the card for sharing an Intel graphics card, switched off, above the PCI devices of the host with their device groups" src="../assets/guide/passthrough.png" width="100%">

### A whole disk: the disk itself

A disk you give a machine whole (**Physical disk** on **Storage & Boot**) is emulated unless you say otherwise: the machine sees a plain virtual disk. Switch on **The disk itself (model, serial, S.M.A.R.T.)** on that disk, and it goes to the machine as itself on a SCSI bus, like a physical RDM on ESXi. The machine then sees the disk's real model, serial number and firmware, and reads its S.M.A.R.T. values and temperature, so a NAS system in the machine (Synology DSM, TrueNAS, Unraid) can watch its own disks.

> [!WARNING]
> With **The disk itself** on, the machine can also update the disk's firmware, lock it with a password or erase it. Only switch it on for a machine you trust with that disk.

An NVMe disk is always emulated. To give an NVMe disk its own identity, pass its controller through as a PCI device instead.

### 3D for Linux machines without passthrough

With the **Media Runtime** app installed (most apps that need graphics bring it), **Display adapter** on the **Display** tab offers **VirtIO GPU (3D)**: a Linux guest then draws its 3D graphics on the host's Intel, AMD or NVIDIA graphics card, and you still see it in the browser. Windows has no driver for it. See [Media Runtime](apps/media-runtime.md).

## Deleting a machine

**Delete** removes the machine. Its disk images stay unless you tick **Also delete its disk images**, and its snapshots stay unless you tick **Also delete its snapshots**. Physical disks and ISOs are never deleted.

## When a machine does not start

* Open the **QEMU log** from the machine's menu. It names what was missing: usually a disk image, a network or a passthrough device the host still holds
* A black screen with a graphics card passed through means the guest draws on the card's own monitor. Set **Display** on the Passthrough tab to keep the browser console as well
* If everything is slow, check on the **Info** page that KVM is available (virtualisation turned on in the BIOS)

More in [Troubleshooting](troubleshooting.md).

---

[Back to the guide](README.md) · Next: [Containers](containers.md)
