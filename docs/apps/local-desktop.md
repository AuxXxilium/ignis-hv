# 🖥️ Local Desktop

The Ignis desktop on a monitor plugged into the box itself. You get the same desktop you know from the browser, with your icons, pinned apps and wallpaper, and work on it with a keyboard and mouse at the box. Handy when the box sits under your desk or next to the TV, or when you just want to check something without picking up another computer.

<img alt="Local Desktop: the desktop is on the monitor, with the graphics card, the resolution and the keys to switch" src="../../assets/screenshots/apps/localdesktop.png" width="100%">

## Installing

Install **Local Desktop** from the [All apps](../apps.md) page, in the **Apps** group. It requires:

- the [Display Runtime](display-runtime.md), which draws the screen;
- the [Web Runtime](web-runtime.md), which is the Chromium that shows the desktop.

The **All apps** page installs both with it. Its page is for accounts with the System permission.

## First steps

1. Install it. Once it runs, it waits for a monitor.
2. Plug a monitor, a keyboard and a mouse into the box. The desktop starts on the monitor by itself; there is nothing to click.
3. Sign in at the box with your Ignis user name and password.

You sign in every time: at each start, after a restart of the box and after the screen locked itself. Whoever signs in sees what their account may see, as in the browser.

## What you find on its page

The **?** on the page has the full help.

- **Screen**: what the desktop is doing now (**Waiting for a monitor**, **Starting**, **Running** or **Did not start**), since when, and **Restart**. If the desktop ended three times in a row, the box's text console stays and the page says why.
- **Graphics cards**: every card with a display output, the monitor plugged into it and its state. The desktop uses a card with a monitor plugged in.
- **Settings** (the gear beside the **?**): applied at once while the desktop runs.
  - **Graphics card**: **Automatic: the one with a monitor**, or one card by name.
  - **Resolution**: **The monitor's own**, or a resolution the monitor offers.
  - **Size of everything**: makes text and icons larger or smaller, for a big screen across the room.
  - **Keyboard layout**: **As the appliance**, or a layout of your own.
  - **Lock after**: when nobody touched the keyboard or mouse for that long, the desktop goes back to the sign-in. Open windows close; your desktop's arrangement stays. 10 minutes unless you change it.
  - **Screen off after**: the monitor is switched off; a key or the mouse switches it on again. A video playing keeps it on. 15 minutes unless you change it.

## The text console

**Ctrl+Alt+F1** shows the box's text console, **Ctrl+Alt+F7** the desktop again.

## Good to know

- Your desktop follows you: the icons, their names and places, pinned apps and wallpaper are kept with your account on Ignis, so the browser and the box's own screen show the same desktop. Which windows are open stays with each screen.
- While the desktop runs, its graphics card cannot be passed through to a machine. Stop the Local Desktop first.
- Chromium's own menus and messages are in your language.
- The Local Desktop starts again by itself when the box's certificate is renewed or the interface moves to another port.
- Nothing of a sign-in is kept on the box's screen.

[All apps](README.md) · [Installing apps](../apps.md)
