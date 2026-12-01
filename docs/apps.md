# 🧩 Apps and the Extensions page

Ignis itself runs machines and containers. Everything else (file shares, photos, media, websites, mail, VPN, backups and much more) comes as **apps**, which Ignis calls **extensions**. You install only the ones you need, and each one is updated on its own, apart from Ignis.

The list of all apps, with a page for each, is in [All apps](apps/README.md).

## The Extensions page

<img alt="The Extensions page on its Installed tab: Backup & Sync, Drive & Shares and Photos with their buttons" src="../assets/guide/extensions.png" width="100%">

**Extensions** is in the **Host** group of the sidebar. It has three tabs:

* **Available**: what you can install. **Included with this Ignis release** comes with the system; **Available to download** comes from the newest Ignis release that has a build for your system. Each app is a card with its version, what it does, what it requires and **Install**
* **Installed**: a card for each app you have, with its state (**running**, **not running**, **disabled**)
* **Updates**: newer versions of your apps. **Update** updates one, **Update all** every one. While there are updates, their number is on the tab

**Refresh** in the page header reads the lists again. **Search extensions** filters them. **Install an extension from a file** uploads a package from your computer, for example one you made yourself (see [extensions](../extensions/README.md)).

## Installing an app

1. On **Available**, find the app and press **Install**
2. If it requires another app (Game Servers needs **Docker**, Windows Apps the **Graphics Runtime**), the dialog says so and installs that one with it. What only adds a feature is listed under **Works better with**, and **Why** gives the reasons
3. The app starts by itself once it is installed, and again at every start of Ignis

An app with a page of its own gets an entry in the sidebar, in its group: **Files**, **Media**, **Web & Mail**, **Network**, **Apps**, **Runtimes** or **Misc**. These groups sit right under the machines. Its page opens inside Ignis, and its **?** opens the app's own help.

Who sees an app's page in the sidebar follows the permissions of the account; see [Users](users.md#what-each-permission-allows).

### Packages

Apps that belong together come as one package: **Drive & Shares**, **Backup & Sync** (with Cloud Sync), **Web & Mail** (with Mail Server and Webmail), the **Graphics Runtime** (with the Video Compute Runtime) and **Docker** (with App Station). The card lists its parts under **Included**. One switch turns the whole package on or off, updates it and removes it.

## Managing an installed app

Each card on **Installed** has:

| Button | What it does |
| :-- | :-- |
| **Open** | Opens its page (Docker's leads to the **Containers** page) |
| **Log** | What the app wrote to its log: the first place to look when it does not run |
| **Stop** / **Start** | Stops it until the next start of Ignis; it stays enabled |
| **Restart** | Stops it and starts it again |
| **Disable** / **Enable** | **Disable** stops it and leaves it off at the next start, keeping everything it holds. **Enable** starts it again |
| **Uninstall** | Removes it |

The state on the card is asked fresh every time the list is shown, so an app that stopped by itself shows as **not running**. Disabling or removing an app that others require says which ones stop working.

## Updates of apps

* Apps are updated on the **Updates** tab, independently of Ignis
* An app is built for one Ignis system. After a system update, the apps wait until each one that has a newer package has been updated, and then start. With **Update the extensions after a system update** switched on (on **System › Update**) this happens by itself, and the result appears under the bell. Switched off, the apps start as they are, and the ones that no longer fit are listed under **Updates**
* An update that fails puts the previous version back, and keeps the app on or off as it was

## Good to know

> [!IMPORTANT]
> An app runs with full rights on Ignis: it can do anything Ignis can, including stopping machines and erasing disks. Install only what you trust. Only accounts with the permission for extensions can install and manage them.

* An app's settings and data survive restarts and system updates
* **Web & Mail** needs ports 80 and 443 for your websites. On an Ignis that still has its interface on those ports, it moves the interface to 8080 and 8443, and asks you first. See [Web & Mail](apps/web-mail.md)
* An app that adds firewall ports opens them while it runs; they are listed on **Network & Firewall › Access** under **Open for extensions**
* Some apps offer tasks for the **Schedules** page: website and mail backups, WordPress updates, downloads only at night, cameras on and off, game server restarts and more. See [System › Schedules](system.md#schedules)

---

[Back to the guide](README.md) · [All apps](apps/README.md) · Next: [System](system.md)
