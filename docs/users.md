# 🔐 Users and sign-in

Who may sign in to Ignis, what each person may do, which machines they reach, and how sign-ins are protected. Accounts are managed on the **Users** page (in the **This device** group), which only accounts with the permission to manage accounts see.

<img alt="The Users page: root, alex as administrator, sam as operator and a disabled guest account" src="../assets/guide/users.png" width="100%">

## root and your own account

`root` is the account of the host itself. It signs in with the password you set in the installer, the same password works on the console and over SSH, and it can always do everything. It is listed as **host account** and cannot be edited or deleted on this page.

Make an account of your own for daily use, with the **Administrator** role. `root` is shared with the console and SSH, cannot be limited, and there is only one of it, so nobody can tell two people's actions apart or take access from just one of them.

An Ignis account is not an account on the host's Linux system: it gives no SSH or file access to the host, and deleting one cannot break anything.

## Adding and editing accounts

**+** in the page header adds an account. Each account has a row with buttons to **Edit** it and **Delete** it; its right-click menu also opens its **Permissions** and **Profile** and has **Turn off two-factor sign-in** (when it is on).

<img alt="Editing the account sam on its Permissions tab: the machines sam may reach and the permissions the Operator role set" src="../assets/guide/user-permissions.png" width="600">

The editor is one dialog with three tabs and one **Save**:

* **Account**: **Name** and **Password**. A name cannot be changed later. A password needs at least 8 characters, with three of these four: lowercase, uppercase, digits, symbols. **This account may sign in**: switch it off to disable the account without deleting it. It is signed out at once, its open file shares are closed, and the sign-in page refuses it with the same answer as a wrong password. **Role**: the starting point for the permissions
* **Permissions**: **Machines this user may reach** (**All machines**, also the ones made later, or **Only these**, a list of the virtual machines and LXC containers), what the account may do, and the **Pages** it is shown. A hidden page is locked for the account, also when it is opened by its address. Switching on a page the account may not use yet gives it the permission it needs and says so
* **Profile**: display name, email address, note and picture

### Roles

A role is a preset that fills in the permissions; you can change any of them afterwards. A line under the role picker in the editor says what each one holds, and the **?** of the Users page explains them in full.

| Role | Meant for |
| :-- | :-- |
| **Administrator** | Everything, including users, storage, networks, extensions and the appliance itself, its restart and shutdown among it |
| **Operator** | Running what is already there: starting and stopping machines and containers, their consoles, taking and restoring snapshots, running their timed tasks, and the apps and shared folders it is given. It creates, changes and deletes nothing, and nothing on the host |
| **User** | An everyday account: the apps and shared folders it is given (Drive, Photos, Calendar & Contacts and the others), and the machines assigned to it, which it sees without changing them |

Restoring a snapshot is part of the **Operator** role on purpose: someone who looks after a machine should be able to roll it back without asking an administrator.

### What each permission allows

Every permission says what it allows, and under it which of your apps it opens. They come in three groups.

**Machines** (running the guests that already exist):

| Permission | Allows |
| :-- | :-- |
| **See machines and their state** | Seeing the machines this account may reach. It also opens most apps for the account |
| **Start**, **Shut down**, **Power off**, **Reset**, **Pause**, **Resume** | Each of these buttons |
| **Graphical console** | Opening a machine's screen |
| **Serial console** | Reading a machine's serial output and QEMU log |
| **Take snapshots**, **Restore a snapshot** | Snapshots of a machine |

**Changing machines** (what exists, rather than what runs): **Create**, **Edit**, **Delete**, **Clone**, **Import**, **Export**.

**The appliance** (the host itself; each of these reaches beyond any one machine):

| Permission | Allows |
| :-- | :-- |
| **Storage, disks and RAID** | The Storage page: volumes, disk images, ISOs |
| **Networks, the host's name, addresses and time** | **Network › Networks**, and Ignis's own name, addresses and clock |
| **Device passthrough, and the CPU page** | **Host devices** on Virtual Machines, and **Settings › Kernel & memory** and **Tuning** |
| **Extensions, and Docker's containers** | Installing and managing apps, and the Containers page |
| **Schedules** | The Schedules page |
| **System: updates, email, API, protection, restart and shut down** | The System pages |
| **Start and stop host services (SSH, SMB…), and the fans** | Settings › Services and Fans |
| **A root shell** | Settings › Terminal: full control of the host |
| **Manage accounts** | The Users page |
| **Network boot** | Offering Ignis Recovery and boot images to computers on the network |
| **FTP, FTPS and SFTP** | Signing in over FTP, FTPS and SFTP to the shares the account may use |

The permissions also decide what the bell tells an account: disk and storage warnings go to accounts with the storage permission, the firewall's self-check to network, scheduled tasks to schedules, extensions to extensions, updates, certificates and the rest of the hardware to system, and what an app reports to those who can open that app.

Every action on Ignis checks these permissions itself, whatever the browser shows.

### Who reaches which machine

The permissions say what someone may do; **Machines this user may reach** says to which machines. An operator allowed `win11-desktop` and `home-assistant` may start and stop those two and does not even see the others.

You can set the same thing from the other side, on a machine's **Access** tab in the machine editor: who may reach this one. A user set to **All machines** shows there as ticked and locked, because their access comes from their account.

### Groups

**Users › Groups** gives several accounts the same permissions and machines at once, on top of their own, and can lock pages for all of them. An account may be in several groups; what they give adds up, and a page locked by one of them stays locked. The list of who may use a share takes groups as well: an account's own entry counts first, otherwise **No access** of one group wins.

