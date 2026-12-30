# 🌐 Network

Everything about networks is on one page: **Network**, in the **This device** group of the sidebar. Its parts are listed in a second column beside the sidebar:

| Part | What it is for |
| :-- | :-- |
| **Overview** | A map of the internet, Ignis and your networks with their devices, and the firewall's switch |
| **Networks** | A card for every network card, WiFi card and network of your machines, each with all its settings |
| **Remote access** | Reach Ignis and your home network from outside: certificate, Dynamic DNS, web interface ports, port forwards and VPN |
| **Router & DHCP** | Ignis as the router: the internet connection, your local networks, the addresses handed out on them and every device |
| **Protection**, **Outgoing**, **Blocked** (under **Firewall**) | Who may reach Ignis, what it turns away, and what may go out |
| **Sign-in protection** (under **Firewall**) | Addresses that fail to sign in too often are blocked for a while |
| **Bandwidth & priority** (under **More**) | Which traffic goes first when the line is full |
| **Network boot** (under **More**) | Computers on your network can start from Ignis |

The router and the firewall have help of their own, behind the **?** of their tabs.

## Overview

<img alt="Network › Overview: the internet, Ignis and the local networks with their devices on a map" src="../assets/guide/network-overview.png" width="100%">

The **Overview** draws your network: the internet, Ignis with its firewall, and every network as a card with its address range, DHCP and the devices on it. **List** shows the same as a list. A click on a network that hands out addresses opens its devices under **Router & DHCP**, the list filtered to that network; a network without DHCP opens its settings under **Networks**. A right-click (or **⋯**) opens a quick menu, for example to give a device a name or always the same address. Under a network with many devices, **+ 22 more** (or however many there are) shows all of them, the online ones first. While [AdGuard Home](apps/adguard.md) runs, its card sits beside the firewall's, with its share of blocked lookups and **Open AdGuard Home**.

The browser's **Back** and **Forward** buttons move between the parts of Network, as they do between the pages of Ignis.

**Firewall on**, at the top of the Overview, switches the firewall on or off.

## Networks: one card per network

<img alt="Networks: a card for each port with the bridged network of the machines inside it, the virtual networks and Docker's networks" src="../assets/guide/network-networks.png" width="100%">

**Networks** has one card for every port and every network: where it leads, its speed, its address and what uses it, such as virtual machines, LXC containers and Docker networks. The ports of a bond stand inside the bond's card, and a network for your machines that is bridged to a network card, or a VLAN on it, inside that card; a click on it opens it. Ports without a cable are short lines below, your machines' own networks and Docker's networks follow.

**Edit**, or a click on a card, opens its settings in one place, in sections shown only where they apply:

| Section | What you set there |
| :-- | :-- |
| **Address** | DHCP, a fixed address or IPv4 off, IPv6 (while it is on) and the default route |
| **Zone** | **Home** or **Internet**, while the firewall is on |
| **Router & DHCP** | Ignis as the router: the connection to the internet, or a local network with its DHCP range and its devices |
| **Members** | The machines and containers on it. A machine or container joins a network in its own settings |
| **Links** | Filtered traffic between this network card and another one, while the firewall is on |
| **WiFi** | For a WiFi card, with the [WiFi](apps/wifi.md) app: the WiFis it serves, or the one it joins |

The **gear** on Networks holds what belongs to no single network: the DNS servers, IPv6 and the WiFi country.

### Networks for your machines

**+** (**New network**) makes every kind of network. First you say what it is for, then you answer one or two questions; what an expert would choose is filled in already:

| What for | What you get |
| :-- | :-- |
| **Join my home network** (Bridge) | The machines sit right on your home network, like any other PC, with addresses from your router |
| **Internet, but private** (NAT) | A private network behind Ignis: machines on it use the internet, but nobody at home reaches them |
| **Only between my machines** (Isolated) | No internet and no home network, for example for tests |
| **For Docker containers** | A network between containers, or one where each container has an address of its own at home |
| **Part of a divided network** (VLAN) | One tagged VLAN from your switch, for your machines and containers or for Ignis itself |
| **Several ports as one** (Bond) | Two or more ports joined, so the network carries on when one cable fails |

**Remove** in a network's settings deletes it once no running machine is attached.

