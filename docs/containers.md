# 📦 Containers

Ignis runs two kinds of containers, both on the **Containers** page:

* **Docker containers**: one service each (a media server, a database, a web app), usually from a ready image. This is what most self-hosted apps ship as
* **LXC containers**, also on the **Containers** page (**LXC** in its second column): whole Linux systems with their own services and users, that start in a second

Both share the host's kernel instead of emulating a computer, so they are much lighter than a virtual machine. They are also less isolated: a container is a process on Ignis with a restricted view. Use a [virtual machine](machines.md) when you need Windows, another kernel or real isolation.

## Docker containers

### Installing Docker

Docker is an app. Install **Docker** from **All apps**. It starts by itself, and its parts appear on the **Containers** page. It comes with **1-Click**, a list of popular self-hosted apps (Jellyfin, Plex, Immich, Nextcloud, Home Assistant and many more) that sets one up in one click. See [Docker](apps/docker.md).

Disabling Docker stops it and leaves everything in place: images, containers, volumes and compose projects are all back when you enable it again.

<img alt="The Containers page: the list of containers beside the page, the apps with their state, Linux systems and what they use" src="../assets/guide/containers.png" width="100%">

The list beside the page (its second column) has these entries:

| Entry | What is there |
| :-- | :-- |
| **LXC** | Your [LXC containers](#lxc-containers) |
| **Docker containers** | Every container with its state, image, ports and buttons: **Logs**, start or stop, and a menu with **Details**, **Edit** (the New container form filled in with its settings), **Update**, **Console** (a shell inside a running container, for administrators), **Run a command…**, **Serve under a path…** and removing it. The containers of a compose project are grouped under it, with **Up**, **Down** and **Logs** for the whole project |
| **Compose** | Compose projects: **Up**, **Down**, **Update**, **Pull only**, **Logs**, and the compose file to edit |
| **1-Click** | Popular self-hosted apps to install in one click (see below) |
| **Images** | The images on Ignis, and **Pull** for new ones, with a search on Docker Hub and the list of a repository's versions |
| **Volumes** | Docker's named volumes and which containers use them; **Measure sizes** finds out what each holds |
| **Disk** | What images, containers, volumes and the build cache take, and **Prune** to remove what nothing uses |

Docker's own networks between containers are with every other network under **Network › Networks**, where **New network** also makes a Docker network.

The **gear** holds the **Image store** (where Docker keeps its images, which you can move to another storage volume) and the **Registry mirrors**. Each running container shows its CPU and memory use on its row.

### A single container

**+** (**New container**) on the Containers card makes one container without a compose file: an image, a name, its ports, folders and volumes, its environment, and under **Advanced** its network, limits, command, devices and permissions. **Fill in from a docker run command or a compose file** reads the command an app's instructions give you into the form, and lists anything it could not carry over.

An image that is not on Ignis yet is pulled when you press **Create**, and the container is made once it is there. **Pull** beside the image fetches it (or a newer one under the same tag) without creating anything. A folder you give a container has to be inside a storage volume, at least one level down.

### Compose projects

A compose project is a folder with a compose file: an app and its database, for example, brought up and down together. Most published examples are written this way.

* **New project** makes one, and **Up** brings it up the first time
* Editing the compose file does not restart anything: press **Up** afterwards. A file that does not parse is not saved, so a typo cannot take a running service down
* **Down** removes the project's containers (its data in volumes stays); **Up** makes them again

### 1-Click apps

<img alt="Containers › 1-Click: popular self-hosted apps to install, grouped by what they are for" src="../assets/guide/containers-1click.png" width="100%">

**1-Click** (it was the App Station page before) lists popular self-hosted apps such as Jellyfin, Plex, Immich, Nextcloud, Paperless and Home Assistant. **Apps to install** shows the catalog, with a search and groups such as Media, Photos and Home; **Install** sets one up, and **Options**, where an app has them, chooses its ports and folders first. **Your apps** lists the apps you have, with **Open**, **Start**, **Stop** and **Remove**. What an app installs shows up as containers and compose projects on the other tabs, like anything else. Old links and bookmarks to App Station open this tab.

### Updating

* **Update** on a project pulls newer images and recreates only the containers whose image changed
* **Update** on a single container does the same for it. If the new one does not start, the old one is put back
* **Pull only** downloads new images without changing anything that runs

To update on a timetable, add a task on the **Schedules** page with **Update a compose project** or **Update a container**. Nothing updates itself unless a task says so.

### Removing, with or without the data

Removing a container or deleting a project leaves its volumes and folders where they are, unless you tick **Also delete its data**. The dialog lists what would go, and what is always kept and why. What is deleted cannot be recovered.

**Prune** on the **Disk** tab removes what nothing uses. Read its warning before pruning volumes: a stopped app's database is exactly such a volume.

### Good to know

* Only accounts with the permission for extensions and containers may start, stop or change containers; others see what runs
* Environment variables that look like secrets (passwords, tokens, keys) are hidden in **Details**
* **Serve under a path…** makes a container reachable under your Ignis address, such as `https://192.168.1.10:8443/app/`. An app that does not know about its path is better reached on its own port. With [Web & Mail](apps/web-mail.md) installed, **Web Station** lists these paths beside your websites, and can also give a container a website of its own
* After a restart of Ignis, containers set to restart come back by themselves; one you stopped yourself stays stopped
* The firewall treats Docker's ports like any other service; see [Network](network.md)

## LXC containers

<img alt="The LXC page: three containers, two of them running" src="../assets/guide/lxc.png" width="100%">

An LXC container is a whole Linux system (its own init, services, users and network) on the host's kernel. It starts in a second and uses about as much memory as the programs in it. It cannot run Windows.

### Making one

1. **Images** in the page header lists what the official LXC image server offers: Debian, Ubuntu, Alpine, Fedora, Arch and many more, in a **default** and a **cloud** variant (cloud has cloud-init). **Download** fetches one, and it is checked before it is kept. **Own image** uploads a root filesystem archive of your own
2. **+** (**New container**) makes a container from a downloaded image: its name, the image, the volume for its files, its resources, networks and shares

Each container is a card like a machine's: its state, what it has, and its buttons.

### Unprivileged or privileged

A new container is **unprivileged**: its root user is nobody on the host, so something that breaks out of it can do no harm. A **privileged** container's root is the host's root; use one only for software you trust that cannot run otherwise. The choice is fixed once the container exists. **Nesting** lets Docker or LXC run inside the container.

### Resources, networks and shares

* **CPU limit** (in cores, such as 1.5), **CPU pinning**, **Memory** and **Swap** are limits, not reservations. All four can be changed while it runs: **Limits** on its card
* Containers join the same networks as the virtual machines, each adapter with DHCP or a fixed address
* **Shares** puts shared folders into the container. Only shares you may use are offered, and a share you may only read goes in read-only
* **Devices** gives the container a serial stick, such as one for Zigbee, Z-Wave or a smart meter, by its fixed name, with the path the program looks for. Without the stick the container starts all the same, but not while another running machine or container is using it. Any other device needs the permission to pass devices through. Docker containers have the same choice under **Advanced**

### Running it

* **Shut down** asks the container to stop (and stops it after a minute); **Stop now** does not ask; **Pause** freezes it
* **Console** opens a terminal in the page: **Shell** is a root shell inside, **Login** is the container's own login prompt
* Containers start with Ignis in the same order list as the machines, and shut down cleanly with them
* Each running container shows what it uses on its row, live

### Snapshots, backups and clones

* **Snapshots** keep the container's files as they are, while it is stopped. On a btrfs volume a snapshot costs nothing until the container changes
* **Back up** writes the container to a file in a folder you pick, stopping a running container for it and starting it again. **Restore** in the page header makes a container from such a file
* The **Schedules** page can start and stop containers, take snapshots and make backups at set times

---

[Back to the guide](README.md) · Next: [Storage](storage.md)
