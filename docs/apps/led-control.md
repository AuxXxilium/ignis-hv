# 💡 LED Control

Drives the front panel LEDs of UGREEN NAS boxes, so their lights show what your disks do, as they did with UGREEN's own system. Each bay's LED shows its disk's activity, temperature and health, the power LED the processor's temperature and the network LED the network. You can also flash a bay to find a disk.

<img alt="LED Control: the front panel and four bays with their disks" src="../../assets/screenshots/apps/ledcontrol.png" width="100%">

## Installing

Install **LED Control** from the [Extensions](../apps.md) page, in the **Misc** group. It only works on a UGREEN NAS box (see the list below). On any other computer it finds no LED controller and does nothing.

## Supported models

LED Control talks to each box's LED controller the way UGREEN's own system does.

| Model | LEDs | LED controller |
|---|---|---|
| DXP2800 (both boards) | power, network, 2 bays | MCU on the SMBus |
| DXP2800 GT | power, network, 2 bays | embedded controller (CS201x) |
| DXP4800, DXP4800 Plus, DXP4800 Pro | power, network, 4 bays | MCU on the SMBus |
| DXP4800 GT | power, network, 4 bays | MCU on a DesignWare I2C bus |
| DXP6800, DXP6800S, DXP6800 Pro | power, network, 6 bays | MCU on the SMBus |
| DXP8800, DXP8800 Plus | power, network, 8 bays | MCU on the SMBus |
| DX4600, DX4600+, DX4600 Pro, DX4700 | power, network, 4 bays | MCU on the SMBus |
| iDX6011, iDX6012 | power, network, 6 bays | MCU on the SMBus |
| iDX6011 Pro | power, 2 network, 6 bays | MCU on the SMBus |
| DH2600 | power, network, 2 bays (white and orange) | N76E003 on the SMBus |
| DXP480T, DXP480T Plus | the front LED only (white and orange) | N76E003 on the SMBus |

The models are told apart by the name the box's firmware gives. A newer variant whose name starts with a known one (say a "DXP4800 GT2") is treated like that model.

Not yet tried on a real box: the DXP2800 GT, DXP4800 GT, DH2600 and the iDX models. If yours is one of them, flash each bay once and tell us what you see.

## First steps

Open **LED Control** in the sidebar, under **Misc**. The LEDs start in **Auto** mode right away. Check the **Bays** list: flash each bay once to see that the right LED lights for each disk, and fix the map if not (see below).

## What you find on its page

The badge in the header shows the mode in use, or **no controller** or **not running**. The page updates itself every five seconds; **Refresh** does it at once.

### Mode

- **Auto** shows activity and temperature:
  - **Power**: green; orange from 60 °C, red from 90 °C processor temperature.
  - **Network**: blue, blinking while data moves; orange without a route to the internet; red without a link. The iDX6011 Pro's second network LED shows the same.
  - **Disks**: green, blinking while busy; orange from 50 °C, red from 70 °C; red blinking when the disk's health check (SMART) says it is failing.
  - The DXP480T Plus and the DH2600 have white and orange LEDs only: green, blue and white show as white, and red as orange blinking. The DXP480T Plus's one front LED is the power LED.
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
- A model it does not know is assumed to have 8 bay LEDs, unless its name starts with a known model's. Check the LEDs with **Flash** and set the map by hand if they are off.
- The page needs the system permission (see [Users](../users.md)).
- The mode and your bay map survive a system update. **Uninstall** removes them.

[All apps](README.md) · [Extensions page](../apps.md)
