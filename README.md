<div align="center">

<img width="160" alt="Ignis" src="assets/ignis.svg">

### Ignis: the all-in-one hypervisor for your own hardware

Run virtual machines, containers and apps on your own x86-64 PC or server.<br>
Install it once, then manage everything from your browser.

<a href="https://github.com/AuxXxilium/ignis-hv/releases/latest"><img alt="Download" src="https://img.shields.io/badge/download-red?style=for-the-badge&label=latest&color=%23FF0000"></a>
<a href="https://ndesk.xpenology.tech"><img alt="nDesk" src="https://img.shields.io/badge/ndesk-0D9488?style=for-the-badge&label=chat&color=%230D9488"></a>

<br><br>

<img alt="Ignis: the virtual machines as tiles with their screen, load and address" src="assets/screenshots/machines.png" width="100%">

</div>

---

> [!IMPORTANT]
> * Ignis is a **complete system** for the machine it runs on. It is installed to the machine's own disks and does not run alongside another operating system.

> [!WARNING]
> Installing Ignis **erases every disk you select** for it. Back up anything on those disks first. The project is released for educational and learning purposes only, and I'm not liable for damage or loss of any kind.

---

## 🚀 Quick start

1. Write the [latest ISO](https://github.com/AuxXxilium/ignis-hv/releases/latest) to a USB stick
2. Start the machine from it and choose **Install Ignis HV**. It erases the disks you pick
3. Open the address on the screen in your browser and sign in as `root`

Every step in detail: [Installing](#-installing). What the machine needs: [What you need](#-what-you-need).

---

## ✨ What Ignis does

Ignis turns a PC or server into a small, dedicated host for virtual machines, containers and apps. You install it from a USB stick, and from then on you do everything in your browser at `https://<your-ignis-address>`. You don't need a desktop or any other program. **Set up Ignis** walks you through the main parts in plain words: the apps you want, the network for your machines, Ignis as your router, email, safe sign-in and nightly snapshots.

### 🖥️ Virtual machines

* **Windows and Linux**: create, edit, clone and run Windows, Windows Server and Linux machines. Pick the guest system first and the machine is filled in for it. Each machine can have its own TPM 2.0 and Secure Boot with Microsoft's keys, so Windows 11 installs without workarounds
* **Screen in the browser**: open a machine's display in a window of its own, and shut it down, reset it or power it off from there. Change its CD/DVD while it runs, from the machine's menu (**CD/DVD drives**)
* **Snapshots and backups**: save a machine's state and go back to it. Back it up on a timetable, and old snapshots are cleaned up for you
* **Schedules for everything**: plan machine tasks, container updates and the tasks of your apps, such as nightly website and mail backups, in one place. Ignis can also shut down at night and switch itself on again in the morning
* **Import and export**: bring in machines from ESXi, Hyper-V, VirtualBox or an `.ova` file, and export them as `.ova` for other systems
* **Your choice of CPU**: give a machine the host's own processor, or a fixed generation it keeps when you move it to other hardware
* **Passthrough**: give a machine a real graphics card, network card, disk controller, USB device or a whole disk. A whole disk can go to the machine as **the disk itself**, with its real model, serial number and S.M.A.R.T. values, so a NAS system in the machine can watch its own disks
* **Start at boot**: choose which machines start with the host, and in what order

### 📦 Containers

* **Docker in the browser**: create, edit and run containers and compose projects, see their logs and live usage, open a console inside a container, and manage their volumes. **1-Click** sets up popular self-hosted apps such as Jellyfin, Immich and Nextcloud
* **Easy updates**: update by hand or on a timetable. If an update fails, the old version comes back
* **Linux containers (LXC)**: whole Linux systems that start in seconds, on their own page. Pick Debian, Ubuntu, Alpine and many more from a list of ready images, or bring your own. Each one gets a console in the browser, CPU and memory limits, your machines' networks and the shared folders you choose, with snapshots, backups and clones. They are kept apart from the host by default

### 🗄️ Storage and the host

* **Disks your way**: the system on one disk or a mirror, your data on one disk or software RAID. Add more disks later as extra volumes, with ext4, XFS, btrfs or ZFS ([which filesystem does what](docs/storage.md#which-filesystem))
* **Encryption**: encrypt your data and your ext4 or btrfs volumes with one switch, in place and while they stay in use, with a recovery key for emergencies. On a processor with AES-NI it costs little speed ([how much](docs/storage.md#encryption))
* **Storage Health**: see disk errors, run disk tests and check your data for hidden damage once a month. Idle disks can spin down
* **SSD cache**: let an SSD speed up a volume of hard disks, added and removed while the volume stays in use
* **Storage Analyzer**: what uses the space, folder by folder in a map, by kind of file and by age, with the biggest files and folders, duplicates, empty folders, files nobody changed for three years, and how the used space grows. It scans at night, at the lowest priority
* **Monitor and History**: what the host and every machine are doing right now, and over the last hour, day, week or month. Live readings refresh every few seconds, and you can switch that off
* **Several hosts as one**: link your Ignis hosts and run their machines from one interface. A machine can have a standby copy on a second host, ready if the first one fails
* **For your smart home**: a read-only interface for Home Assistant, Prometheus and similar apps
* **Backup & move**: all of Ignis's settings in one file, encrypted with a passphrase if you like, to restore them or to move them to new hardware

### 🌐 Network

* **One card per network**: every network card, WiFi card, network for your machines and Docker network is a card under **Network & Firewall › Networks**, with its address, zone, router role and who is attached. Make private networks (with DHCP for their machines if you like), bridges that put machines straight on your network, or a VLAN from your switch for them. **First steps** asks what your machines should be able to do and sets it up
* **Network & Firewall**: Ignis's own addresses, a firewall in plain words that decides who reaches which service (and through which network card), blocklists, countries and port scans, port forwards, and a **router**: one network card to the internet, the others as local networks. Each local network can reach the internet or stay local only, may or may not reach the other local networks, and gets its own DHCP range if you switch it on. A device list shows who is connected, with names of your own and fixed addresses, wakes computers over the network and opens a device's own web page. Blocked addresses show the country they are registered in, looked up on Ignis itself
* **Network boot**: Ignis can start the computers on your network over the network, BIOS and UEFI alike: Ignis Recovery, ISOs from Storage, or netboot.xyz's menu. One switch turns it on
* **HTTPS**: with your own certificate or a free one from Let's Encrypt

### 🔐 Sign-in and security

* **Users and roles**: administrator, operator and user accounts, each limited to the machines and pages you choose. Every permission says what it allows, and which of your apps it opens
* **Each account its own**: AI chats, photos, recordings, downloads, the Web Browser and the Windows profile in Windows Apps belong to the account that made them. **Share with…** shows a chat, a file or folder, a playlist or a video list to the people you pick
* **Two-factor sign-in**: with an authenticator app, recovery codes for emergencies and codes by email. A browser you trust can skip the code for 30 days
* **Screen lock**: Ignis locks itself after the time you choose, and you unlock it with your password
* **The bell by permission**: each person is told what they may see, disk warnings those who look after storage, updates those who look after the system

### 🧩 Apps

Add apps from the **Extensions** tab. Install only the ones you need; each one is updated on its own, apart from Ignis. In the sidebar your apps sit right under the machines, grouped into **Files**, **Media**, **Web & Mail**, **Network**, **Apps**, **Runtimes** and **Misc**, and each group can be folded away. When an app requires another one, the tab tells you and installs it with a click, and apps you have switched on start by themselves when Ignis starts.

Apps that belong together come as one package: **Web & Mail**, **Drive & Shares**, **Backup & Sync**, and **Docker** with 1-Click. One switch turns the whole package on or off, updates and removes it. If you had one of the parts installed on its own before, it moves into its package with everything it holds.

<sub>Each screenshot shows the app's own page, with sample data. Under each app, **Use it for** names what people typically do with it.</sub>

### 📁 Files

#### 📂 Drive & Shares

One page for your shared folders. In the browser, upload, preview and share files with a link, also with people who have no account. The preview opens Office files, OpenDocument, PDF, e-books, Markdown, code and archives. On the network, the same folders are shared over SMB like a NAS, and over SFTP and FTPS if you want. Each share says who may use it on the network and who in the browser. **Remote servers** opens your own FTP, FTPS and SFTP servers next to the shares.

**Use it for:** a family or office file server for Windows, Macs and Linux; getting at your files from anywhere in the browser; sending a large file to someone with a link that expires; Time Machine backups of your Macs; moving files between your NAS and a web host's FTP server.

<p><img alt="Drive: the Family share with its folders" src="assets/screenshots/apps/drive.png" width="49%"> <img alt="Drive: share links with their limits" src="assets/screenshots/apps/drive-links.png" width="49%"></p>

#### 📝 Office Editor

Edits Word, Excel and PowerPoint files (and OpenDocument) right in Drive's preview, with several people in one document at once. It starts when a document is opened and stops again when nobody edits.

**Use it for:** working on documents and spreadsheets together without Microsoft 365 or Google Docs; a quick change to a file on your NAS from any browser.

<img alt="Office Editor: ready when you open a document" src="assets/screenshots/apps/office.png" width="100%">

#### 🛡️ Antivirus

Scans your shares for viruses with ClamAV: by hand, on a schedule, and new files as they arrive. Infected files go into a quarantine, and the virus definitions update themselves.

**Use it for:** checking what Windows PCs, downloads and guests put on your shares; a scheduled scan of everything at night.

<img alt="Antivirus: a clean last scan, the places to scan and the virus definitions" src="assets/screenshots/apps/antivirus.png" width="100%">

#### 🗂️ Documents

A paperless archive: scans, PDFs and photos of letters become searchable PDFs, filed by correspondent, type and tags. Find any letter again by a word in it.

**Use it for:** going paperless at home or in a small office; finding last year's invoice or a contract by a word in it; a scanner that saves into a share and Documents files it.

<img alt="Documents: filed letters as tiles with their correspondents, types and tags" src="assets/screenshots/apps/documents.png" width="100%">

#### 💾 Backup & Sync

One page for backups and cloud sync. **Backup** makes encrypted, versioned backups of your folders, computers and VMware and Hyper-V machines, to a disk, another Ignis or the cloud. **Ignis Recovery** brings a failed computer back whole. **Cloud Sync** keeps folders in step with Google Drive, OneDrive, Dropbox, S3 and more: its sync tasks sit with the backup tasks, its connections with the destinations.

**Use it for:** the 3-2-1 rule (a USB disk, a second Ignis at a friend's, the cloud); backing up the family's laptops every day; restoring a dead PC's whole disk; keeping a copy of your Google Drive or OneDrive at home; backing up the VMs of an ESXi or Hyper-V host.

<img alt="Backup &amp; Sync: backups with their last run, and the machines below them" src="assets/screenshots/apps/backup.png" width="100%">

#### 🔄 Ignis Sync

Keeps folders the same on your phones and computers, peer to peer and end-to-end encrypted, with the Syncthing apps.

**Use it for:** a folder that is always the same on your laptop, desktop and phone; your phone's photos landing on your NAS by themselves; syncing without any cloud service in between.

<img alt="Ignis Sync: the synced folders and how they reach your devices" src="assets/screenshots/apps/sync.png" width="100%">

#### 🧱 SAN Manager

Offers storage to other computers over iSCSI.

**Use it for:** a disk for a Windows PC or server that behaves like a local one (games, databases, Steam libraries); shared storage for a VMware or Proxmox cluster.

<img alt="SAN Manager: two connected computers, the targets and the LUNs" src="assets/screenshots/apps/san.png" width="100%">

#### ⬇️ Download Station

Downloads links, torrents and magnet links into a folder you choose.

**Use it for:** large downloads that keep running while your PC is off; Linux ISOs and other torrents straight onto your NAS.

<img alt="Download Station: a download queue with progress" src="assets/screenshots/apps/downloads.png" width="100%">

### 🎬 Media

#### 🖼️ Photos

Your photos as a timeline and in albums, sorted by people, places and things. Edit and share them. The Ignis app backs up your phone's camera roll into it.

**Use it for:** a private Google Photos for the family; finding every photo of one person or one trip; sharing an album with a link.

<img alt="Photos: a timeline of pictures grouped by day" src="assets/screenshots/apps/photos.png" width="100%">

#### 🎞️ Video Station

Your movies and TV shows with posters, played in the browser, and on TVs, consoles and Kodi. The Jellyfin apps and Infuse play your library too.

**Use it for:** your own Netflix of the films and series you own; watching on the smart TV over DLNA or in a Jellyfin app; continuing a film on another device where you stopped.

<img alt="Video Station: the movies with their covers and filters" src="assets/screenshots/apps/video.png" width="100%">

#### 🎵 Audio Station

Your music by album, artist, genre and folder, with playlists, lyrics and internet radio. Plays in the browser, in Subsonic apps and on receivers, speakers and TVs.

**Use it for:** your music collection on your phone with a Subsonic app; playing on the AV receiver or a networked speaker; internet radio in the browser.

<img alt="Audio Station: recently added albums and something else to listen to" src="assets/screenshots/apps/audio.png" width="100%">

#### 📺 Live TV

Watch TV in the browser from DVB, HDHomeRun and SAT>IP tuners or IPTV playlists, with a programme guide. Records from the guide or by series rules, and passes the channels on to Plex, Jellyfin, Kodi and TVs.

**Use it for:** one tuner for the whole home; recording a series every week by itself; watching TV on a laptop in any room.

<img alt="Live TV: the programme guide" src="assets/screenshots/apps/tv.png" width="100%">

#### 📹 Surveillance

Records your IP cameras, with a live grid that fits your screen, motion events and playback. Recognises people, vehicles, faces and number plates, and alerts you.

**Use it for:** watching the front door and the yard, live and recorded, without a cloud subscription; an alert when a car or a stranger arrives; finding the moment something happened.

<img alt="Surveillance: four cameras live in a grid" src="assets/screenshots/apps/surveillance.png" width="100%">

#### 👁️ Vision Runtime

The image recognition that Photos and Surveillance use. It has no page of its own.

**Use it for:** you do not add it yourself: Photos and Surveillance bring it for faces, objects and number plates.

### 🌐 Web & Mail

#### ✉️ Web & Mail

**Web Station** hosts your websites and subdomains with PHP, databases, WordPress and phpMyAdmin, each with its own certificate, and a DNS server for your domains. **Mail Server** is email for your own domain with a spam filter, and **Webmail** reads it in the browser.

**Use it for:** a blog or a club's website at home; email addresses for the family or a small business on your own domain; your own DNS for your domains.

<img alt="Web Station: websites with their subdomains, PHP and certificates" src="assets/screenshots/apps/web.png" width="100%">
<p><img alt="Mail Server: today's mail and the mailboxes" src="assets/screenshots/apps/mail.png" width="49%"> <img alt="Web Station's DNS server and zones" src="assets/screenshots/apps/dns.png" width="49%"></p>
<img alt="Webmail: its addresses and the mail servers it reads" src="assets/screenshots/apps/webmail.png" width="100%">

#### 📅 Calendar & Contacts

Your calendars, tasks and contacts for every phone and computer (CalDAV and CardDAV), and in the browser with month, week and list views and an address book. Keeps them in step with a Google account if you want.

**Use it for:** a shared family calendar on everyone's phone; contacts without Google or iCloud; to-do lists that sync to Thunderbird and your phone.

<img alt="Calendar & Contacts: a month of family events and a task list" src="assets/screenshots/apps/calendar.png" width="100%">

### 🔒 Network

#### 🔐 VPN

Reach your home network from anywhere with WireGuard, OpenVPN, IPsec or Tailscale, or send machines and containers through a VPN.

**Use it for:** your NAS, cameras and home devices from your phone on the road; safe surfing on hotel WiFi through your home connection; a VM or container that goes online through a VPN provider.

<img alt="VPN: the devices connected now and the ways in and out" src="assets/screenshots/apps/vpn.png" width="100%">

#### 🚫 AdGuard Home

Blocks ads and trackers for your whole network as its DNS server, on the network cards you choose. Where Ignis is the router, it can answer every DNS lookup itself, also from devices set to another DNS server. It keeps its own program up to date, and goes back to the version before if a new one does not start.

**Use it for:** fewer ads and trackers on every device at home, smart TVs included; keeping children away from adult sites; seeing which device talks to where.

<img alt="AdGuard Home: a day of queries, the most asked and blocked domains and the busiest clients" src="assets/screenshots/apps/adguard.png" width="100%">

#### ⚡ Speedtest

Measures your internet connection with Ookla's servers, by hand or on a schedule, and keeps a history.

**Use it for:** checking that your provider delivers what you pay for; finding when the line gets slow.

<img alt="Speedtest: the latest result and a history of tests" src="assets/screenshots/apps/speedtest.png" width="100%">

#### 📶 WiFi

Turns a WiFi card into an access point, or connects Ignis to a WiFi network. It has no page of its own: you set it up under **Network & Firewall › Networks**, where your WiFi card shows up like any other network card.

**Use it for:** Ignis as your home router with WiFi; a guest network of its own; a box without a network cable.

### 🧩 Apps

#### 💬 Chat & Calls

Messages, pictures and files between the people who have an account on your Ignis, in twos or in groups, and voice and video calls with screen sharing. End-to-end encrypted, with no sign-up and nothing outside your Ignis. In the browser and in the Ignis app.

**Use it for:** a private family chat instead of WhatsApp; video calls with relatives without any outside service; a team chat for a small office.

#### 🐳 Docker

Runs containers on the **Containers** page. Its **1-Click** part sets up self-hosted apps such as Jellyfin, Plex, Immich, Nextcloud and Home Assistant in one click.

**Use it for:** Home Assistant for your smart home; any self-hosted app that comes as a container; compose projects you already have.

<img alt="Containers: the apps with their state, Linux systems and what they use" src="assets/screenshots/containers.png" width="100%">

#### 🎮 Game Servers

Runs servers for Minecraft, Valheim, Factorio and about 145 more games, with a console, mods, backups and timetables. Requires Docker.

**Use it for:** a Minecraft world for your children and their friends; a server for your gaming group that runs when nobody's PC is on.

<p><img alt="Game Servers: five servers with players and usage" src="assets/screenshots/apps/games.png" width="49%"> <img alt="Game Servers: a Minecraft server's add-ons from Modrinth" src="assets/screenshots/apps/games-addons.png" width="49%"></p>

#### 🗃️ Git Server

Your own Git server, with private repositories you clone and push over HTTPS or SSH, a web interface, and repositories brought over from GitHub. For each repository you choose what goes to GitHub: its code, its releases, both or nothing. Backup & Sync backs it up.

**Use it for:** your code and scripts at home instead of only on GitHub; a private copy of the GitHub projects you depend on.

#### 🤖 AI

Runs language models on your own GPU, beside online services such as OpenAI, Anthropic and Gemini, all in one chat.

**Use it for:** asking questions about your own documents without sending them anywhere; trying open models on the GPU you have; one chat for the online services you already pay for.

<img alt="AI: the engine on the GPU, local models and online providers" src="assets/screenshots/apps/ai.png" width="100%">

#### 🌍 Web Browser

A browser on Ignis, inside the page, with tabs. Open your router and other devices at home from anywhere, and save downloads straight to a share. Requires the Display Runtime and the Web Runtime.

**Use it for:** your router's or printer's settings from outside; downloads that go straight onto the NAS.

<img alt="Web Browser: who watches and controls the browser, and its log" src="assets/screenshots/apps/browser.png" width="100%">

#### 🖥️ Remote Desktop

Reach the PCs, servers and machines on your network in the browser over RDP, VNC and SSH, with saved connections and wake-on-LAN. Requires the Display Runtime.

**Use it for:** helping your parents on their PC; your office desktop from a tablet; a server's console without installing anything.

<img alt="Remote Desktop: saved connections in groups, one that does not answer" src="assets/screenshots/apps/remote.png" width="100%">

#### 🪟 Windows Apps

Runs Windows programs in your browser without a Windows licence. Each environment has its own Windows, and sees only the folders and networks you allow. Requires the Display Runtime.

**Use it for:** an old Windows program you still need, from any device; a tool that should only see one folder.

<img alt="Windows Apps: three sets of Windows programs with their icons" src="assets/screenshots/apps/winapps.png" width="100%">

#### 📱 Android Apps

Runs Android apps in your browser, as a whole Android screen or each app in its own window, with Google's apps or without. Requires the Display Runtime.

**Use it for:** the app of a device that has no web page (a heating system, a camera, a robot vacuum); Android apps on a PC.

<img alt="Android Apps: the installed apps" src="assets/screenshots/apps/android.png" width="100%">

#### 🖥️ Local Desktop

The Ignis desktop you know from the browser, on a monitor plugged into the box itself, with a keyboard and mouse there. It starts by itself when a monitor is plugged in, asks you to sign in every time and locks itself after the idle time you set. Requires the Display Runtime and the Web Runtime.

**Use it for:** a box in the living room or the office that you use right where it stands; checking on Ignis without another computer.

<img alt="Local Desktop: the graphics card, resolution and keyboard layout for the monitor at the box" src="assets/screenshots/apps/localdesktop.png" width="100%">

### 🧰 Runtimes

What other apps run on. An app that needs one installs it with itself.

#### 🎛️ Media Runtime

One copy of FFmpeg (Jellyfin's, with Quick Sync, VAAPI and NVENC), the graphics drivers and the media libraries for every app that plays, converts or reads pictures, music and video. It also gives Linux machines 3D graphics on your graphics card (VirtIO GPU), and runs the one DLNA server for Video Station, Audio Station and Photos. Its page shows what each graphics card can do for video.

**Use it for:** you do not add it yourself: Photos, Video Station, Audio Station, Live TV, Surveillance, Documents, Drive, Web & Mail and the Display Runtime bring it.

#### 🎨 Display Runtime

The screen the Web Browser, Windows Apps, Android Apps, Remote Desktop and the Local Desktop run on. It was called the Graphics Runtime before. Installed by itself with the apps that need it.

**Use it for:** you rarely add it yourself; it lets the apps above draw their screens, on your graphics card where there is one.

<p><img alt="Display Runtime: the graphics cards and the running sessions" src="assets/screenshots/apps/display.png" width="49%"> <img alt="Media Runtime: FFmpeg's hardware paths and the graphics cards" src="assets/screenshots/apps/media.png" width="49%"></p>

#### 🌐 Web Runtime

Chromium, shared by the Web Browser and the Local Desktop. It has no page of its own and comes with the apps that need it.

**Use it for:** you do not add it yourself: the Web Browser and the Local Desktop bring it.

#### 🟩 NVIDIA GPU

The NVIDIA driver, so containers, AI, the Display Runtime and 3D in machines can use the card. It has no page of its own.

**Use it for:** Jellyfin or Plex transcoding, AI and other containers on an NVIDIA card.

#### 🟩 NVIDIA GPU Legacy

NVIDIA's driver 580 for older cards the current driver no longer supports: GeForce GTX 750 to GTX 1080 Ti, GT 1030, TITAN X, Xp and V, Quadro M and P. It does everything NVIDIA GPU does; you install one of the two, and **Info › Driver Check** names the right one for your card.

**Use it for:** an older NVIDIA card you already have.

### ⚙️ Misc

#### 🔋 UPS

Watches the UPS your box runs on. When the power fails it shuts down your machines, containers and apps in the order you choose, then Ignis, and starts them again when the power is back.

**Use it for:** no broken disks or VMs after a power cut; other servers on the same UPS told to shut down too.

<img alt="UPS: on mains power, the battery and a day with a short power cut" src="assets/screenshots/apps/ups.png" width="100%">

#### 💡 LED Control

Drives the front panel LEDs of UGREEN NAS boxes from the activity and temperature of your disks.

**Use it for:** a UGREEN NAS whose lights show what its disks do, as they did with UGREEN's own system.

<img alt="LED Control: the front panel and four bays with their disks" src="assets/screenshots/apps/ledcontrol.png" width="100%">

#### 🗄️ Arx DSM

Sets up Synology DSM machines with the Arx loader and keeps the loader up to date, also across a new major version of Arx (**Upgrade loader**).

**Use it for:** Synology's own apps in a virtual machine beside Ignis.

<img alt="Arx DSM: four DSM machines, one with a loader update" src="assets/screenshots/apps/dsm.png" width="100%">

> [!NOTE]
> Some of these apps are brand new. If one is not on the Extensions tab yet, it comes with one of the next releases. **Web & Mail** needs ports 80 and 443 for your websites. A new Ignis has its interface on 8080 and 8443 already; on an older one that still uses 80 and 443, Web & Mail offers to move the interface to 8080 and 8443, and asks you to confirm the move first. Web Station's DNS server and AdGuard Home can run side by side, each on its own network card: for example the DNS server on the card that faces the internet and AdGuard Home on your home network's.

You can also make an app of your own. See [extensions](extensions/README.md).

---

## 🧭 How it works

```
USB stick → Installer → choose disks → Ignis on the machine's own disks
                                          └─ web interface at https://<address>
                                               ├─ virtual machines
                                               ├─ containers
                                               ├─ apps
                                               └─ host: storage, network, users, updates
```

Ignis keeps two things apart: **the system**, which each update replaces as a whole, and **your data**: machines, disk images, containers, apps and settings. Your data lives on a volume of its own, so an update never touches it, and a failed update can be undone.

---

## 🖱️ The web interface

| Page | What you do there |
| :-- | :-- |
| **Overview** | The whole box at a glance: one sentence that says whether everything runs, a picture of your machine with its parts, how busy it is, the network with its protection, the storage, what runs and every app, with Getting started and **Set up Ignis** for a new box |
| **Virtual Machines** | Create, start, stop and edit machines, open their display, take snapshots, clone, import and export. **Host devices**, beside the machines, lists the graphics cards, PCI and USB devices your machines can use |
| **LXC** | Linux containers from ready images: start, stop, console, snapshots, backups and clones |
| **Containers** | Run, edit and update containers and compose projects, see their logs and usage, open a console in a container, clean up, and install apps from **1-Click** |
| **Monitor** | The host right now, its **History** over time, its **Processes**, and a **Benchmark** of the disks, processor and graphics card |
| **Storage** | Disk images, ISOs, uploads and extra volumes, shown like a file manager; **Disks** with the drives in your box, new volumes, SSD cache and spin-down; **Health** and the **Analyzer**: what uses the space. You choose how large an upload may be (4 GB unless you change it) |
| **Users** | Accounts, roles and their permissions, and who sees which machines and pages; a hidden page is locked for that account |
| **Network & Firewall** | **Overview**: a map of your networks with the firewall's switch. **Networks**: a card for every network card, WiFi card, network of your machines and Docker network, each with its address, zone, router and DHCP, members and links. **Router & DHCP**: the internet connection, your local networks, their devices and the routes. **Firewall**: protection and access, outgoing traffic, port forwards and what was blocked. **Sign-in protection** against guessed passwords. **Network boot** |
| **System** | The host's name, web ports, certificate and **shortlinks** (short addresses of your own, such as `https://<ip>:8443/download`, that open a page straight away), time, services, CPU and memory, fans, email, the smart home interface, linked hosts, a backup of the settings, updates and a terminal |
| **Schedules** | Timed start, shutdown, snapshot, backup, container and data check tasks, a power schedule that shuts Ignis down and switches it on again, and the tasks your apps offer: website and mail backups, WordPress updates, downloads only at night, cameras on and off, and more. Every other timer of the box is listed too |
| **Extensions** | Install, update, turn on and off, restart and remove apps, see which apps need each other and what each package includes. The gear switches on the daily automatic update |
| **Info** | What this host supports, and a report to copy into a bug report |

Every page has a **?** button with help for that page, and a page with settings has a gear button right beside it.

Pick the look you like from the account menu: a design (Ignis Light, Ignis Dark, which a new browser starts with, or a wallpaper such as northern lights, mountains, waves or dunes, each with the light or dark look it suits, or a picture of your own), an accent colour, and either the classic layout with a sidebar or a **desktop** where every page opens in a window of its own, with a taskbar. Both layouts share one top bar, and the layout looks the same whether you choose solid or glass boxes. Each group in the sidebar has its own colour, pages show their key numbers at the top, and whatever runs has a coloured edge for its state, with live CPU and memory rings for machines and containers. Language and clock are **Automatic** unless you pick them: the language of the country your time zone is in, and its 12- or 24-hour clock. Your choice and your desktop's icons and wallpaper are saved with your account, so every browser shows the same. The account menu is also where you restart or shut down Ignis, if your account may. Switches take effect at once; other changes wait in a bar at the bottom of the screen with **Discard** and **Save**, and a short note confirms what you saved. The address bar shows just Ignis's address, whatever page you are on, and in the classic layout the browser's Back and Forward buttons move between the pages you opened.

### 📸 A look inside

<table>
  <tr>
    <td width="50%"><img alt="Monitor: live CPU, memory, load and every core" src="assets/screenshots/monitor.png"><br><sub><b>Monitor</b>: the host right now, down to every core</sub></td>
    <td width="50%"><img alt="History: the last day of CPU, memory, temperatures, fans and network" src="assets/screenshots/history.png"><br><sub><b>History</b>: the last hour, day, week or month</sub></td>
  </tr>
  <tr>
    <td width="50%"><img alt="The machine editor on its General tab" src="assets/screenshots/vm-editor.png"><br><sub><b>Machine editor</b>: CPU, memory, firmware and TPM on one tab</sub></td>
    <td width="50%"><img alt="Containers: the apps with their state, Linux systems and what they use" src="assets/screenshots/containers.png"><br><sub><b>Containers</b>: containers with their logs, details and updates, beside the machines</sub></td>
  </tr>
  <tr>
    <td width="50%"><img alt="All apps: the installed apps as icons" src="assets/screenshots/extensions.png"><br><sub><b>Extensions</b>: install the apps you want, each updated on its own</sub></td>
    <td width="50%"><img alt="Network &amp; Firewall on its Networks tab: a card for each network card and each network of the machines" src="assets/screenshots/network-firewall.png"><br><sub><b>Network &amp; Firewall</b>: one card per network, with its address, zone, router and who is on it</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img alt="The desktop layout: Virtual Machines, Monitor and Containers in windows of their own" src="assets/screenshots/desktop.png"><br><sub><b>Desktop</b>: every page in a window of its own, with a taskbar and your wallpaper</sub></td>
  </tr>
</table>

---

## 📖 Guide

New to Ignis? The [guide](docs/README.md) walks you through it, with screenshots:

* [Getting started](docs/getting-started.md): the USB stick, the installer, the first sign-in and a tour of the interface
* [Virtual machines](docs/machines.md), [Containers](docs/containers.md), [Storage](docs/storage.md) and [Network](docs/network.md)
* [Users and sign-in](docs/users.md), [Apps](docs/apps.md) with [a page for every app](docs/apps/README.md), and [System](docs/system.md)
* [Troubleshooting](docs/troubleshooting.md)

---

## 📋 What you need

* An x86-64 PC or server, with virtualisation (Intel VT-x or AMD-V) turned on in the BIOS
* For passthrough: Intel VT-d or AMD-Vi, also turned on in the BIOS
* A USB stick for the installer
* At least one disk for Ignis. 64 GB or more is a good start, plus room for your machines
* Two or more disks if you want RAID
* A wired network

Once Ignis is running, the **Info** page shows what your host supports, and what is missing.

---

## 💿 Installing

1. Download the latest ISO from the [releases](https://github.com/AuxXxilium/ignis-hv/releases/latest) and write it to a USB stick
2. Start the machine from the stick and choose **Install Ignis HV**
3. Pick the disks to install to. **Everything on them is erased**
4. With more than one disk, choose how the disks hold your data (a mirror, RAID 5, RAID 6, RAID 10 or a stripe). Only the levels your disks allow are offered. The system needs no choice: on one disk it is that disk, on several it is mirrored across all of them
5. Set a root password
6. Choose how Ignis gets its address: automatically (DHCP) or a fixed one
7. Remove the stick and restart. The screen shows the address to open in your browser, such as `https://192.168.1.10:8443`. Sign in as `root`

With several disks, every disk can start Ignis, so the machine still boots if one of them fails.

---

## ⬆️ Updates

Ignis checks for new releases by itself and tells you through the bell at the top. You install them under **System › Update**: **Download and stage** fetches the new version and checks it, and your machines keep running meanwhile. **Apply and reboot** asks once more and restarts into the new version; the page waits for Ignis to come back and then reloads by itself.

Apps are updated on their own, on the **Extensions** page. Its gear can update them every day by itself, and right after a system update.

Your settings, passwords and certificates are kept. Machines, disk images, containers, networks, users and app data are never touched by an update.

The previous version is kept. If something is wrong after an update, choose it from the boot menu to go back.

---

## 🔒 Security

* Every action checks who is signed in and what they may do
* Repeated wrong passwords at the login page or over SSH get the address blocked for a while
* Two-factor sign-in and the screen lock protect your account, even on a shared computer
* A machine's display can only be opened through the signed-in web interface
* Apps and containers have a lot of access to the host, so install only what you trust. Only admins can manage them

---

## 📥 Downloads

Besides Ignis itself, on the [tools](tools/README.md) page:

* **The Ignis app** for Windows, macOS and Linux: Drive, your cameras, and backups of your computer (on Windows with the whole-system backup for Ignis Recovery)
* **Ignis Recovery**, to bring a computer back from its backup: a CD image or a USB stick image. Ignis also offers it over the network, and on the Backup & Sync page

These are on a release of their own, so Ignis never takes them for an update.

---

## 🧰 More from the Arc Project

| Project | Description |
| :-- | :-- |
| [Arc Loader](https://github.com/AuxXxilium/arc) | Redpill loader for DSM 7.x |
| [arx](https://github.com/AuxXxilium/arx) | The evolution of Arc: set up entirely from your browser |
| [Arc Control](https://github.com/AuxXxilium/arc-control) | DSM app for loader settings, monitoring and hardware tuning |
| [AuxXxilium](https://github.com/AuxXxilium) | Everything else from the Arc Project |

---

### Developer

- <a href="https://github.com/AuxXxilium">AuxXxilium</a>
- <a href="https://github.com/FulcrumCode">Fulcrum</a>

### License

GPL-3.0. The included third-party drivers keep their own licenses.

<div align="center">

[![Stars](https://img.shields.io/github/stars/AuxXxilium/ignis-hv?style=for-the-badge&logo=github)](https://github.com/AuxXxilium/ignis-hv)
[![nDesk](https://img.shields.io/badge/help_%26_community-nDesk-0D9488?style=for-the-badge)](https://ndesk.xpenology.tech)

</div>