* **Without any network**: a machine's adapter left on **NAT** needs no network at all. The machine reaches out to the internet; nothing reaches in. This is the simplest choice for a test machine
* **Bridging the card Ignis itself is on** moves Ignis's address onto the new bridge. Ignis is briefly unreachable while that happens, and the old settings come back if it fails. A spare network card avoids that, and is offered first when there is one. A bridged network keeps renewing its address with your router
* **A network card in a bridged network keeps its settings**: firewall rules, opened ports, DHCP, network boot and the apps that serve on it carry on, on the bridge
* **VLANs for single machines**: instead of a VLAN network, a machine's adapter can have its own **VLAN** in the machine editor, or **Trunk VLANs** for a router or firewall machine. The switch port then has to carry those VLANs tagged
* A private or isolated network gives its machines their addresses by itself. Switch **Give machines their address automatically** off if you want to set them in each machine

### Ignis's own addresses

**Address** in a network card's settings gives it **DHCP**, a fixed address, or IPv4 off, and its IPv6 setting while IPv6 is on. One card carries the default route.

A change to the card your browser uses, or to the default route, has to be confirmed with **Keep these settings** within 90 seconds. If your browser cannot reach Ignis anymore and you cannot confirm it, the previous settings come back by themselves.

Two of the choices behind **+** are for Ignis itself:

* **VLAN**: a tagged network on top of a card, so Ignis itself sits on that VLAN. The switch port has to carry the tag
* **Bond** (**Several ports as one**): two or more cards grouped, so Ignis stays reachable when one loses its cable. The first card is the primary one. The card your browser uses cannot join a bond: build the bond from the spare cards, then move the address to it

### IPv6

IPv6 is **off** until you switch it on, behind the gear on **Networks**. Then each card takes its IPv6 address from your router (SLAAC, and DHCPv6 when the router asks for it), from DHCPv6 only, or a fixed one you enter, and the web interface and the apps answer on IPv6 as well.

Machines on a bridged or VLAN network pass IPv6 between themselves and your home network either way. An isolated network can be given IPv6 of its own in its settings.

### Router and DHCP

