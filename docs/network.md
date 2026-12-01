# 🌐 Network

Two pages are about networks:

* **Virtual Networks** (in the **Virtual** group): the networks your machines and LXC containers are on
* **Network & Firewall** (in the **Host** group): Ignis's own addresses, the router with its DHCP and connected devices, network boot, and the firewall

## Virtual networks

<img alt="Virtual Networks: a bridge to the home network, a private network with internet, and a VLAN" src="../assets/guide/virtual-networks.png" width="100%">

There are three kinds of network:

| Kind | What the machines get |
| :-- | :-- |
| **Bridged** | The machines sit right on your home network, like any other PC, with addresses from your router |
| **Isolated** | A private network behind Ignis. Machines on it reach each other and Ignis; with **NAT** switched on they also reach the internet through Ignis, but nothing from outside reaches them |
| **VLAN** | One tagged VLAN from your switch, on a bridge of its own: every machine on it is in that VLAN |

With no network yet, the page offers four starting points: **Bridge to your LAN**, **Private network with internet**, **Isolated network** and **VLAN**. Afterwards **+** (**New network**) in the page header makes another.

Each network is a card with its kind, its **Uplink** (the network card it is bridged to), its addresses, and the machines and containers on it under **Used by**. **Remove** deletes a network once no running machine is attached.

Below the networks, **Host interfaces** shows each network card of the host: whether it has a link, its speed, its address, and which networks it carries. **this browser** marks the card your browser reaches Ignis through.

* **Without any network**: a machine's adapter left on **NAT** needs no virtual network at all. The machine reaches out to the internet; nothing reaches in. This is the simplest choice for a test machine
* **Bridging the card Ignis itself is on** moves Ignis's address onto the new bridge. Ignis is briefly unreachable while that happens, and the old settings come back if it fails. A spare network card avoids that, and is offered first when there is one
* **VLANs for single machines**: instead of a VLAN network, a machine's adapter can have its own **VLAN** in the machine editor, or **Trunk VLANs** for a router or firewall machine. The switch port then has to carry those VLANs tagged
* An isolated network has no DHCP server of its own, apart from NAT. Give its machines fixed addresses, or use the router of Network & Firewall (below)

## Network & Firewall

<img alt="Network &amp; Firewall on its Adapters tab: a fixed address on one card, DHCP on the other" src="../assets/guide/network-adapters.png" width="100%">

**Network & Firewall** has these tabs:

| Tab | What it is for |
| :-- | :-- |
| **Overview** | A map of the internet, Ignis and your networks with their devices. Click one for its details |
| **Adapters** | Ignis's own addresses: IPv4 and IPv6 for each network card, VLANs and bonds |
| **WiFi** | Only with the [WiFi](apps/wifi.md) app: access points and joining a WiFi |
| **Router** | Ignis as the router of your local networks, with DHCP and the device list |
| **Access**, **Zones**, **Protection**, **Outgoing**, **Forwarding**, **Blocked** | The firewall |
| **Network boot** | Computers on your network can start from Ignis |

The router and the firewall have help of their own, behind the **?** of their tabs.

### Ignis's own addresses (Adapters)

Each network card has a row: **DHCP**, a fixed address, or IPv4 off, and its IPv6 setting while IPv6 is on. One card carries the default route. Below are the DNS servers.

A change to the card your browser uses, or to the default route, has to be confirmed with **Keep these settings** within 90 seconds. If your browser cannot reach Ignis anymore and you cannot confirm it, the previous settings come back by themselves.

* **VLAN**: a tagged network on top of a card, so Ignis itself sits on that VLAN. The switch port has to carry the tag
* **Bond**: two or more cards grouped, so Ignis stays reachable when one loses its cable. The first card is the primary one. The card your browser uses cannot join a bond: build the bond from the spare cards, then move the address to it

### IPv6

IPv6 is **off** until you switch it on, with **Turn IPv6 on** in its card. Then each card takes its IPv6 address from your router (SLAAC, and DHCPv6 when the router asks for it), from DHCPv6 only, or a fixed one you enter, and the web interface and the apps answer on IPv6 as well.

Machines on a bridged or VLAN network pass IPv6 between themselves and your home network either way. An isolated network can be given IPv6 of its own with **Turn IPv6 on** on its card.

### Router and DHCP

Ignis can be the router of your home or office: one network card to the internet, the others as local networks. Switch on **Use this appliance as the router of its local networks** on the **Router** tab.

* **Adapter to the internet** gets its address from your provider by DHCP, and is closed from the outside except for your port forwards
* Every other card can be a **Local network** with the **Address of this appliance** on it (for example `192.168.10.1/24`) and, with **DHCP server** on, a range of addresses for its devices (**DHCP: first address**, **DHCP: last address**). The DHCP server is off until you switch it on
* **Internet** lets a network's devices out to the internet. **May reach** lets them open connections to another local network. A network with neither is on its own, which suits cameras and smart-home devices
* **Devices** lists every device on the local networks. Give one a **name** of your own, and **Always the same address** to keep its address fixed

The [AdGuard Home](apps/adguard.md) app can answer the DNS of your local networks and filter ads for them.

### The firewall

The firewall decides which services of Ignis can be reached, and from where. It is **off on a new installation**: switch it on with **Firewall on** at the top of its tabs once you have looked at the rules.

* **Access**: what is always open on home adapters, which addresses may reach Ignis at all, every service that listens on Ignis with whether it is reachable, and your own **Rules** (checked from the top; the first that matches decides). **Add a rule…** offers ready rules such as SMB, DNS or a web server
* **Zones**: each network card is **Home** (the default) or **Internet**. On an Internet card everything is closed unless you open it; **From the internet** decides what is
* **Protection**: blocklists (Spamhaus DROP and FireHOL level 1), whole countries, and blocking addresses that scan for open ports
* **Outgoing**: what Ignis itself, and the networks of your machines and containers, may reach
* **Forwarding**: traffic between two network cards, and **port forwards** from the internet to a device or machine
* **Blocked**: what was turned away, and the addresses blocked right now

Each tab has **Save and apply**; it saves all tabs together. On home adapters the web interface, SSH (while it is on) and the consoles in the browser always stay open, so no rule can lock you out of the interface from your home network.

> [!NOTE]
> Machines on a bridged network sit on your home network directly; the firewall of Ignis does not filter them. Give them their own firewall.

Repeated wrong passwords are handled apart from the firewall, under **System › Protection** (see [System](system.md#protection)).

### Network boot

**Network boot** lets the computers on the networks you tick start from Ignis instead of their own disk: choose the network card in the computer's boot menu (often F12, F11 or F8). Ignis then offers **Ignis Recovery** (to bring a computer back from its backup in [Backup & Sync](apps/backup-sync.md)), the ISO images you pick from Storage, and **netboot.xyz** with installers and tools from the internet.

On a network where your router hands out the addresses, Ignis only answers computers that ask to start from the network. Network boot works through the firewall's DHCP service, so the firewall has to be on. Most Linux live ISOs start this way; Windows installers usually do not (use a USB stick for those). Secure Boot has to be off on the computer.

## Passthrough of network cards

A machine can also get a real network card of its own, for example a firewall or router machine. Give it the card on the **Passthrough** tab of the machine editor; see [Passthrough](machines.md#passthrough-real-hardware-for-a-machine). Do not pass through the card Ignis itself is reached on.

---

[Back to the guide](README.md) · Next: [Users and sign-in](users.md)
