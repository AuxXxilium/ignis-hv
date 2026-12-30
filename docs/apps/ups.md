# 🔋 Power & UPS

Watches the UPS (uninterruptible power supply) your Ignis box runs on. When the power fails, it shuts down your machines, containers and apps in the order you choose, then Ignis, before the battery is empty, and starts them again when the power is back. Other devices on the same UPS, such as a Synology, can follow it through Ignis and shut down too.

<img alt="Power &amp; UPS: on mains power with the battery ready, the power drawn now and what it costs" src="../../assets/screenshots/apps/ups.png" width="100%">

## Installing

Install **Power & UPS** from the [All apps](../apps.md) page, in the **Apps** group. You need a UPS connected one of three ways:

- by **USB cable** to your Ignis box,
- through the UPS's own **network card** (SNMP),
- or through **another NUT server** that already watches the UPS, for example a Synology or a PC.

Ignis uses Network UPS Tools (NUT), which knows most UPS brands.

## First steps

1. Open **Power & UPS** in the sidebar, under **Apps**, and go to the **Connection** tab.
2. Pick how the UPS is connected:
   - **USB cable**: the UPSes on the USB ports are listed with their driver; **Use this one** fills it in, and **Search again** looks once more. **usbhid-ups** fits most UPSes (APC, Eaton, CyberPower and many more), even many that are not listed.
   - **Network card (SNMP)**: the address of the UPS's network card, the **SNMP version** and the **Community** (v1, v2c) or user and passwords (v3).
   - **Another NUT server**: its address, port, UPS name, user and password.
3. Press **Save**. This restarts the UPS service, and the **Status** tab shows the UPS a few seconds later.
4. Check the **Shutdown** tab and adjust when and in which order things shut down.

## What you find on its page

### Status

Whether the box runs on mains power or on battery, the battery charge and the load. **Now** shows the battery, runtime left, load and voltages, with **Test the battery** to start the UPS's own battery test. **The UPS** shows its model, connection, driver and the result of the last battery test. **The last day** draws one reading a minute. **Events** lists when the power went and came back, a low battery, a UPS that cannot be reached and every shutdown.

Each event also goes to the bell, and by email or webhook as **Settings › Notifications** sends it on (see [System](../system.md)).

### Shutdown

- **When to shut down**, while the UPS runs on battery, whichever comes first: **After on battery for** some minutes, **Or when the battery is below** a percentage, **Or when the runtime left is below** some seconds. 0 switches a rule off. The UPS's own low-battery signal always shuts down. **Shut down when the power fails** switches the whole thing on or off.
- **Shutdown order**: virtual machines, LXC containers, Docker containers and apps, top to bottom, each with its own time before the next step starts. Machines are asked to shut down as with a press of the power button. With **Power off machines that do not shut down in time** on, any still running after their time are switched off.
- **After the shutdown**: **Have the UPS switch off and on again with the mains** cuts the UPS's power after the delay you set and switches it back on when the mains returns. **Start again what ran before the power cut** starts the machines and containers that were running, a minute after Ignis is up.

Out of the box: 5 minutes on battery, 30 % battery or 3 minutes of runtime, whichever comes first.

### NUT server

Lets other devices on the same UPS follow it through Ignis (see below).

The **?** on the page has the full help.

## Connecting other devices

Switch on **NUT server on port 3493** on the **NUT server** tab. Set the **User for the devices** and **Password**, and tick the network adapters it should be reachable on (none ticked: all). The firewall opens port 3493 there only while the server is on. When Ignis shuts down for the power, it tells the devices first, so they shut down too.

On a Synology: **Control Panel › Hardware & Power › UPS**, choose **Synology UPS server** as the type and enter your Ignis box's address, `192.168.1.10`, as the server. A Synology always signs in as **monuser** with the password **secret**, so leave those as they are when a Synology follows.

The other way round, Ignis can follow a UPS that a Synology watches: on the Synology, switch on **Enable network UPS server** and add `192.168.1.10`. In Ignis choose **Another NUT server** with the Synology's address; the UPS name is **ups**, the user **monuser** and the password **secret**. When that server shuts down, Ignis shuts down too. While Ignis follows another server, it cannot share the UPS itself.

## Good to know

- Set your box's firmware (BIOS/UEFI) to power on after a power loss ("Restore on AC power loss"). Then the box starts by itself when the UPS switches back on.
- Give each step of the shutdown order enough time. Machines that are still busy when their time is up are switched off if **Power off machines that do not shut down in time** is on.
- The **Overview** page shows the UPS under **All details** of **This appliance**, and says at the top when it needs a look.
- The settings, the events and the last day of readings survive a system update.

[All apps](README.md) · [Installing apps](../apps.md)
