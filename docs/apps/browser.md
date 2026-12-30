# 🌍 Web Browser

A web browser that runs on your Ignis box and shows inside the Ignis page, with tabs. Use it to open your router, printer or camera from anywhere, to visit a site you would rather not open on your own computer, and to save downloads straight onto a share. It is Chromium, from the [Web Runtime](web-runtime.md), and you decide on its page what it may reach.

<img alt="Web Browser: Status and log, with who watches and controls the browser, and its log" src="../../assets/screenshots/apps/browser.png" width="100%">

## Installing

Install **Web Browser** from the [All apps](../apps.md) page. It requires the [Display Runtime](display-runtime.md), the screen the browser runs on and the graphics card it draws with, and the [Web Runtime](web-runtime.md), which is Chromium itself. The **All apps** page installs both with the browser. An older Web Browser brings the Web Runtime with its next update.

The browser draws on a free graphics card when there is one (Intel, AMD or NVIDIA), and otherwise on the processor. An NVIDIA card also needs the [NVIDIA GPU](nvidia.md) app.

To open the page, an account needs the **Graphical console** permission (see [Users](../users.md)). Only accounts that may change the network can change the browser's settings; everyone else sees them read-only.

## First steps

1. Open **Web Browser** in the sidebar, under **Apps**.
2. Press **Start the browser**. The first start after a while takes a few seconds.
3. Type an address, for example `192.168.1.1` for your router. Without `http://` or `https://` in front, `http://` is added.
4. Open the gear beside the **?** and choose where downloads go.

The browser stops by itself when nobody has used it for a while (30 minutes, unless you change it).

## What you find on its page

### The controls

You can work with two kinds of controls. Pick one for each device under the gear, **On this device** › **Controls**:

- **Chromium's own tabs and address bar**, as you know them from Chromium. **Downloads**, **Full screen** and **More** sit in the page header.
- **The Ignis toolbar**, which is easier to use by touch: **Back**, **Forward**, **Reload**, **Home**, the address field, **New tab**, **Close tab**, **Downloads**, **Full screen** and **More**. A tab strip under it shows every open tab. Click a tab to switch to it, or its **×** to close it.
- **Automatic** uses Chromium's own controls on a computer and the Ignis toolbar on a phone.

The browser follows the device that opened it last.

- **Downloads** lists what the browser downloaded, newest first. Files are saved without asking where. **Open folder** opens the folder in Drive if it is on a share and Drive is installed, or else on the **Storage** page.
- **Full screen** shows only the browser. Esc leaves it.
- **More** (⋮) holds **Clipboard**, **Release control**, **Status and log** and **Stop the browser**. **Stop the browser** ends it for everyone who is watching.
- **Clipboard** opens a box over the screen: **Send to the browser** puts your text there to paste, and **Copy here** copies what the browser copied to your own computer.

### Settings (the gear)

- **On this device**: **Controls**, as above. Anyone can change this, because it is kept in your own browser only.
- **Browser**: the **Start page** (empty: Chromium's new tab page). **Downloads go to** the browser's own folder or a folder on one of your shares (**Folder in the share**, made if it is not there). **WebGPU (experimental)** is for pages that need WebGPU on the graphics card. **Keep the profile** keeps history, cookies and sign-ins from one session to the next; off, they are wiped each time the browser stops.
- **Network**: **Internet** lets the browser reach websites. **Local network** lets it reach your Ignis box and the devices at home. With both off it reaches nothing. Both apply at once, even to a running browser.
- **Screen**: **Screen size** (**Follows this page** or a fixed size), **Picture quality**, **Graphics card**, **Keyboard layout** (the one you type on) and **Stop unused sessions after** (minutes; 0 keeps it running).

Press **Save** in the bar at the bottom (or **Discard**). The start page, the downloads folder, the screen size, the graphics card, the keyboard and WebGPU apply from the next start: choose **Stop the browser** in **More**, then start it again.

### Status and log

**More** › **Status and log** shows whether the browser is running and since when, who is watching and who has control, what it is drawn on, whether the profile is kept and where downloads go. It also shows the Chromium version and what the browser may reach right now. **Updates** opens the **All apps** page. **Log** shows the app's log and Chromium's own; **Refresh** reads it again. **Back to the browser** returns to the screen.

The **?** on the page has the full help.

## Sharing a browser session

Several people can watch the same browser at once. One of them has the keyboard and mouse: the first to connect while nobody has control. The others see **Watching: someone else has control** and a **Take control** button. **Release control** in **More** hands it back.

If you open the browser again in a second tab or window, the new one takes over your earlier connection.

## Reaching devices at home

With **Local network** on, the browser opens pages that only your home network sees: your router at `192.168.1.1`, a printer's settings page, a camera or a machine's web interface. Because the browser runs on the box, this also works when you are away and signed in to Ignis from outside.

The screen reaches your own browser as a video stream on its own port (6172 unless you change it). To use it from outside your home network, see [Display Runtime](display-runtime.md).

## Good to know

- There are no uploads: the browser opens no file picker, so you cannot send a file from here to a website. Printing, browser sign-in and sync are switched off too.
- The browser can write only to its downloads folder, and every connection it opens is checked against the two **Network** switches on the box itself.
- Anyone who can open the page can use whatever the browser reaches, including your home network if **Local network** is on.
- **New tab** and **Close tab** are there because your own browser keeps Ctrl+T and Ctrl+W for itself.
- If the firewall blocks outgoing connections by default, the browser is let out by itself while **Internet** is on.
- The screen opens only inside the Ignis interface. Opened on its own in a browser tab, the page says so.
- Chromium's own menus and error pages are in your language.
- A newer Chromium comes with an update of the Web Runtime on the **All apps** page.
- The settings, the profile and the browser's own downloads stay when you stop, update or uninstall the app, and reinstalling picks them up again.
- Downloads you send to a share belong to that share, so back them up with it (see [Backup & Sync](backup-sync.md)).

[All apps](README.md) · [Installing apps](../apps.md)
