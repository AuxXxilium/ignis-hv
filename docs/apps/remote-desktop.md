# 🖥️ Remote Desktop

Reach the PCs, servers and virtual machines on your network in the browser, over RDP, VNC and SSH. You keep saved connections in groups, for yourself or shared with others, with the clipboard, sound, a shared folder and wake-on-LAN. Nothing needs to be installed on the computer you sit at.

<img alt="Remote Desktop: saved connections in groups, one that does not answer" src="../../assets/screenshots/apps/remote.png" width="100%">

## Installing

Install **Remote Desktop** from the [Extensions](../apps.md) page. It requires the [Display Runtime](display-runtime.md), the screen the connections run on; the Extensions page installs it with Remote Desktop.

To use Remote Desktop, an account needs the **Graphical console** permission (see [Users](../users.md)).

## First steps

1. Open **Remote Desktop** in the sidebar, under **Apps**.
2. Press **New connection**.
3. Give it a **Name** (for example "Office PC"), pick the **Protocol** (**RDP**, **VNC** or **SSH**) and type the **Address**, for example `192.168.1.20` or the computer's name. Leave **Port** empty for the usual one: 3389 for RDP, 5900 for VNC, 22 for SSH.
4. Fill in the **User name** (for example `alex`) and, for RDP, the **Domain** if the PC has one.
5. Choose how the **Password** is handled, then **Save**.
6. Press **Connect** on the connection's card.

## What you find on its page

### Connections

The **Connections** tab lists your connections as cards, sorted under their **Group** (for example "Home", "Servers"). With more than a few connections, the ones you used last are shown first under **Recently used**. **Search connections** filters the list.

The coloured edge of a card tells you whether the computer answers on its port: green yes, red no, grey not checked yet. Right-click a card for **Test connection**, **Wake**, **Disconnect**, **Edit** and **Delete**.

### A connection's settings

- **Password**: **Saved on Ignis (encrypted)** keeps it encrypted on the box, **Ask each time** asks when you connect, and **None** is for a VNC server without a password. For SSH, **Sign in with a private key** takes a pasted key instead.
- **RDP** options: **Clipboard** (copy and paste text both ways), **Sound** (the remote computer's sound in the page), **Accept any certificate** (off: the certificate is trusted the first time and checked after that) and **Security**, where **Automatic** suits nearly every computer.
- **Shared folder** (RDP, for accounts with the storage permission): one of your shares, shown on the remote computer as a drive called **Ignis**.
- **More**: the **MAC address for Wake-on-LAN** and the **Keyboard layout** for this connection.
- **Shared with others**: only for accounts that may change the network. On, everyone who may use Remote Desktop sees the connection, or only the users you tick under **Only for** (for example `sam`). Off, it is yours alone.

### On the screen

**Connect** starts the connection on the box and shows it in the page; the screen follows the size of the page. The bar above it has:

- **Ctrl+Alt+Del**, which your own computer would otherwise keep for itself.
- **Clipboard**: a text box. **Send** passes your text to the remote computer, **Copy here** copies what it copied.
- **Upload file**, for an RDP connection with a shared folder: the files land in the **Ignis** drive.
- **Full screen**.
- **Disconnect**, which ends the connection for everyone watching it.

Several people can watch the same connection. One of them has the keyboard and mouse, and the others get **Take control**.

### Settings (the gear)

For accounts that may change the network: **Stop unused sessions after** (minutes; 0 keeps them running), **Picture quality**, the **Graphics card** the sessions draw on and the **Keyboard layout** (each connection can have its own). Under **Log**, **Show** displays what Remote Desktop did.

The **?** on the page has the full help.

## Connecting devices

- **Windows PCs** over RDP. Remote Desktop has to be switched on in the PC's Windows settings.
- **Linux servers** with xrdp over RDP, **Linux desktops** and a **Mac's screen sharing** over VNC.
- **A terminal** on a Linux or Unix computer, your router or a switch over SSH.
- **Wake-on-LAN**: enter the computer's MAC address in the connection, and a **Wake** button appears. It sends a wake-up packet on every network of your Ignis box, so a PC that is off can be started before you connect. Wake-on-LAN must be switched on in that PC's firmware (BIOS/UEFI), and the PC can take a minute to start.
- **Your Ignis machines** need no connection here: their console is on the [Virtual Machines](../machines.md) page.

The remote computer is reached from your Ignis box, not from your browser. So when you are away and signed in to Ignis, you can still reach the "Office PC" at home. The screen comes to your browser on its own port (6176 unless you change it); for use from outside your home network, see [Display Runtime](display-runtime.md).

## Good to know

- A connection that nobody has watched for the idle time ends by itself. So does one whose program ends, for example when you sign out of Windows.
- A connection can only reach its own computer and port, nothing else on your network (also over IPv6).
- Opening the same connection again in a second tab takes over your earlier one.
- If the page says Remote Desktop runs on the Display Runtime, install or start the Display Runtime on the Extensions page.
- Saved passwords and keys are stored encrypted. Your connections and the app's settings stay when you uninstall the app.

[All apps](README.md) · [Extensions page](../apps.md)
