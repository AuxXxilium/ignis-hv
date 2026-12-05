# 🗄️ Arx DSM

Sets up virtual machines that run Synology DSM with the [Arx](https://github.com/AuxXxilium/arx) loader, and keeps their loader up to date. Use it for Synology's own apps in a virtual machine beside Ignis. The machines it makes are ordinary Ignis machines: they also show on the **Virtual Machines** page, where you start, stop and edit them like any other.

<img alt="Arx DSM: four DSM machines, one with a loader update" src="../../assets/screenshots/apps/dsm.png" width="100%">

## Installing

Install **Arx DSM** from the [Extensions](../apps.md) page, in the **Misc** group. It needs nothing else. A DSM machine needs at least 4 GB of memory and room for its data disks.

To create DSM machines, an account must be allowed to create machines and disks (see [Users](../users.md)).

## First steps

1. Open **Arx DSM** in the sidebar, under **Misc**.
2. Under **New DSM machine**, give it a **Name**, the **Processor threads** and the **Memory (GB)**.
3. Pick the **Model**. The models are grouped by platform, the recommended one first. The note under the form says what the model is, for example how many threads DSM uses on it and which DSM version it installs.
4. Pick the **Network**: a bridge puts DSM on your network like a real NAS (see [Network](../network.md)); **NAT (reachable only through Ignis)** works without one.
5. Set the **Data disks**: up to eight, each only taking space as DSM fills it. DSM needs at least one.
6. Choose the **Setup**:
   - **Automatic** sets up the loader for the model and the newest DSM 7.4. It builds itself on the first start and boots straight into DSM's installer.
   - **I'll configure it myself** starts the loader in its own setup page, on port 7080 of the machine's address, where you choose everything.
7. Leave **Start the machine when it is ready** on and press **Create**. The progress shows under the button and in **Recent activity**.
8. With **Automatic**, the loader builds and installs DSM by itself. DSM's setup page appears on the machine's address a few minutes later; finish the setup there, as on a real Synology.

## What you find on its page

- **DSM machines**: every machine Arx DSM set up, with its model, its **Loader** version, the **DSM** version once DSM is up, whether it is running, and a note when something is going on. When a newer Arx is out, the row shows that it is available and an **Update loader** button.
- The badge in the header shows the newest Arx release. It is checked every few hours; **Check for updates** checks now.
- **New DSM machine**: the form above. **Advanced** holds Arx's own options, folded away because the defaults are right for most people: **Addons**, **Tweaks** for particular hardware (all off by default), **CPU frequency scaling** and **Redpill build**. They apply to the automatic setup only.
- **Recent activity**: the last setups and updates, who started them, when, and how they ended.

The **?** on the page has the full help.

## Updating the loader

**Update loader** asks first. It shuts a running machine down, replaces the loader, keeps its settings and starts the machine again; the first start rebuilds the loader and boots DSM. A machine that was off stays off and rebuilds on its next start. This needs an account that may edit machines, and for a running one also shut down and start them.

## Adding disks later

Whole physical disks are added afterwards on the [Virtual Machines](../machines.md) page: open the machine's **Edit** and add them with **Physical disk**. Switch on **The disk itself (model, serial, S.M.A.R.T.)** for each, so DSM sees the disk's real model and serial number and reads its S.M.A.R.T. values and temperature, and can watch its own disks as on a real Synology. NVMe disks are always emulated.

## Good to know

- Without an **Arc Patch** model, the machine gets a random serial number and MAC address, and Synology's online services (QuickConnect, DDNS, push notifications) do not work with it. The models marked **Arc Patch** have a fixed identity those services accept.
- A wrong tweak can stop DSM from starting. Turn one on only if you know your hardware needs it. If it happens, switch it off in the loader's setup page (port 7080 of the machine's address) and build the loader again.
- If a machine says **The loader is waiting in its setup (port 7080)**, open port 7080 of the machine's address in a browser and finish there.
- If DSM does not come up, the machine's log on the **Virtual Machines** page shows the loader's progress and why.
- A setup that fails removes the disks it made; the reason is in **Recent activity**.
- Back up a machine like any other virtual machine, or with DSM's own backup tools inside it.
- Uninstalling Arx DSM leaves the machines and their disks as they are. Their cards on **Virtual Machines** then say the app is not installed, and installing it again picks them up.

[All apps](README.md) · [Extensions page](../apps.md)
