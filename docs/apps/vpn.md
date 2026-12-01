# 🔐 VPN

VPN lets you reach your home network from anywhere, and send chosen networks out through a VPN. It works in two directions. **In**: your phone or laptop connects to Ignis with WireGuard, OpenVPN, IKEv2, L2TP/IPsec or Tailscale, and reaches your NAS, cameras and devices at home. **Out**: Ignis connects to a VPN provider or another site, and the virtual machines or containers you choose go online through that tunnel.

<img alt="VPN: WireGuard, OpenVPN, IKEv2 and Tailscale with the devices connected now" src="../../assets/screenshots/apps/vpn.png" width="100%">

## Installing

Install **VPN** from the [Extensions](../apps.md) page. It needs no other app.

Ignis's own internet connection never moves into a tunnel, so the web interface stays reachable whatever you connect. Everything in VPN is IPv4.

## First steps

1. Open **VPN** and go to the **Server** tab.
2. Under **How devices reach this appliance**, fill in **Address devices connect to**: the name or public address the internet reaches your Ignis at, for example `vpn.example.com` or `203.0.113.7`. Left empty, devices get Ignis's own address (`192.168.1.10`), which only works inside your network. Press **Save**.
3. Switch **WireGuard** **On** and press **Save**.
4. Give a device a name (for example "alex phone"), choose what it **May reach**, and press **Add device**.
5. Press **QR code and file** and scan the QR code with the WireGuard app on the phone.
6. On your router (`192.168.1.1`), forward UDP port 51820 to `192.168.1.10`, so the phone can connect from outside.

## What you find on its page

The page has four tabs. Right-click a row, a tile or a box (or press and hold it on a touch screen) for its actions. The **?** on the page opens its help.

* **Overview**: one tile per part (WireGuard, OpenVPN, IKEv2 · L2TP, Tailscale and **Tunnels out**) with how many devices are connected and the port. **Connected now** lists who is connected, through what, from where, the address they got and their traffic. **Log** shows the last lines of VPN, the OpenVPN server, IPsec, L2TP or Tailscale: pick one and press **Show**.
* **Server**: the devices that come in.
  * **How devices reach this appliance**: **Address devices connect to**, **DNS server for devices**, and the networks that count as "your network".
  * **WireGuard** and **OpenVPN**: each with an **On** switch, a port and an address range. Every device gets its own profile. **May reach** is **Your network**, **Everything (all traffic)** (its whole internet traffic goes through Ignis) or **This appliance only**. WireGuard devices have **QR code and file**, **Disable** / **Enable** and **Remove**; OpenVPN devices have **Download profile** (an `.ovpn` file) and **Revoke**.
  * **IPsec (IKEv2) and L2TP/IPsec** (marked experimental): for devices that connect with what is built into them. Add people with **Add or change user** (a password of 8 characters or more). **Download the CA certificate**, **Show the L2TP key** and **New L2TP key** are here too.
  * **Tailscale**: puts Ignis into your tailnet, with **Name in the tailnet**, a **Login server** (only for Headscale), **Networks to offer the tailnet** (**Offer your network** fills them in), **Offer this appliance as an exit node** and **Use routes other devices offer**. Press **Save**, then **Log in with the key** or **Log in in the browser**.
  * **Keep keys and settings if this extension is uninstalled** (see below).
* **Tunnels out**: **Add a tunnel** connects Ignis to a provider or another site. Choose the **Kind**: a WireGuard `.conf`, an OpenVPN `.ovpn` (with a user and password if the provider asks), or **IPsec IKEv2**. Load or paste the provider's file. For a provider, leave the networks behind it empty and keep **Send as the appliance's address (needed for providers)** on. For another site, list the networks behind it; **Let the other site reach your network** opens the way back. Each tunnel has **Turn on** / **Turn off**, **Reconnect** and **Remove**.
* **Routing**: **Networks through a tunnel** lists your VM networks and Docker networks. Under **Through**, pick a tunnel out or **Directly (no tunnel)** and press **Save**. **Kill switch** on: if the tunnel drops, that network goes offline instead of out over your own connection. **Your network directly** lets it still reach your home network without the tunnel.

To connect or disconnect a tunnel at set times, add the task **Connect or disconnect a tunnel** on the **Schedules** page.

## Connecting devices and apps

* **WireGuard**: install the WireGuard app on the phone or computer. Scan the QR code, or load the file from **QR code and file**. Port: UDP 51820.
* **OpenVPN**: import the `.ovpn` file from **Download profile** into an OpenVPN client. Port: UDP 1194 unless you change it.
* **IKEv2**: built into Windows, macOS and iOS; on Android use the strongSwan app. Install Ignis's CA certificate once on the device, then connect to the name under **Address devices connect to** with your user and password. Ports: UDP 500 and 4500.
* **L2TP/IPsec**: for older devices, with the user, password and the shared L2TP key.
* **Tailscale**: devices with the Tailscale app in the same tailnet reach Ignis, and the networks it offers. Offered routes and the exit node must also be approved in the tailnet's admin console.

From outside your home, the port of each server you use must be forwarded on your router to Ignis. Ignis's own firewall opens these ports by itself while the server is on (Tailscale uses UDP 41641).

> [!WARNING]
> A profile holds the device's private key. Give it to that device only. **Remove** (WireGuard) and **Revoke** (OpenVPN) make a profile stop working, wherever a copy of it is.

Profiles carry the address and port they were made with. After you change either, download the profiles again.

## Good to know

* **Works at home, but not outside?** Set **Address devices connect to**, forward the port on your router, and download the profile again.
* **Connected, but nothing reachable?** Check the device's **May reach**, and the networks that count as your network.
* Bridged and VLAN networks put their machines straight on your network, and a machine on user-mode NAT goes out as Ignis itself, so neither can be routed through a tunnel. The **Routing** tab lists them under **Cannot be routed through a tunnel:**. A machine on a bridged network can run the provider's own app inside instead.
* An IPsec IKEv2 tunnel out carries only the networks behind the far end, so you cannot pick it under **Routing**. Tailscale is not offered there either.
* IKEv2 and L2TP passwords are stored as given, because that sign-in method needs them in full.
* A WireGuard device counts as connected while it has spoken to Ignis in the last three minutes.
* An Ignis update keeps the settings, private keys, certificates and users' passwords. Disabling VPN takes every tunnel down and keeps the settings.
* **Keep keys and settings if this extension is uninstalled** is on by default: uninstalling keeps the keys and settings, and installing VPN again brings them back, so every device set up before still connects. With it off, uninstalling deletes them, and every device has to be set up again.

[All apps](README.md) · [Extensions page](../apps.md)
