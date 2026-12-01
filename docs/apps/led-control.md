# 💡 LED Control

Drives the front panel LEDs of UGREEN NAS boxes, so their lights show what your disks do, as they did with UGREEN's own system. Each bay's LED shows its disk's activity, temperature and health, the power LED the processor's temperature and the network LED the network. You can also flash a bay to find a disk.

<img alt="LED Control: the front panel and four bays with their disks" src="../../assets/screenshots/apps/ledcontrol.png" width="100%">

## Installing

Install **LED Control** from the [Extensions](../apps.md) page, in the **Misc** group. It only works on a UGREEN NAS box: the DXP2800, DXP4800, DXP6800, DXP8800, DX4600, DX4700, iDX6011, and the single front LED of the DXP480T Plus. On any other computer it finds no LED controller and does nothing.

## First steps

Open **LED Control** in the sidebar, under **Misc**. The LEDs start in **Auto** mode right away. Check the **Bays** list: flash each bay once to see that the right LED lights for each disk, and fix the map if not (see below).

## What you find on its page

The badge in the header shows the mode in use, or **no controller** or **not running**. The page updates itself every five seconds; **Refresh** does it at once.

### Mode

- **Auto** shows activity and temperature:
  - **Power**: green; yellow from 60 °C, red from 90 °C processor temperature.
  - **Network**: blue, blinking while data moves; yellow without a route to the internet; red without a link.
  - **Disks**: green, blinking while busy; yellow from 50 °C, red from 70 °C; red blinking when the disk's health check (SMART) says it is failing.
  - On the DXP480T Plus, the one front LED is white, and red from 90 °C processor temperature.
- **On** makes every LED white, **Off** every LED dark.

### Front panel

The model and how many bay LEDs it has, what the power and network LEDs show now, and the **Bay map**: how disks are matched to LEDs (**Your map**, or automatic).

### Bays

One row per disk: the **LED** it lights, the disk and its size, **Model and serial**, the **Bay**, **Temperature**, **Health** and what its LED **Shows** right now.

- **Flash** lights that LED fast in white and darkens the other bay LEDs, so you can find the disk in the box. It stops by itself after two minutes, or with **Stop**. Flashing works in every mode.
- To change which LED a disk lights, pick it in the **LED** column. **LED n (automatic)** marks the automatic choice. Picking an LED another disk already has swaps the two. **Save and apply** applies the map at once; **Discard** forgets your changes.
- **Back to automatic** removes your own map.
- An M.2 disk has no LED of its own; it lights one only through your map.

The map belongs to the bay, not to the disk: a disk moved to another bay lights that bay's LED.

The **?** on the page has the full help.

## Good to know

- A sleeping hard disk is never woken up: its temperature and health are read only when it is busy anyway. SSDs and NVMe drives are read every minute.
- When LED Control stops or is removed, it leaves the LEDs steady: white, or dark in **Off** mode.
- If the page says **No UGREEN LED controller found**, it also says why. **Look again** searches at once; it also looks again every five minutes by itself.
- A model it does not know is assumed to have 8 bay LEDs. Check the LEDs with **Flash** and set the map by hand if they are off.
- The page needs the system permission (see [Users](../users.md)).
- The mode and your bay map survive a system update. **Uninstall** removes them.

[All apps](README.md) · [Extensions page](../apps.md)
