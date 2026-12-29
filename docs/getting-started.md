# 🚀 Getting started

From a bare PC to your first sign-in, and a short tour of the interface.

> [!WARNING]
> Installing Ignis **erases every disk you select** for it. Back up anything on those disks first.

## What you need

* An x86-64 PC or server, with virtualisation turned on in the BIOS (Intel VT-x or AMD-V)
* For passthrough of graphics cards and other devices: Intel VT-d or AMD-Vi, also turned on in the BIOS
* A USB stick for the installer
* At least one disk for Ignis. 64 GB or more is a good start, plus room for your machines
* Two or more disks if you want RAID
* A wired network connection

Once Ignis runs, the **Info** page shows what your host supports and what is missing.

## 1. Download Ignis

Get the newest release from the [releases page](https://github.com/AuxXxilium/ignis-hv/releases/latest). It has an image for a USB stick (`.img`) and an ISO (`.iso`).

## 2. Write the USB stick

Write the image to a USB stick with a tool such as [balenaEtcher](https://etcher.balena.io/) or [Rufus](https://rufus.ie/). Everything on the stick is overwritten.

On Linux or macOS you can also use `dd`, for example `dd if=ignis.img of=/dev/sdX bs=4M status=progress conv=fsync` (check twice that `/dev/sdX` is the stick).

## 3. Start the installer

Start the PC from the stick (often with F12, F11 or F8 for the boot menu). The menu offers:

* **Install Ignis HV**: the installer
* **Ignis HV live (no install)**: try Ignis without installing it. The screen shows the address and a password for this session
* **Ignis HV live (safe graphics)**: the same, for screens that stay black
* **Memory test (Memtest86+)**: checks the memory of the PC

Choose **Install Ignis HV**.

## 4. Answer the installer

The installer is a few screens with the keyboard: **Space** ticks or picks, **Tab** moves to the buttons, **Enter** confirms. It asks, in this order:

1. **Target disks**: the disk or disks to install Ignis on. Every disk you tick is erased completely
2. **The RAID level** of the volumes, if you ticked more than one disk:
   * the **system** is always on one disk, or mirrored over all the disks you ticked, so the PC still starts when one of them fails. With several disks this is chosen for you
   * the **data volume** (your machines, images, containers, apps and settings) can be a mirror, RAID 5, RAID 6, RAID 10 or a stripe. Only the levels your number of disks allows are offered, and the safest one is preselected
3. **Root password**: the password for the console, for SSH and for your first sign-in in the browser. It needs at least 8 characters and three of these four: lowercase letters, uppercase letters, digits, symbols. There is no way to recover it, so keep it safe
4. **Host address**: **Obtain automatically (DHCP)**, or **Set a fixed address** with the network card, the address (for example `192.168.1.10/24`), the gateway (your router, for example `192.168.1.1`) and the DNS servers

The last screen shows every answer again and the disks that will be erased. Nothing is written before you confirm it. When it is done, remove the stick and restart.

> [!TIP]
> The installer can also **update** an existing Ignis. If it finds one, it asks first: **Keep machines and settings, replace the system** or **ERASE the disks and start over**. The update keeps your machines, disk images, users and networks. This is also the way back in if you forgot the root password: the update offers to set a new one.

## 5. First boot

After the restart, the screen of the PC shows the address of the web interface, for example:

```
   Web interface:  https://192.168.1.10:8443   (enp3s0)
```

Open that address in a browser on another computer. A new Ignis answers on these ports:

| Port | What it does |
| :-- | :-- |
| **8443** | The web interface, over HTTPS |
| **8080** | Plain HTTP. It only sends your browser on to HTTPS |

You can change both later under **System › Name & access › Web interface ports**.

### The certificate warning

Ignis makes its own certificate on the first start, signed by a small certificate authority of its own. Your browser does not know that authority yet, so it warns you the first time. You can continue past the warning, or install the authority once on each device: download it under **System › Name & access › Certificate**, and the **?** help of that page says how for Windows, macOS, iPhone, Android, Linux and Firefox. Afterwards the browser trusts your Ignis without a warning, also after the certificate is renewed.

## 6. Sign in

<img alt="The sign-in page" src="../assets/guide/sign-in.png" width="420">

Type **root** as the user (the field starts empty; your browser can fill in a saved sign-in) and the password you set in the installer. The language and the light or dark look can be picked right on the sign-in page.

On the first sign-in of an administrator, Ignis takes the time zone of your browser for the box, as long as nobody has chosen one. The bell tells you, and **System › Time** shows where it came from.

`root` is the account of the host itself: the same password works on the console and over SSH. For daily use, make an account of your own on the **Users** page and give it the **Administrator** role (see [Users and sign-in](users.md)). The **Getting started** box on the Overview reminds you of this.

### Getting started

A new Ignis opens on the **Overview** with a **Getting started** box. Each step opens the right page and ticks itself once it is done:

* **Ignis is installed**
* **Create your own admin account**
* **Set up email, so Ignis can reach you**
* **Turn on two-factor sign-in**
* **Add the apps you want**
* **Back up your machines on a schedule**

**Hide** puts the box away until your next sign-in; **Don't show again** puts it away for your account in every browser.

### Set up Ignis

**Set up step by step** in the box (and **Set up Ignis** at the bottom of every page's **?**) opens short wizards that ask in plain words instead of showing settings pages:

* **Apps**: what you want to do with Ignis, and the apps for it
* **Network for machines**: how your machines reach the internet and your home network
* **Router**: Ignis as the router of your home network, from the port to the internet to DNS and the firewall
* **Media folders**: one **Media** share with Music, Movies and Pictures for Drive and the media apps
* **Email**, **Safe sign-in** and **Machine snapshots** every night

Go through them one after another or start just one. Most apps have a wizard of their own too, on the **Extensions** page.

## A tour of the interface

<img alt="The Overview: whether everything runs, a picture of the machine with its parts, how busy it is, the network and the storage" src="../assets/guide/overview.png" width="100%">

The **Overview** is the box at a glance:

* **The sentence at the top** says whether everything runs. If not, it names what is wrong and what that means, with a button to the right page. It knows about your protection too: a firewall or an AdGuard Home that is switched off, paused or not running. **Details**, there when something needs a look, opens the areas of **System Health**
* **This appliance** is a picture of your machine with its processor, memory, graphics card, network cards and drives. You can use a picture of your own. **All details** shows the rest: the Ignis version and whether an update is out, the board, the kernel, how long it has been running and a UPS
* **How busy it is**: the processor, memory, temperature, fans, network and drives, each with the figure of right now and a curve of the last hour
* **Network**: a map from the internet over your router and the ports in use to Ignis, and whether the firewall and AdGuard Home are active
* **Storage**: your volumes with their free space and their drives. A volume with a problem says which drive it is
* **What's running** and your apps

What happened lately is in the **bell** at the top.

### The sidebar

The sidebar on the left has every page, in groups. Each group can be folded away.

| Group | Pages |
| :-- | :-- |
| (top) | **Overview**, **Virtual Machines**, **LXC**, **Containers** (once Docker is installed) |
| Your apps | **Files**, **Media**, **Web & Mail**, **Network**, **Apps**, **Runtimes** and **Misc**: one entry per installed app with a page of its own |
| **Host** | **Monitor**, **Storage**, **Users**, **Network & Firewall**, **System**, **Schedules**, **Extensions**, **Info** |

**Host devices**, the hardware you can pass through to a machine, is a view beside **Machines** on **Virtual Machines**, and the networks of your machines are cards under **Network & Firewall › Networks**.

Which pages you see depends on your permissions: someone who may only use their machines sees only those pages.

The browser's **Back** and **Forward** buttons move between the pages you opened (in the classic layout; the desktop layout leaves them to the browser).

### The page header

Every page starts with a header: its name, a line about what it is for, and its key numbers. Pages with several parts show them in a second column right beside the sidebar (the machines and Host devices, the containers and their tools, the parts of Network & Firewall and of System). Storage, Monitor and Extensions have a bar of tabs above the header instead. On the right are the page's buttons. Two of them are on almost every page:

* **?** opens the help for this page. The explanations live there, so the page itself can show your data
* the **gear** (on pages that have settings) opens the page's settings. It sits right before the **?**

Buttons that are a plain action show only their icon; rest the pointer on one to see its name. Switches take effect at once; other changes wait in a bar at the bottom of the page with **Discard** and **Save**, and a short note confirms what you saved. Leaving a page with unsaved changes asks first.

### The top bar

* **The bell** shows Ignis's messages: an update, a finished backup, a disk that reports errors. Each person sees what their permissions cover. See [System › Notifications and the bell](system.md#notifications-and-the-bell)
* **The layout switch** picks the sidebar with names, the sidebar with icons only, or the **desktop**
* **Your name** opens the account menu

<img alt="The account menu" src="../assets/guide/account-menu.png" width="300">

The account menu has **Appearance**, **Screen lock**, **Language & region**, **App screens**, **My profile**, **Change password**, **Two-factor sign-in**, **Restart this appliance**, **Shut down this appliance** (if your account may) and **Sign out**.

* **Appearance** picks a **Design**: **Ignis Light**, **Ignis Dark** (what a new browser starts with), or a wallpaper that comes with the light or dark look it suits, such as Mist or Dunes (light) and Graphite or Northern lights (dark), or a picture of your own. **Surface** (solid or glass boxes), **Layout** (classic or desktop) and **Color** stay free to choose
* **Language & region** sets the language and the 12- or 24-hour clock. Both start on **Automatic**: the language of the country your device's time zone is in (English where Ignis does not speak it) and the clock as that country writes it. In Germany that means German and 24 hours, even in an English browser. A choice of your own is saved with your account

### The desktop

The desktop layout opens every page in a window of its own, with a taskbar, so you can keep the Monitor next to a machine's settings. Its icons, their names and places, pinned apps and the wallpaper are kept with your account, so every browser shows the same desktop; which windows are open stays with each browser. Drag a window by its title bar, drag an edge to resize it, and let go at a screen edge to snap it. The logo button opens the launcher with every page; type to search. The desktop needs a screen at least 900 pixels wide; on a smaller one the classic layout is used. The **?** of a window is in its title bar.

With a monitor, keyboard and mouse plugged into the box itself, the [Local Desktop](apps/local-desktop.md) app shows this same desktop right there.

## Updating Ignis

Ignis checks for new releases by itself and tells you through the bell. You install them on **System › Update**:

1. **Download and stage** fetches the new version, checks it and unpacks it beside the running system. Your machines keep running
2. **Apply and reboot** restarts Ignis into the new version. The page waits and reloads when Ignis is back

Your settings, passwords and certificates are kept. Machines, disk images, containers, networks, users and app data are never touched by an update. The previous version is kept: **Go back to this version** on the same page, or the boot menu, takes you back to it.

Apps are updated on their own, on the **Extensions** page. Its gear has **Update extensions automatically** (every day) and **Update the extensions after a system update**. See [Apps](apps.md#updates-of-apps).

---

Next: [create your first virtual machine](machines.md) · [Back to the guide](README.md)
