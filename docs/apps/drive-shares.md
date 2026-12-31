# 📂 Drive & Shares

Drive & Shares is one page for your shared folders. In the browser (**Drive**) you browse, upload, preview, edit and share files, also with a link for people who have no account. On the network (**Shares**) the same folders are offered over SMB like a NAS, and over SFTP and FTPS if you want, so Windows, Macs and Linux computers open them as network drives.

<p><img alt="Files: the Family share with its folders and files, the shares and the volumes on the left" src="../../assets/screenshots/apps/drive.png" width="49%"> <img alt="Drive &amp; Shares: share links on Shared by me, with their limits, uses and buttons" src="../../assets/screenshots/apps/drive-links.png" width="49%"></p>

## Installing

Install **Drive & Shares** from the [All apps](../apps.md) page. It is a package: Drive (the files in the browser) and the network shares come together, and one switch turns both on or off.

It works better with:

* [Office Editor](office.md): edit Word, Excel and PowerPoint files right in Drive's viewer.
* The [Media Runtime](media-runtime.md): converting videos, music and pictures, and thumbnails of videos and large pictures.

The network shares use Ignis's own SMB server. If shares do not show up, check that **SMB** is on under **Settings › Services** (see [System](../system.md)), and, with the firewall on, that its adapter chip is lit under **Network › Protection** (the gear there, **Advanced settings**).

## First steps

1. Open **Files** in the sidebar (under **This device**).
2. Press the **+** beside the **Shares** heading on the left (**New share**). Give it a **Name** (for example `Family`) and pick a **Folder** with **Browse**. It can be on the data volume or another storage volume. A folder that does not exist yet is made when you save.
3. Under **Who may use it**, set the access twice: **On the network (SMB, FTP and SFTP)** and **In Drive**. Each Ignis user gets **No access**, **Read only** or **Read and write**. In Drive, **Everyone else** sets the default and you can set single users apart from it.
4. **Save**. The share appears on the left, and on the network.

People sign in to the shares with their **Ignis user** and its password, the same account as for the web interface. There are no separate share accounts. You make users on the [Users](../users.md) page.

## What you find on the Files page

Your shares and files are on the **Files** page. The list on its left has everything; the **?** opens the full help.

* **Shares**: each with its free space, and a pencil to change it. Open folders with a double-click; switch between **List** and **Grid**. **New folder** and **Upload** add things (you can also drop files and whole folders on the list). Select items to get **Download**, **Share**, **Move**, **Copy**, **Convert**, **Rename**, **Properties** and **Delete**; a right-click offers the same. The search looks through the folder and everything below it by name.
* **Shared by me**: every link you made, also the links of Photos and Video Station, with how often it was opened and downloaded. **Copy**, **QR code**, **Open**, **Edit**, **Pause** / **Resume**, **Log** and **Delete**.
* **Recycle bin**: what was deleted in Drive. **Restore** puts items back where they were, **Delete for good** removes them, **Empty** clears the bin.
* **Conversions**: what is waiting, being converted and done, with **Cancel** and **Try again**. **Convert a folder** and **Add folder** (convert new files in a folder) ask which folder; a whole share can be converted too.

Below the shares on the left, **Remote servers** lets you open your own FTP, FTPS and SFTP servers next to your shares. The **+** beside its heading (**Add a server**) asks for its address, user name and password (or a private key for SFTP). You can browse, upload, download, rename and delete there, and move or copy files between a server and your shares.

### Previews and editing

A double-click opens a file over the whole window. Drive shows pictures, videos, music and PDFs, Word, Excel and PowerPoint files, OpenDocument, e-books (.epub), Markdown, code, CSV and archives (as a list of what is inside). The old Office formats (.doc, .ppt and the like) show their text only; **Download** gives you the original.

If you may write to the share, **Edit** opens text, Markdown, code and CSV files in a simple editor (**Save** or Ctrl+S). Word, Excel and PowerPoint files open in the [Office Editor](office.md) if it is installed.

### Share links

**Share** on files or a folder makes a link that works without an account. You choose **What people may do** (**View and preview**, **Download**, and for a folder also **Upload** and **Delete**). Upload alone makes a file request: people can send you files but see nothing that is there. You can also set:

* **Protect with a password**, **Expires**, **Downloads allowed** and **Openings allowed** (0 = no limit).
* **Its own name (optional)**: an easy address such as `https://192.168.1.10/s/holiday`. Give such a link a password, since anyone who guesses the name can open it.
* **Tell me when someone…** downloads, uploads or deletes: under the bell or by email.
* For uploads: how many files, the largest file, and **Only these kinds** (such as `jpg, pdf`).

**Create link** shows the address with **Copy** and a QR code for a phone.

### Rights for single folders

A folder inside a share can have rights of its own, for example `Taxes` in `Family`, which only the parents may open. They are the same in Files, over SMB, FTP and SFTP, and in Photos, Video and Audio.

<p><img alt="Rights for the folder Taxes: the parents may change it, for everyone else it is closed" src="../../assets/screenshots/apps/drive-rights.png" width="60%"></p>