### Accounts from a directory

**Users › Directory** takes accounts and groups from an LDAP server or an Active Directory. These people sign in to Ignis, its apps, FTP and SFTP with the password they have there; Ignis cannot change it. The connection is always encrypted and the certificate is checked: with a certificate authority of your own, upload its certificate. What an account may do is decided in Ignis, and a new one may only look at first. Network shares (SMB) take the password after the first sign-in to Ignis, or at once where the server gives out what they need.

### Which pages each account sees

**Pages** at the end of the **Permissions** tab hides pages from an account, also single parts such as **Settings › Terminal**, a page inside an app (Drive in Drive & Shares, Cloud Sync in Backup & Sync) or a whole app. A hidden page is locked: the account is refused there, also when it opens the page by its address. Every page switches with one click: switching on a page the account may not use yet gives it the permission it needs, and taking a permission away says which pages go with it. **VMs** and **Info** cannot be hidden.

### Each account's own data

With several accounts, each one sees only what is its own: its AI chats, its Live TV recordings and series rules, its photos (from the folders it may open in Drive & Shares), its downloads, its own Web Browser with tabs, bookmarks and sign-ins, and its own Windows profile in Windows Apps. Administrators do not see the others' chats either. What someone wants to show others goes out with **Share with…**: an AI chat, a Drive file or folder, an Audio Station playlist or a Video Station list, to view or, with **Can edit**, to change. The others find it under **Shared with me**.

A new account with the name of a deleted one starts empty: nothing of the deleted account comes back with the name.

### What Ignis refuses

* Deleting the account you are signed in with
* Removing, demoting or disabling the last administrator that can sign in. Make another account an administrator first
* Deleting an account ends its sessions at once and closes its open file shares. Apps that signed in with it are refused

## Your own account

Everything about your own account is in the account menu under your name, at the top right.

### Changing your password

**Change password** works for every account, also without the permission to manage accounts. For `root` it changes the real password of the host: the console and SSH want the new one too.

An administrator can also set a new password for someone else, in their editor.

### Two-factor sign-in

<img alt="Setting up two-factor sign-in: a QR code for an authenticator app and the key to type in by hand" src="../assets/guide/two-factor.png" width="560">

With two-factor sign-in, Ignis asks for a code from an app on your phone after the password, so a password alone is not enough. To set it up:

1. Open **Two-factor sign-in** in the account menu, enter your password and press **Set up an authenticator app**
2. Scan the QR code with an authenticator app (Google Authenticator, Microsoft Authenticator, 1Password, Aegis, Bitwarden and others), or type in the key shown beside it
3. Enter the six-digit code the app shows and press **Turn on**
4. Keep the **eight recovery codes** somewhere safe. Each signs you in once without the app

* **Don't ask again on this device for 30 days**, ticked at the code step, skips the code in a browser you trust. **Trusted devices** in the same dialog lists those browsers and forgets them. A new password, new recovery codes or turning two-factor off forgets them all
* **Code by email**: with email set up (**Settings › Notifications**) and an email address in **My profile**, you can also sign in with a code sent by email
* Lost your phone and your recovery codes? An administrator presses **Turn off two-factor sign-in** on your row. You then sign in with your password alone and can set it up again

Signing in over SSH does not ask for the second factor. Switch SSH on only while you need it (**Settings › Services**).

### My profile

**My profile** has your **Display name**, your **Email address** (for codes by email and messages from Ignis), a **Note** and a picture. It also lists:

* **Ignis app**: the phones and computers signed in with the [Ignis app](../tools/README.md). **Sign out** ends one of them at once, **Sign out all** every one
* **Sign-in for other apps**: app passwords (below)

### App passwords

Some apps sign in to Ignis on their own: a file manager over SMB, an FTP or SFTP client, a calendar on your phone, a chat app, a music or video player. They cannot ask for your second factor. So for each kind of app you decide:

* **Allow my Ignis password**: the app takes your normal password (and any app passwords too)
* or only **app passwords**: a password of its own for each device, made with **Make an app password** (at least 12 characters, or one made for you). **Revoke** ends one without changing your real password

The kinds are **Network shares (SMB)**, **FTP, FTPS and SFTP**, **Calendar & Contacts**, **Chat apps (Element, FluffyChat …)**, **Music apps (Subsonic)** and **Video apps (Jellyfin, Infuse)**, each shown once its app is installed. All of them are here in your profile, also the ones Calendar & Contacts and Audio Station had on their own pages before.

The password an app password keeps for SMB and for music players is stored encrypted, with a key only your Ignis can read. If that key is ever lost, the bell tells the administrators and **Users** offers to reset it; SMB then needs its app passwords made again.

### Screen lock and signing out

**Screen lock** in the account menu locks Ignis after a time without activity (**Never** by default), or signs you out, and **Lock now** locks it at once. Locked, your windows stay open behind the sign-in page; your password (and code) opens them again. **Sign out** ends your session.

## Tokens for other programs

Home Assistant, Prometheus and similar programs read Ignis's readings through the monitoring API with a **token**, not with an account. The API only reads; nothing can be changed through it. It is set up on **Settings › API**; see [API](system.md#api).

## Protection against guessing

An address that fails to sign in too often is blocked for a while, at the sign-in page and over SSH. The limits and the blocked addresses are on **Network › Sign-in protection**; see [Network](network.md#sign-in-protection).

---

[Back to the guide](README.md) · Next: [Apps](apps.md)
