# 📶 WiFi

WiFi lets a WiFi card in your Ignis box serve a WiFi of its own, or connect Ignis to an existing WiFi. Use it to make Ignis your home router with WiFi, to give guests a WiFi of their own, or to run a box that has no network cable. WiFi has no page of its own: once it is installed, each WiFi card shows as a card under **Network & Firewall › Networks**, and you set it up there.

## Installing

Install **WiFi** from the [Extensions](../apps.md) page. It needs no other app.

It brings the drivers and firmware for WiFi cards from Intel, MediaTek, Realtek, Qualcomm Atheros and Broadcom. You need such a card in the box: the WiFi card's settings appear only when WiFi is installed and Ignis finds a card. Not sure your card is supported? **Driver Check** on Ignis's **Info** page lists every WiFi card with the driver it uses, and says when the WiFi app has a driver for it.

WiFi is built for the kernel of your Ignis release. After a system update it updates itself; until it has, it does not start.

## First steps

1. Open **Network & Firewall**, go to the **Networks** tab and press **Edit** on your WiFi card. Its editor opens on the **WiFi** section.
2. Check the **Country** (two letters, such as `DE` or `US`) behind the gear on **Networks** (**Settings for all networks**). It decides which channels and power are allowed. Until you save one, Ignis takes the country of your box's time zone.
3. With no WiFi made yet, the WiFi section opens on **New WiFi**. Enter the **WiFi name** and the **Password** (8 to 63 characters), and pick the **Security**: **WPA2 and WPA3 (recommended)**, **WPA3 only** or **WPA2 only**.
4. Tick the **Bands** the WiFi should be on: 2.4, 5 and 6 GHz.
5. Choose its **Network** (see below) and press **Make WiFi**.

## What you find in the WiFi section

Across the top, one tab per WiFi you serve, then **Join a WiFi** and **Radios**. **New WiFi** makes another one, for example a guest WiFi beside your own. The **?** on the Network & Firewall page explains it in its WiFi section.

### A WiFi you serve

* **WiFi name**, **Password** and **Security**. On 6 GHz, WPA3 is the only choice: the standard asks for it.
* **Bands**: tick 2.4, 5 and 6 GHz and it is one WiFi on all of them, so devices move between the bands. Each band needs a card that sends there; one card sends on one band at a time. Ignis picks one when you save, or you choose it under **Card**. Under each band Ignis says which card serves it, or why none can.
* **Advanced**: the **Channel**, the **Channel width** and the **WiFi generation**. A band's settings hold for every WiFi on it, because they share the radio. A channel with a radar check waits a minute before the WiFi appears. Lower the generation only for old devices that cannot connect.
* **Network**:
  * **Own network**: a network of its own, like a guest WiFi. Its addresses and what it may reach are set in that network's editor under **Router & DHCP**.
  * **Join a bridge**: devices are put on one of your existing networks and get their addresses from it.
  * **Same network as another WiFi**: one network with that WiFi, so their devices see each other.
* **Delete WiFi** removes it. Its devices lose the connection.

### Timer

Each WiFi has its own **Timer**:

* **Switch the WiFi by the timer**: drag over the hours of each weekday to switch them on or off. Off, the WiFi simply stays on.
* **Use the timer of** another WiFi, so several follow one timetable.
* **Off until …** turns the WiFi off now until the timer's next on-time. **Turn back on** ends the pause.

### Join a WiFi

A card of Ignis joins a WiFi in reach. Pick the card if there are several, and refresh the list with the search button. Press **Connect** beside a WiFi and enter its password (WPA2 and WPA3 are both tried). Once joined, **Use as the internet connection** makes that WiFi Ignis's way to the internet. **Disconnect** leaves it. A card that serves a WiFi stops serving it when it joins one; Ignis then looks for another card.

### Radios

What every WiFi card can do (bands, WiFi generation, channel width, how many WiFis it serves at once) and what it does now.

## Connecting devices

Your phones, laptops and TVs see the WiFi name you chose and connect with its password, like any other WiFi. For a guest WiFi, choose **Own network**, then decide under its **Router & DHCP** whether that network may reach the internet, and under **Links** whether it may reach your other networks.

## Good to know

* Intel cards can serve a WiFi on 2.4 GHz only. They join WiFis on every band they support.
* WiFis on the same band share a card where its driver can run several at once. Otherwise the next free card takes it, and without one Ignis says no card is free.
* For 2.4 and 5 GHz at the same time, you need two radios: two WiFi cards, or a card that is two radios.
* The WiFis, their timers and the country are part of Ignis's own settings. The WiFi app itself only brings the drivers, so updating or reinstalling it leaves your WiFis as they are.

[All apps](README.md) · [Extensions page](../apps.md)