Ignis can be the router of your home or office: one network card to the internet, the others as local networks. Open the **Router & DHCP** tab (or a network's own **Router & DHCP** section) and switch on **Use this appliance as the router of its local networks**.

* **This network is the router's connection to the internet** makes that card the **adapter to the internet**. It gets its address **From the provider (DHCP)**, or a **Fixed address** with its **Gateway** and **DNS servers**, for example when Ignis sits behind another router. It is closed from the outside except for your port forwards, while the firewall is on
* Every other card can be a **Local network** with the **Address of this appliance** on it (for example `192.168.10.1/24`) and, with **DHCP server** on, a range of addresses for its devices (**DHCP: first address**, **DHCP: last address**). The DHCP server is off until you switch it on
* **Internet** lets a network's devices out to the internet. **May reach** lets them open connections to another local network. A network with neither is on its own, which suits cameras and smart-home devices
* **Devices** lists every device on the network. Give one a **name** of your own, and **Always the same address** to keep its address fixed

The [AdGuard Home](apps/adguard.md) app can answer the DNS of your local networks and filter ads for them, also for devices that are set to another DNS server (**Send all DNS through AdGuard Home** in its settings).

## The firewall

The firewall decides which services of Ignis can be reached, and from where. It is **off on a new installation**: switch it on with **Firewall on** on the **Overview** once you have looked at the settings. While it is off, **Protection** says so.

### Access, in plain words

<img alt="Firewall › Protection: what the internet can reach and what is blocked, and the Access card with each app or service set to Home network, Internet, Everywhere or Off" src="../assets/guide/firewall-access.png" width="100%">

**Protection** shows at a glance what the internet can reach, what is blocked right now, unusual traffic and what waits for you, the blocklists and port scans. Below it, the **Access** card shows the plain view:

* **Who may reach this appliance**: **My networks** (every network a service is open on), **Only my home network** (the network this browser is in) or **Only these addresses…** (the addresses or networks you type, such as `192.168.1.0/24`; your own has to be among them)
* **Apps and services**: each app or service by its name, with **Home network**, **Internet** (only the network cards facing the internet), **Everywhere** or **Off**. The web interface can neither be switched off nor limited to the internet

The **gear** opens the **Advanced settings**: every port, the rules, ping and trust. There you find:

* **Listening on this appliance**: every service with a **chip for each network card**. A lit chip means the service can be reached through that card (amber for a card facing the internet). Click a chip to switch it, for example SMB only on the card of your home network and not on the one for guests or cameras. SMB is then also only announced in the Windows and Mac network where it can be reached. The card your browser comes through cannot be switched off for the web interface
* **Always allowed**: addresses that are never blocked, also not by the protection against wrong passwords
* **Rules**, checked from the top; the first that matches decides. **Add a rule…** offers ready rules such as SMB, DNS or a web server

Changes wait in one bar at the bottom of the page; **Save and apply** saves them all together. On home network cards the web interface, SSH (while it is on) and the consoles in the browser always stay open, so no rule can lock you out of the interface from your home network.

### The other firewall parts

* **Protection**, above **Access**: blocklists (Spamhaus DROP and FireHOL level 1) and whole countries, updated every hour, 6 or 12 hours, day or week, or only by hand; blocking addresses that scan for open ports, with the firewall's log beside them; and **Unusual traffic**, which learns what is normal on your network and tells you what is not. **Block** on a finding asks for how long; findings about addresses you always allow go to a list of their own. With the [AI](apps/ai.md) app installed, **Explain** describes a finding in plain words, and **Review by AI** can judge new findings on a timer and, if you let it, block attackers from the internet. The page offers the small model made for it (about 3 GB, no graphics card needed)
* **Outgoing**: what Ignis itself, and the networks of your machines and containers, may reach
* **Port forwards**, under **Remote access**: connections from the internet sent on to a device or machine behind Ignis
* **Blocked**: what was turned away, and the addresses blocked right now. Each address shows the country it is registered in (its name on hover), or **your network** for your own devices. Ignis looks this up itself, from the address lists the internet registries publish; no address is sent anywhere

Each network card's **Zone** (**Home**, the default, or **Internet**) and its **Links** to other cards are in that card's settings under **Networks**.

> [!NOTE]
> Machines on a bridged network sit on your home network directly; the firewall of Ignis does not filter them. Give them their own firewall.

## Sign-in protection

Repeated wrong passwords are handled apart from the firewall, on the **Sign-in protection** tab. An address that fails to sign in too often is blocked, on the ports of that service, for the ban time. There is a box for **SSH**, the **Ignis sign-in**, and every installed app with sign-ins of its own (websites, mail, FTP and SFTP, share links).

* The defaults at the top: **Attempts** within the **Time window**, then the **Ban time**. **Longer bans for repeat offenders** doubles the ban each time the same address returns, up to the **Longest ban**
* **Never ban the home network** keeps private addresses out of it. Addresses of your own that should never be banned, such as your office, go on the firewall's **Always allowed** list (**Network › Protection**, behind the gear), which this tab uses too
* Each box lists its blocked addresses, with **Unban** and **Unban all**. A ban is also shown under the bell

> [!TIP]
> Blocked yourself? Sign in from another address (your phone on mobile data, for example) and unban yours, or use the console of the box.

## Network boot

**Network boot** lets the computers on the networks you tick start from Ignis instead of their own disk: choose the network card in the computer's boot menu (often F12, F11 or F8). Ignis then offers **Ignis Recovery** (to bring a computer back from its backup in [Backup & Sync](apps/backup-sync.md)), the ISO images you pick from Storage, and **netboot.xyz** with installers and tools from the internet.

On a network where your router hands out the addresses, Ignis only answers computers that ask to start from the network. Network boot works whether the firewall is on or off. Most Linux live ISOs start this way; Windows installers usually do not (use a USB stick for those). Secure Boot has to be off on the computer.

## Passthrough of network cards

A machine can also get a real network card of its own, for example a firewall or router machine. Give it the card on the **Passthrough** tab of the machine editor; see [Passthrough](machines.md#passthrough-real-hardware-for-a-machine). Do not pass through the card Ignis itself is reached on.

---

[Back to the guide](README.md) · Next: [Users and sign-in](users.md)
