# 🧩 Apps

Ignis itself runs machines and containers. Everything else (file shares, photos, media, websites, mail, VPN, backups and much more) comes as **apps**, which Ignis calls **extensions**. You install only the ones you need, and each one is updated on its own, apart from Ignis.

The list of all apps, with a page for each, is in [All apps](apps/README.md).

## The All apps page

<img alt="All apps on its Installed tab: the installed apps as icons" src="../assets/guide/extensions.png" width="100%">

**All apps** is at the end of the **Apps** group of the sidebar. It has two tabs:

* **Installed**: your apps as icons. A click opens one, and its menu (right-click) has its actions
* **Discover**: what you can install. It shows each app with what it does and **Install**

The runtimes, which other apps run on, are folded away below, under **Runtimes**. **Search all apps** filters the list. **Refresh** reads it again, and you can install an app from a file, for example one you made yourself (see [extensions](../extensions/README.md)). The **gear** sets how your apps stay up to date (see [Updates of apps](#updates-of-apps)).

## Installing an app

1. On **Discover**, find the app and press **Install**
2. If it requires another app (Game Servers needs **Docker**, Windows Apps the **Display Runtime**), the dialog says so and installs that one with it. What only adds a feature is listed under **Works better with**, and **Why** gives the reasons
3. The app starts by itself once it is installed, and again at every start of Ignis

An app with a page of its own gets an entry in the sidebar, under **Apps**. Its page opens inside Ignis, and its **?** opens the app's own help.

Who sees an app's page in the sidebar follows the permissions of the account; see [Users](users.md#what-each-permission-allows).

### Packages

Apps that belong together come as one package: **Drive & Shares**, **Backup & Sync** (with Cloud Sync), **Web & Mail** (with Mail Server and Webmail), the **Media Runtime** (with what was the Video Compute Runtime) and **Docker** (with 1-Click, a tab of the Containers page). The card lists its parts under **Included**. One switch turns the whole package on or off, updates it and removes it.

## Managing an installed app

The menu of an app on **Installed** has:

| Entry | What it does |
| :-- | :-- |
| **Open** | Opens its page (Docker's leads to the **Containers** page) |
| **Update** | Installs a newer version, when there is one |
| **Start** | Starts an app that is switched on but not running |
| **Restart** | Stops it and starts it again |
| **Log** | What the app wrote: the first place to look when it does not run |
| **Uninstall** | Removes it |

You can also switch an app off and on. Off stops it and keeps everything it holds. Disabling or removing an app that others require says which ones stop working.

## Updates of apps

* Apps are updated on **Settings › Updates**, apart from Ignis. **Update all apps** does them all
* The **gear** has switches to update apps by itself every day, and to update them after a system update
* An app is built for one Ignis system. After a system update, the apps wait until each one that has a newer package has been updated, and then start
* An update that fails puts the previous version back and starts it again

## Good to know

> [!IMPORTANT]
> An app runs with full rights on Ignis: it can do anything Ignis can, including stopping machines and erasing disks. Install only what you trust. Only accounts with the permission for extensions can install and manage them.

* An app's settings and data survive restarts and system updates
* **Web & Mail** needs ports 80 and 443 for your websites. On an Ignis that still has its interface on those ports, it moves the interface to 8080 and 8443, and asks you first. See [Web & Mail](apps/web-mail.md)
* An app that adds firewall ports opens them while it runs. **Network › Protection** lists each app by its name, so you choose whether it is reached from your home network, the internet, both or not at all
* An app page with settings has one save bar: switches and buttons act at once, while a settings view keeps your changes until you press **Save** or **Discard**
* Some apps offer tasks for the **Schedules** page: website and mail backups, WordPress updates, downloads only at night, cameras on and off, game server restarts and more. See [Schedules](system.md#schedules)

---

[Back to the guide](README.md) · [All apps](apps/README.md) · Next: [System](system.md)
