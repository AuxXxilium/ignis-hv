# 🎮 Game Servers

Game Servers runs dedicated servers for multiplayer games on your Ignis: Minecraft (Java and Bedrock, with Paper, Fabric, Forge and modpacks), Factorio, Valheim and the games LinuxGSM supports, 149 in the catalog. Each server has a live console, players, settings, files, mods, backups and timetables. A Minecraft world for your children and their friends, or a server for your gaming group, keeps running when nobody's PC is on.

<p><img alt="Game Servers: four servers with players and usage" src="../../assets/screenshots/apps/games.png" width="49%"> <img alt="Game Servers: a Minecraft server's add-ons from Modrinth" src="../../assets/screenshots/apps/games-addons.png" width="49%"></p>

## Installing

Install **Game Servers** from the [All apps](../apps.md) page. It requires [Docker](docker.md), because every server runs as a container; the **All apps** page installs Docker with it.

Setting up a server downloads the game, so Ignis needs internet access. Game servers can use a lot of memory: the wizard suggests a memory limit for each game.

## First steps

1. Open **Game Servers** and press the **+** button in the page header (**New server**).
2. **1 Game**: pick a game. **Featured** shows the common ones, **All** and the categories the rest, and the search field looks through names, categories and sources.
3. **2 Settings**: the server's name, its **Version** where the game has several, and the game's own settings (server name, password, world, mods and so on).
4. **3 Resources and ports**: **Memory limit (MB)** and **CPUs** (0 means no limit), how many backups to keep, **Start with the appliance**, the ports, **Where its files go**, and **Start it once it is made**. A port already in use is named in red; **Ports free** means none clashes.
5. Press **Create server**. Ignis downloads the game (once per game) and sets the server up.

## What you find on its page

The **?** on the page opens its help. Right-click a card or a row (or press and hold it on a touch screen) for its actions.

The page opens on a card per server: its state, players online, CPU and memory, its ports, and buttons to start, stop, restart and open the **Console**. Click a card to open that server. **All servers** leads back.

A server's header has start or stop, **Restart**, **Update**, **Back up** and **Delete**, with players, CPU, memory, uptime and ports under it. Its tabs:

* **Console**: the server's log, live. For games whose console takes commands, type one and press **Send** or Enter. **Follow the log** keeps the newest line in view.
* **Settings**: the same form as the wizard. **Save** keeps the values, and the server is remade when a change needs it. The buttons under the form open the game's main config files.
* **Config**: every config file of the server, in an editor with **Save** or **Save and restart**.
* **Add-ons**: what the game supports. Mods and plugins from **Modrinth**, **Thunderstore** or the Factorio mod portal (search, **Install**, then **Turn off**, **Update** or remove, or **Update all**); **SourceMod** or **CounterStrikeSharp** plugins by **Upload**; Steam Workshop items by link or ID. Changes take effect at the server's next start.
* **Files**: the server's folders. **Upload** (or drop files on the list), **New folder**, **Edit**, **Download**, **Rename** and **Delete**.
* **Backups**: **Back up now**, and **Restore**, which can keep the current state as a backup first. **Update** backs the server up before it changes anything.
* **Schedules**: **Add task** restarts, backs up, updates, starts or stops the server, or runs a console command, at a time of day or every so many minutes, optionally warning the players first.
* **Activity**: what ran, when, with what result and who started it.

**Restart** and **Update** always ask first, and **Stop** asks while players are online. For games with a console, you can warn the players a few minutes ahead.

The **Schedules** page also offers tasks to restart, back up or update a server.

## Connecting devices and apps

Players connect from their game to your Ignis's address and the server's port, shown on its card. Inside your network, a Minecraft: Java Edition server is at `192.168.1.10:25565`, for example.

For friends outside your home, forward the server's ports on your router (`192.168.1.1`) to `192.168.1.10`. They then connect to your public address, for example `203.0.113.7:25565`. Ignis's firewall opens the ports of running servers by itself and closes them when the servers stop.

## Good to know

* Minecraft keeps running during a backup. Games that cannot be copied while running are stopped for it and started again.
* Creating a Minecraft server accepts the Minecraft EULA.
* **No Docker** in the header: install and turn on [Docker](docker.md) on the **All apps** page.
* A server that stays **Not set up**, or a job that **Failed**: open the server; the box above its tabs shows what went wrong.
* A game that sets its ports in its own config file: add them under **Ports** with **Add a port**, so the firewall opens them.
* An account that may not manage services sees only the **Console** and **Activity** tabs.
* For LinuxGSM games, the **Settings** form rewrites `common.cfg` at every save. Put your own values in the instance file beside it instead.
* Old backups are removed by the limits in **Settings**; the newest always stays.
* **Delete** asks whether to remove **The server only** (its files and backups stay) or **The server and its files**, which cannot be undone. Uninstalling Game Servers stops the servers but keeps their settings, worlds and backups; installing it again brings them back.

[All apps](README.md) · [Installing apps](../apps.md)
