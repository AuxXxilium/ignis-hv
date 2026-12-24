# 🛟 Troubleshooting

What to do when something does not work, and where to find out why.

## I cannot sign in

**Forgot the password of your own account?** Ask another administrator to set a new one: **Users**, **Edit** on your row, **Password**.

**Forgot the root password, and there is no other administrator?** Start the PC from the Ignis installation USB stick and choose **Install Ignis HV**. The installer finds your installation and offers **Keep machines and settings, replace the system**. Choose it; it then asks whether to set a new root password. Your machines, disk images, users and networks stay as they are.

**Lost your phone with the authenticator app?** Sign in with one of your recovery codes instead of the code. Without them, an administrator presses **Turn off two-factor sign-in** on your row of the **Users** page; you then sign in with your password alone and set it up again.

**The page says your address is blocked?** Too many wrong passwords block an address for a while. Wait for the ban to end, or sign in from another address (your phone on mobile data) and lift it on **Network & Firewall › Sign-in protection** with **Unban**.

**The firewall shut you out?** On the console of the box (a screen and keyboard on the PC) or over SSH, sign in as root and run `ignis-firewall disable`. It removes every firewall rule; switch the firewall on again once you have fixed the rule.

**The browser warns about the certificate?** That is normal until you install Ignis's certificate authority on your device. See [Getting started](getting-started.md#the-certificate-warning).

**Ignis speaks another language than your browser?** Language and clock are **Automatic**: they follow the country of your device's time zone, so a browser in Germany gets German even when it is set to English. Pick yours with the language button on the sign-in page, or after signing in under your name › **Language & region**.

**Cannot find the address?** The screen of the PC shows it after every start (`Web interface: https://…:8443`). A new Ignis answers on port 8443 (HTTPS) and 8080 (which sends you on to HTTPS).

## A machine does not start, or stops

* Open the **QEMU log** from the machine's menu (**…** on its card). It names what was missing: usually a disk image that moved, a network that no longer exists, or a passthrough device the host still holds
* **It asks you to lower its memory**: the machine was given more memory than this host can give (for example after an import from a bigger host). A machine gets at most the host's memory less 2 GB. Lower **Memory (MB)** in the editor
* **The machine stops by itself under load**: the host ran out of memory. Give the machines less memory together, leave **Compressed swap in memory** on (**System › Kernel & memory**), and consider **Return freed memory** for Linux machines. The **Monitor** shows how much memory is in use
* **Windows installer finds no disk**: it needs the virtio drivers. See [Windows and the virtio drivers](machines.md#windows-and-the-virtio-drivers)
* **Windows crashes with the stop code 0x3D** on a new processor: switch on **Ignore unknown MSRs** under **System › Kernel & memory**, or give the machine an older named **CPU** model
* **Black screen with a graphics card passed through**: the guest draws on the card's own monitor. Set **Display** on the Passthrough tab to keep the browser console as well
* **A machine with a passed-through device does not start**: another running machine holds a device from the same group. Only one machine can have a group at a time
* **Everything is very slow**: check on the **Info** page that KVM is available. Without virtualisation turned on in the BIOS, machines run many times slower

## An app does not run

* On the **Extensions** page, the app's card says **running** or **not running**. **Log** shows what it wrote, which usually says why
* An app that requires another one stays off while that one is missing or off. Its card says what to enable first
* Right after a system update, the apps wait for their own updates and start by themselves once they are done. With **Update the extensions after a system update** off (in the gear of the Extensions page), check the **Updates** tab
* An app that requires a runtime (the [Display Runtime](apps/display-runtime.md), the [Media Runtime](apps/media-runtime.md) or the [Web Runtime](apps/web-runtime.md)) installs it with itself. If one was removed by hand, install it again from **Available**
* An older NVIDIA card (GTX 750 to GTX 1080 Ti, Quadro M and P) needs [NVIDIA GPU Legacy](apps/nvidia.md#nvidia-gpu-legacy) instead of NVIDIA GPU. **Info › Driver Check** names the right one for your card
* An app's own page has its own help behind its **?**

## Where to look

| What | Where |
| :-- | :-- |
| What the host did since its start | **Info › System log** (with search) |
| How the host started | **Info › System log › Boot** |
| Why a machine did not start | The machine's menu: **QEMU log** or **Serial console** |
| What an app did | **Extensions**, **Log** on its card |
| What a service did | **System › Services**, **Log** |
| Disk and RAID errors | **Storage › Health** |
| Devices without a driver | **Info › Driver Check** |
| Messages from Ignis | The bell |

Ignis keeps its logs in memory, so they begin at the last start.

## After an update

If something is wrong after a system update, go back: **Go back to this version** on **System › Update**, or choose the previous version in the boot menu. Your machines and data are not touched either way.

If Ignis does not start at all, start the PC from a new installation USB stick and choose to keep your machines and settings: the system and its boot loader are written new.

## Getting help

1. Look at the **?** help of the page
2. On **Info**, press **Copy report**, and for hardware problems **Download logs** (look through the zip before posting it in public)
3. Ask on [nDesk](https://ndesk.xpenology.tech), with the report

---

[Back to the guide](README.md)
