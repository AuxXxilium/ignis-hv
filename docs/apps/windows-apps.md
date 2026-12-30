# 🪟 Windows Apps

Run Windows programs on your Ignis box and use them in your browser, without a Windows licence. Each program, or a few that belong together, lives in an **environment**: a Windows of its own with its own C: drive and Windows version, which sees only the folders and networks you allow. 32-bit and 64-bit programs both work. (Until Ignis 26.12.05 the page called environments bottles; only the word changed.)

<img alt="Windows Apps: three environments of Windows programs with their icons" src="../../assets/screenshots/apps/winapps.png" width="100%">

## Installing

Install **Windows Apps** from the [All apps](../apps.md) page. It requires the [Display Runtime](display-runtime.md), the screen the programs run on and the graphics card they draw with; the **All apps** page installs it with Windows Apps. The programs draw on a free graphics card when there is one, otherwise on the processor.

Who may do what:

- Using the environments (starting programs and desktops, stopping your own session) needs the **Graphical console** permission.
- Creating and changing environments, installing programs, drives and every setting also need the permission to start and stop host services (see [Users](../users.md)).

## First steps

1. Open **Windows Apps** in the sidebar, under **Apps**, and go to the **Environments** tab.
2. Press **Create environment**, give it a name (for example "Office") and pick the Windows version it shows to programs. Windows 10 suits nearly every program. The environment shows **Not ready** while it is prepared.
3. Press **Install a program** on the environment. Take the installer **From a share** or **Upload** it (.exe, .msi, .bat or .cmd, up to 8 GB). It is copied to `C:\Installers` and started on the environment's desktop: finish the installation there.
4. The programs it installed now show as tiles on the **Apps** tab. Click one to start it.

## What you find on its page

### Apps

Every environment with the programs found in it, each as a tile with its icon. A click starts the program on its own, without the Windows desktop and taskbar; its dialogs (Open, Save, an installer) appear over it. The tab with the screen is then called **Programs**.

- **Desktop** opens the environment's whole Windows desktop instead of one program.
- **Install a program** opens the install dialog.
- Right-click a tile for **Open without the desktop** or **Open on the desktop**. An environment runs one way or the other, not both; if it runs the other way, you are asked first and it starts again. A plain click on a tile opens the program in the session that is running, whichever way it runs.
- **Open for** a user name means someone else has the environment open. An environment runs for one user at a time.

Several programs of the same environment open in the same session. The list beside the environment's name above the screen shows their windows: pick one to bring it to the front.

### Desktop

This tab appears while you have a session open. When several environments are running, you switch between them above the screen. The bar has:

- **Install a program** and **Upload file**. You can also drop files on the screen: installers go to `C:\Installers` and start, other files land on the Windows desktop.
- **Fit to page**, which sizes the Windows screen to the page again.
- **Clipboard**: **Send to Windows** pastes your text into Windows, **Copy here** copies what Windows copied.
- **Task Manager**, for a program that hangs.
- **Full screen**.
- **Stop session**, which ends the environment's programs as Windows does at shutdown. Anything not saved is lost.

If the connection drops, **Reconnect** opens the same session again; the programs keep running meanwhile.

### Environments

Each environment as a card. Besides **Install a program**:

- A running environment has **Show programs** (or **Show desktop**, if it runs with its desktop): it opens the environment as it runs, with its programs still open, also after you left the page or closed the browser. An environment running without its desktop also has **Restart with desktop**, which asks first, because its open programs close. A stopped one has **Open desktop**.

- **Add a program** adds a program that made no shortcut, by its path, for example `C:\Program Files\App\app.exe`. It is then listed under **Added by hand**.
- **Look for programs** searches the environment again for installed programs.
- While the environment runs for you, buttons open **File Explorer**, **Windows settings**, **Control Panel**, **Add or remove programs**, **Registry Editor**, **Command Prompt** and **Task Manager** in it.
- **Access** sets the environment's drives, **Network** what it may reach, **Windows version** and **Rename** what they say.
- **Reset** makes the C: drive and registry new: every program installed in it and every file on its C: drive is deleted.
- **Delete** removes the environment with its programs and its C: drive. Shares it had as drives are not touched.

### Settings (the gear)

- **Runtime**: whether everything Windows Apps needs is there.
- **Fonts**: every environment has free replacements for Arial, Times New Roman and Courier New. **Download Microsoft's core fonts** fetches Microsoft's own web fonts (Arial, Verdana, Georgia and more) from public copies, each checked before use.
- **Sessions**: **Largest screen width** and **Largest screen height**, and under **Advanced** **Stop unused sessions after** (minutes; 0 keeps them running), the **Graphics card** and the **Keyboard layout**. Left unchanged, they follow the [Display Runtime](display-runtime.md)'s defaults.
- **Folders**: the **Environments folder** and the **Users' shared folders** (see below), and the **Drive letter of the shared folder**.
- **Isolation**: **Test the isolation** checks from inside a session that it sees only what it should, one line per check.
- **Log**: **Show the log**.

The **?** on the page has the full help.

## Drives and network

An environment reaches its own C: drive, the shared folder of whoever opens it, and the shares you add under **Access**. Nothing else on your box.

- **The user's shared folder** is each Ignis user's own folder. Every environment that user opens shows it as a drive and as the Windows Documents folder, so what one program saves another can open. Alex never sees Sam's folder.
- **Add drive** gives the environment one of your [shares](drive-shares.md) as a drive letter, **Read only** or **Read and write**. You can only add a share you have yourself, with at most the access you have. Everyone who opens the environment then has that drive.
- **Network** has two switches per environment: **Internet** (websites and everything outside your home network) and **Local network** (your Ignis box and the devices at home, such as printers, shares and your router). Both are on for a new environment. A change applies at once, even to running programs. An environment without one of them shows a chip such as **No internet**.

## Good to know

- Not every Windows program runs here. If one does not start or looks wrong, try another Windows version for its environment and Microsoft's fonts. An environment beyond repair can be **Reset**.
- A program that misbehaves only takes its own environment with it.
- Stopping a session loses whatever its programs have not saved.
- A session nobody has open is stopped after the idle time under **Settings** › **Sessions**.
- Nothing listens on the network: the screens are reached only through the Ignis interface, by a signed-in user with the permission.
- If the header says **Incomplete**, the Display Runtime is missing or off: install or turn it on on the **All apps** page.
- The **Environments folder** under **Settings** › **Folders** can move the environments to a volume or share with Unix permissions (ext4, XFS, Btrfs or ZFS) while every environment is stopped. **Users' shared folders** can be put on a share, so Drive and SMB reach the files too; each user then gets a subfolder named after them.
- Environments, their settings and the fonts stay through an update and when you uninstall the app; installing it again brings them back. Only **Delete** on an environment removes it.

[All apps](README.md) · [Installing apps](../apps.md)
