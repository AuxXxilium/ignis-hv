# ⚙️ Settings and monitoring

The settings of Ignis itself, and the pages that show what the host is doing: **Settings**, **Monitor**, **Schedules** and the bell.

## The Settings page

**Settings** (in the **This device** group) lists its parts in a second column beside the sidebar: **General**, **Time**, **Notifications**, **Updates**, **Performance** and **About**, and under **Advanced** **Services**, **Logs**, **Drivers**, **Host check**, **Kernel & memory**, **Single sign-on**, **API**, **Link** and **Terminal**. Which of them an account sees follows its permissions. Networks, remote access and **Sign-in protection** are on the **Network** page (see [Network](network.md)), and the settings backup is on the **Backup** page.

### General

<img alt="Settings › General: the hostname, uploads and shortlinks" src="../assets/guide/system-host.png" width="100%">

* **Hostname**: the name Ignis answers to on your network. **Change the hostname** applies it at once
* **Uploads**: **Largest upload**, the biggest single file the interface takes (an ISO, a system update, an app package). 4 GB unless you choose otherwise
* **Shortlinks**: short addresses of your own that open a page straight away: a name such as `photos` after your Ignis address (`https://192.168.1.10:8443/photos`) opens Photos. **+** adds one

The web interface's ports, the certificate and Dynamic DNS are under **Network › Remote access**:

* **Web interface ports**: **HTTP port** (8080 on a new install; it only sends the browser on to HTTPS) and **HTTPS port** (8443)
* **Dynamic DNS**: a host name that always points at your public internet address, even when your provider changes it. Pick the provider (ArcDNS.tech is free for Ignis, and many others are ready to pick), enter the name and its password or token. Your router still has to forward the ports
* **Certificate**: made by Ignis's own certificate authority. Download the authority and install it once on each device, and the browser trusts Ignis without a warning. The **?** says how for each system. This authority can only vouch for private addresses and local names, never for a website on the internet. A certificate from Let's Encrypt renews itself; when a renewal fails, the bell says so and it is tried again

### Time

The clock matters more than it looks: certificates, logs and scheduled tasks depend on it. **Automatically, from time servers** keeps it right; **Sync now** asks the servers at once. The **Timezone** only changes how the time is shown.

As long as nobody has chosen a time zone, the first sign-in of an administrator sets the box to the time zone of their browser, and the page says it was taken from there. Choosing one here keeps yours.

### Services

The services Ignis runs, each with **Log**, **Restart**, **Stop** or **Start**, so you can restart one without a console. The web server itself is not listed.

* **SSH** is a switch: **Switch on** starts it now and at every start and opens port 22; **Switch off** stops it and closes the port. A new install has it **off**. Signing in over SSH does not ask for the second factor, so switch it on only while you need it

### Kernel & memory

Settings of the kernel and how the host uses its memory, for the whole host.

* **Virtualisation**: **Ignore unknown MSRs**. A guest on a processor newer than the host's kernel knows can crash (Windows with the stop code 0x3D); with this on, it does not. It holds for every machine
* **CPU vulnerability mitigations** (on unless you turn it off): the kernel's defences against attacks such as Spectre and Meltdown. Off gives some speed, from the next restart; keep it on when machines or containers run software you do not trust
* **Memory**: how the host makes its memory go further, for every machine at once:
  * **Compressed swap in memory** (on unless you turn it off): when memory runs short, the pages used least are compressed, typically to a third, instead of the host ending a machine to free memory. It takes nothing until it is needed, and up to a quarter of the memory (at most 16 GB) can be swapped into it. The line under it says what it holds now, for example *1.2 GB swapped, held in 410 MB (12 GB at most)*
  * **Merge identical memory of the machines** (off unless you turn it on): pages that are the same in several machines, such as two Windows or two DSM machines, are kept only once. The line under it says how much that saves, for example *Saves 2.4 GB*. It is off by default because the search costs some processor time all the time (at most a quarter of one core), and because a machine can learn a little about another machine's memory this way

