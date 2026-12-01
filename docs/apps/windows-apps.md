# 🪟 Windows Apps

Run Windows programs on your Ignis box and use them in your browser, without a Windows licence. Each set of programs lives in a **bottle**: a Windows of its own with its own C: drive and Windows version, which sees only the folders and networks you allow. It is built on Wine, which runs both 32-bit and 64-bit programs.

<img alt="Windows Apps: three bottles of Windows programs with their icons" src="../../assets/screenshots/apps/winapps.png" width="100%">

## Installing

Install **Windows Apps** from the [Extensions](../apps.md) page. It requires the [Graphics Runtime](graphics-runtime.md), the screen the programs run on and the graphics card they draw with; the Extensions page installs it with Windows Apps. The programs draw on a free graphics card when there is one, otherwise on the processor.

Who may do what:

- Using the bottles (starting programs and desktops, stopping your own session) needs the **Graphical console** permission.
- Creating and changing bottles, installing programs, drives and every setting also need the permission to start and stop host services (see [Users](../users.md)).

## First steps

1. Open **Windows Apps** in the sidebar, under **Apps**, and go to the **Bottles** tab.
2. Press **Create bottle**, give it a name (for example "Office") and pick the Windows version it shows to programs. Windows 10 suits nearly every program. The bottle shows **Not ready** while it is prepared.
3. Press **Install a program** on the bottle. Take the installer **From a share** or **Upload** it (.exe, .msi, .bat or .cmd, up to 8 GB). It is copied to `C:\Installers` and started on the bottle's desktop: finish the installation there.
4. The programs it installed now show as tiles on the **Apps** tab. Click one to start it.

## What you find on its page

### Apps

Every bottle with the programs found in it, each as a tile with its icon. A click starts the program on its own, without the Windows desktop and taskbar; its dialogs (Open, Save, an installer) appear over it. The tab with the screen is then called **Programs**.

- **Desktop** opens the bottle's whole Windows desktop instead of one program.
- **Install a program** opens the install dialog.
- Right-click a tile for **Open without the desktop** or **Open on the desktop**. A bottle runs one way or the other, not both; if it runs the other way, you are asked first and it starts again.
- **Open for** a user name means someone else has the bottle open. A bottle runs for one user at a time.

### Desktop

This tab appears while you have a session open. When several bottles are running, you switch between them above the screen. The bar has:

- **Install a program** and **Upload file**. You can also drop files on the screen: installers go to `C:\Installers` and start, other files land on the Windows desktop.
- **Fit to page**, which sizes the Windows screen to the page again.
- **Clipboard**: **Send to Windows** pastes your text into Windows, **Copy here** copies what Windows copied.
- **Task Manager**, for a program that hangs.
- **Full screen**.
- **Stop session**, which ends the bottle's programs as Windows does at shutdown. Anything not saved is lost.

If the connection drops, **Reconnect** opens the same session again; the programs keep running meanwhile.

### Bottles

Each bottle as a card. Besides **Install a program**:

- **Add a program** adds a program that made no shortcut, by its path, for example `C:\Program Files\App\app.exe`. It is then listed under **Added by hand**.
- **Look for programs** searches the bottle again for installed programs.
- While the bottle runs for you, buttons open **File Explorer**, **Wine settings**, **Control Panel**, **Add or remove programs**, **Registry Editor**, **Command Prompt** and **Task Manager** in it.
- **Access** sets the bottle's drives, **Network** what it may reach, **Windows version** and **Rename** what they say.
- **Reset** makes the C: drive and registry new: every program installed in it and every file on its C: drive is deleted.
- **Delete** removes the bottle with its programs and its C: drive. Shares it had as drives are not touched.

### Settings (the gear)

- **Runtime**: the Wine version and what is installed.
- **Fonts**: every bottle has free replacements for Arial, Times New Roman and Courier New. **Download Microsoft's core fonts** fetches Microsoft's own web fonts (Arial, Verdana, Georgia and more) from public copies, each checked before use.
- **Sessions**: **Stop unused sessions after** (minutes; 0 keeps them running), **Largest screen width** and **Largest screen height**, the **Graphics card** and the **Keyboard layout**.
- **Folders**: the **Bottles folder** and the **Users' shared folders** (see below), and the **Drive letter of the shared folder**.
- **Isolation**: **Test the isolation** checks from inside a session that it sees only what it should, one line per check.
- **Log**: **Show the log**.

The **?** on the page has the full help.

## Drives and network

A bottle reaches its own C: drive, the shared folder of whoever opens it, and the shares you add under **Access**. Nothing else on your box.

- **The user's shared folder** is each Ignis user's own folder. Every bottle that user opens shows it as a drive and as the Windows Documents folder, so what one program saves another can open. Alex never sees Sam's folder.
- **Add drive** gives the bottle one of your [shares](drive-shares.md) as a drive letter, **Read only** or **Read and write**. You can only add a share you have yourself, with at most the access you have. Everyone who opens the bottle then has that drive.
- **Network** has two switches per bottle: **Internet** (websites and everything outside your home network) and **Home network** (your Ignis box and the devices at home, such as printers, shares and your router). Both are on for a new bottle. A change applies at once, even to running programs. A bottle without one of them shows a chip such as **No internet**.

## Good to know

- Not every Windows program runs under Wine. If one does not start or looks wrong, try another Windows version for its bottle and Microsoft's fonts. A bottle beyond repair can be **Reset**.
- A program that misbehaves only takes its own bottle with it.
- Stopping a session loses whatever its programs have not saved.
- A session nobody has open is stopped after the idle time under **Settings** › **Sessions**.
- Nothing listens on the network: the screens are reached only through the Ignis interface, by a signed-in user with the permission.
- If the header says **Incomplete**, the Graphics Runtime is missing or off: install or turn it on on the Extensions page.
- The **Bottles folder** under **Settings** › **Folders** can move the bottles to a volume or share with Unix permissions (ext4, XFS, Btrfs or ZFS) while every bottle is stopped. **Users' shared folders** can be put on a share, so Drive and SMB reach the files too; each user then gets a subfolder named after them.
- Bottles, their settings and the fonts stay through an update and when you uninstall the app; installing it again brings them back. Only **Delete** on a bottle removes it.

[All apps](README.md) · [Extensions page](../apps.md)