1. In **Files**, right-click the folder and choose **Rights for this folder…**. You need the storage permission for it.
2. Choose for each group and each user: the arrow (as the folder above), the lock (closed), the eye (may see) or the pencil (may change). The three boxes at the top show at once who may do what.
3. **Save**. Closed folders are closed right away; in a large share, writing the rights to all files takes a little longer.

**As the folder above** takes the rights off again. The settings of a share (its pencil) list its **Folders with their own rights**.

* What you choose for a user counts before what you choose for their groups. If one of a user's groups is closed out, so is the user.
* A folder can only narrow or widen things for people who may use the share. It lets nobody new into it.
* A closed folder is closed with everything in it. Rights further down do not open it again.
* Guests, computers that connect by NFS, and players such as TVs get only what the least entitled entry gets.
* The rights go along when the folder is moved or renamed inside the share. A copy starts without any.
* Whoever manages the storage still reaches every folder in Files, Photos, Video and Audio. Docker does not know these rights: who may manage extensions can give a container any folder.

### Converting

**Convert** turns videos into H.264 in MP4 (or H.265 / AV1), music into AAC or MP3, and HEIC, TIFF, WebP and BMP pictures into JPEG. The new file goes beside the original or into another folder. **Convert new files here…** on a folder converts everything new that arrives there. Converting needs the [Media Runtime](media-runtime.md) and uses the graphics card when it can.

### Settings (the gear)

Only accounts with the storage permission see the gear:

* **How to connect**: the addresses of each share for Windows, macOS and Linux, each with a copy button, and **Show this appliance in the network**.
* **FTP and SFTP**: the ports, and **Also plain FTP, without TLS** (only for old clients).
* **Links and the recycle bin**: **Allow share links for people without an account**, and **Keep deleted items (days, 0 = until emptied)** (30 days unless you change it).
* **Who signs in to the shares**: the Ignis users, how many shares each may use, and whether they may use FTP and SFTP.
* **Storage**: where shares can live, with the space left.

Changes wait in the bar at the bottom until you press **Save** or **Discard**.

## Connecting devices and apps

* **Windows**: in File Explorer type `\\ignis\Family` or `\\192.168.1.10\Family`. With **Show this appliance in the network** on, Ignis also shows up under **Network**.
* **Mac**: in the Finder, **Go › Connect to Server**, then `smb://192.168.1.10/Family`. Ignis also appears in the Finder's sidebar. A share with **Time Machine target for Macs** on can take your Mac's backups; **Limit backups to** caps their size.
* **Linux**: open `smb://192.168.1.10/Family` in your file manager.
* **SFTP**: port 2222 (port 22 stays for SSH). Sign in as, for example, `alex`; each share you may use is one folder.
* **FTPS**: port 21, with passive ports 50000 to 50100. It uses Ignis's HTTPS certificate.
* **Share links**: `https://192.168.1.10/s/...`. They work wherever the web interface can be reached; from the internet only if you open the interface (or Web Station) to it.
* **The Ignis app** for Windows, macOS and Linux opens Drive too (see [Tools](../../tools/README.md)).

FTP, FTPS and SFTP also need the user's **FTP, FTPS and SFTP** permission on the [Users](../users.md) page. SMB follows each share's list alone. While shares are offered, the firewall opens SMB (445) and NetBIOS (137 to 139), and the FTP and SFTP ports while those run. Under **Network › Protection**, behind the gear, the adapter chips switch SMB off for single network adapters, for example the one for guests; Ignis then shows up in the Windows and Mac network only where SMB can be reached.

### NFS for Linux and other servers

Linux computers, other hypervisors and many players mount a share by NFS version 4. It is off until you turn it on in the settings (the gear). Then open a share with its pencil and turn on **Computers may mount this share by NFS**.

* **Who gets in** is decided by the address alone: NFS asks for no user name and no password. Name single computers (192.168.1.20) where you can, or a network (192.168.1.0/24), each with **Read only** or **Read and write**.
* Whoever works on such a computer reaches this share and nothing else. The share's list of users does not apply to NFS.
* **Only on the networks I choose** offers NFS on those networks and nowhere else.

## Good to know

* SMB, FTP and SFTP cannot ask for a second factor: a user with two-factor sign-in opens the shares with the password alone. You can also make app passwords for the shares in your profile (your name at the top right › **My profile**).
* A share that shows **no one has access** is offered, but nobody can open it.
* A changed password or access list applies to new connections. On Windows, sign out or restart to force a new connection.
* If the address by name does not work, use the address by IP shown under **How to connect**.
* Large files are not previewed (for example documents above 40 MB), nor password-protected files: **Download** opens them in their own program. 7z and RAR archives and Apple Pages, Numbers and Keynote files have no preview.
* Five wrong passwords on a share link from one address lock that address out for a few minutes; repeated wrong FTP or SFTP passwords get the address banned for a while.
* Plain FTP sends the password readable over the network. Prefer SFTP or FTPS.
* Removing a share or uninstalling the package never deletes the files in it. Back up your shares with [Backup & Sync](backup-sync.md).
* Files deleted in Drive go to a recycle bin of their share. Files deleted over SMB are kept only if **Recycle bin** is on for that share.
* Shares, their access lists and Drive's links survive system updates and app updates. **Uninstall** removes Drive's settings and every share link.

[All apps](README.md) · [Installing apps](../apps.md)