How much memory a single machine gets, and whether it gives freed memory back, is set in the machine editor; see [Machines › Memory](machines.md#memory).

### Performance

The processor and the fans, as two views.

**CPU**: how the processor chooses its clock speed.

* **Governor**: the rule for the clock. `schedutil` is what Ignis asks for and suits a hypervisor; `performance` always runs at the highest clock; `powersave` at the lowest (except on Intel's own driver, where it is a sensible full-range choice)
* **Update interval**: how often `schedutil` may change the clock. It stands beside the governor while `schedutil` is chosen
* **Scaling driver**: the processor's own driver (the default) or the generic one, from the next restart
* **Energy performance preference**, **Turbo** and **Frequency limits** (in GHz)
* **Threads** and **Order**: how many processor threads run, and which ones come on first
* **Cores**: a tile per processor thread, marked **P** or **E** on processors with performance and efficiency cores. **Park** takes one out of use
* **Reset to default** puts everything back as after installing

The clock speeds as they are now, and how long the cores ran at each, are on the **Monitor**.

**Fans**: for the fans the mainboard lets Ignis drive: **Automatic** leaves them to the board, **Fixed speed** runs a fan at one speed, and **Temperature curve** follows the hottest sensor or one you pick. **Measure** finds where a fan stalls. **Hand back to the board**, there while Ignis drives the fans, returns to **Automatic**. Ignis never stops a fan, and gives every fan back to the board when the temperature passes its limit or a sensor stops reporting.

### Notifications

* **Mail server**: the server Ignis sends email through (sign-in codes, alerts). Pick your provider (Gmail, Outlook, iCloud, GMX, web.de, Yahoo) and the server settings fill in; add your address and an app password. With the Mail Server of Web & Mail installed, **This appliance's Mail Server** sets it up in one step. **Send a test email** checks it
* **Send notifications by email**: to one address
* **Send notifications to a webhook**: plain JSON for your own service, or the format of Discord, Slack (also Mattermost and Rocket.Chat), ntfy, Gotify or Telegram
* **What goes where**: for each kind of message, whether it shows under the bell, goes by email and goes to the webhook. **Lowest level for email and webhook** leaves out what is only information
* **Hardware alerts**: once a minute Ignis looks at its own hardware and tells you when something starts and when it is over: disk counters that rise (bad sectors, cable errors), file system and RAID errors, a fan that stopped, and CPU and disk temperatures over the limit you set. No sleeping disk is woken for this

Notifications work with no browser open, so a failed backup or a full disk reaches you at night too.

### API

Readings for Home Assistant, ioBroker, Prometheus and other programs: the host's CPU, memory, fans, disks, network and storage, and every machine. The API **only reads**; nothing can be changed through it.

1. Switch it on (it is off until you do)
2. Copy the **token**. Programs send it as an `Authorization: Bearer` or `X-Api-Key` header; a token in the address is refused
3. **Connect an app** builds the configuration to paste into Home Assistant and the others; **Test** calls the API the way an app does

**New token** makes a new one and stops the old one at once. JSON by default, or `?format=prometheus` for Prometheus.

### Single sign-on

Sign in to your own apps with your Ignis account: Ignis becomes the sign-in of apps that speak OpenID Connect, two-factor included. Switch on **Let apps sign in with Ignis**, then **Add app** with the redirect address the app names. The app gets the **Discovery** address, its client ID and, for a server-side app, a client secret. For each app you choose who may sign in.

### Link

Linked Ignis hosts can be looked after from one of them. To link two:

1. On the host to be added, open **Settings › Link** and press **Show link code**. The code works once and for ten minutes
2. On the other host, press **Link a host** and enter the first host's address and the code

The clocks of the hosts must agree within five minutes (keep **Time** on automatic). The page has three views:

* **Hosts**: every linked host with its version, updates, machines, storage and health. Pick one, or press **Manage**, to update or restart it, look after its apps, machines, containers and services, and read its alerts and log. **Open** opens its interface. You need an account of the same name there, with the rights for what you do
* **Replication**: copies shares and machines to a linked host on a timetable. It also shows what other hosts copy here
* **High availability**: gives a machine a standby copy on a second host. If its host stops answering for the time you set, the standby starts the last copy. **Move** shuts a machine down, makes a last copy and starts it on the standby. It needs SSH switched on on every host, and three votes: a third linked host, or a **witness** address every host can always reach (your router by default). A machine with a passed-through device or a whole disk cannot be protected. Whatever a machine wrote after its last copy is lost when the standby takes over

### Settings backup

**Backup › Move** keeps everything that makes this appliance what it is, its settings, in one file:

* **Back up the settings** downloads the file. Give it a passphrase and it is encrypted with it (AES-256; without the passphrase it cannot be restored); without one, anyone with the file can read the password hashes and keys in it. **Keep a copy here** keeps one on the appliance too. The last five copies are kept, and one is made before every restore
* **Restore or move here** takes a backup file. **Restore** puts everything back as it was, for this appliance or one rebuilt on the same hardware; machines, networks and tasks made since are kept. **Move to this machine** is for new hardware: the network, storage volumes, CPU policy, link and licence of the new machine stay as they are. Either one is applied at the next restart
* **Move machines** sends machines over the network to a host linked under **Settings › Link**

### Updates

<img alt="Settings › Updates: everything is up to date" src="../assets/guide/system-update.png" width="100%">

* The top of the page says whether everything is up to date. **Look for updates** asks now
* **Download** fetches a new Ignis, checks it and unpacks it beside the running system. Your machines keep running, and you can still **Discard** it
* **Restart now** restarts Ignis into the new version. If it does not come all the way up, the next restart brings back the old one
* **Update all apps** updates your apps (see [Apps](apps.md#updates-of-apps))
* The **gear** sets what happens by itself, such as looking for new releases. Ignis itself is never installed without you
* **Go back to this version** restarts into the previous system, which is kept for one update. Once you are happy with an update you can remove it to free the space
* An update file from your computer or from an address can be installed too

Your settings, passwords, SSH keys and the host name are carried over. Machines, disk images, networks, users and app data are never touched by an update. An update needs about 900 MB free on the system volume.

### Terminal

**Open a shell** gives a root shell on Ignis inside the page, for accounts allowed a root shell. It works with SSH switched off and ends when you close it or leave the page. Close it when you are done.

## Monitor

<img alt="Monitor: whether all readings are normal, every processor thread, memory, the graphics cards and the network" src="../assets/guide/monitor.png" width="100%">

**Monitor** (in the **This device** group) shows what the host is doing right now, read every five seconds while the page is on screen. Everyone signed in can open it.

* **CPU**: every processor thread with its load and clock. One busy machine shows as one full bar, where an average would hide it
* **Memory**: in use, cache and free. Swap that keeps moving means the machines were given more memory than the host has
* **Storage**: each volume, array and pool with the disks under it, their activity and temperature
* **Network**: each network card with its current rates
* **GPU**: each graphics card with load, memory and temperature, as far as its driver tells. A card passed through to a machine is marked as belonging to it
* **Temperatures** and fans, where the mainboard reports them

The gear on a card leads to the page where what it shows is set.

**Auto-refresh** in the header switches the live readings off and on. The Monitor page has three more tabs:

* **History**: what Monitor showed, kept: the host and every machine over the last hour, day, week or month. Every sample is kept for two days, and a 15-minute average for 31 days. **Export CSV** saves what is on screen. Accounts with the System permission can switch the recording off, change how often a sample is taken, or **Clear history**
* **Processes**: every process on the host with what it uses, to sort and search. **End process** asks one to end, **Force end** ends it at once. Ignis refuses to end what it needs itself; machines and containers are stopped on their own pages
* **Benchmark**: measures how fast the storage, the processor and the graphics card are, the same way as the Arc benchmark, so you can compare with Arc systems. A run takes several minutes and slows the machines meanwhile. Nothing is sent unless you tick **Submit the results to the Arc score database**

## Schedules

<img alt="Schedules: a nightly backup, a weekly snapshot, a disabled shutdown, the monthly data check and a compose update" src="../assets/guide/schedules.png" width="100%">

**Schedules** (in the **This device** group) runs tasks at set times. **+** adds a task; **Templates** in the header has ready ones (**Snapshot each night**, **Back up each week**, **Check the data each month**). A task can:

* **Start** a machine, **shut it down**, **take a snapshot** or **back it up as an OVA** into a folder you pick
* start, shut down, snapshot or back up an **LXC container**
* **Check all data on the volumes** (see [Storage Health](storage.md#storage-health)) or **deduplicate a volume**
* **update a compose project** or **a container**, bring a project **up** or **down**, start or stop a container
* run your apps' own tasks, each app in its own group: website and database backups, WordPress updates, mailbox backups, download speed limits, cameras on and off, library rescans, game server restarts and backups, and more

Each task card shows when it runs, what it does and its last run. **Run now** runs it at once without changing its timetable; **Disable** pauses it.

* A snapshot or backup of a running machine shuts it down first and starts it again afterwards. A guest that has not shut down after three minutes is left running and nothing is made
* **Weeks** narrows a task to one week of the month: Sunday in the first week is the first Sunday of each month
* Snapshot and backup tasks keep the newest few and delete older ones: by count (**Keep**), by age (**Keep for** days) and, for backups, by size (**At most … GB**). The newest backup always stays
* A task whose machine was deleted is kept, so you can point it at another machine

The page also lists every other timer of the box, read-only, so everything that runs on a clock is in one place: the Storage Analyzer's nightly scan, TRIM of each volume, the WiFi timers, the tasks of Backup & Sync, Web Station's website tasks and the game servers' own schedules. **Open** goes to where each is changed.

## Notifications and the bell

The bell in the top bar collects Ignis's messages: an update that is out, a machine that started by itself, a finished upload or backup, a disk with errors, an address that was blocked. A number on the bell says how many are new. **Dismiss** removes one, **Clear all notifications** every one.

Each account is told what its permissions cover: disk and storage warnings go to accounts with the storage permission, the firewall's self-check to network, scheduled tasks to schedules, extensions to extensions, updates, certificates and the rest of the hardware to system, and what an app reports to those who can open that app. Where messages also go by email or to a webhook is set on **Settings › Notifications** (above).

## About, Host check, Drivers and Logs

These parts of **Settings** show what this Ignis can do on this host:

* **About**: this install and the versions of the software Ignis ships
* **Host check**: whether virtualisation, passthrough and the other features are available. A missing host feature is usually a BIOS setting
* **Drivers**: every storage, network, WiFi, display and USB device with its driver, and for a device without one, why (and which app carries its driver, such as WiFi, Live TV or NVIDIA GPU)
* **Logs**: the log of this start, with search, and how the machine started. **Download logs** makes one zip for a bug report, with passwords, keys, tokens, email addresses and serial numbers replaced. Look through it before you post it in public

**Copy report**, on **About** and **Host check**, copies the versions and capabilities for any bug report.

---

[Back to the guide](README.md) · Next: [Troubleshooting](troubleshooting.md)
