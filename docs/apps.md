# 🧩 Apps and the Extensions page

Ignis itself runs machines and containers. Everything else (file shares, photos, media, websites, mail, VPN, backups and much more) comes as **apps**, which Ignis calls **extensions**. You install only the ones you need, and each one is updated on its own, apart from Ignis.

The list of all apps, with a page for each, is in [All apps](apps/README.md).

## The Extensions page

<img alt="The Extensions page on its Installed tab: Backup & Sync, Drive & Shares and Photos with their buttons" src="../assets/guide/extensions.png" width="100%">

**Extensions** is in the **Host** group of the sidebar. It has three tabs:

* **Available**: what you can install. **Included with this Ignis release** comes with the system; **Available to download** comes from the newest Ignis release that has a build for your system. Each app is a card with its version, what it does, what it requires and **Install**
* **Installed**: a card for each app you have, with its state (**running**, **not running**, **disabled**)
* **Updates**: newer versions of your apps. **Update** updates one, **Update all** every one. While there are updates, their number is on the tab

**Refresh** in the page header reads the lists again. **Search extensions** filters them. **Install an extension from a file** uploads a package from your computer, for example one you made yourself (see [extensions](../extensions/README.md)). The **gear** sets how your apps stay up to date (see [Updates of apps](#updates-of-apps)).

## Installing an app

1. On **Available**, find the app and press **Install**
2. If it requires another app (Game Servers needs **Docker**, Windows Apps the **Display Runtime**), the dialog says so and installs that one with it. What only adds a feature is listed under **Works better with**, and **Why** gives the reasons
3. The app starts by itself once it is installed, and again at every start of Ignis

An app with a page of its own gets an entry in the sidebar, in its group: **Files**, **Media**, **Web & Mail**, **Network**, **Apps**, **Runtimes** or **Misc**. These groups sit right under the machines. Its page opens inside Ignis, and its **?** opens the app's own help.

Who sees an app's page in the sidebar follows the permissions of the account; see [Users](users.md#what-each-permission-allows).

### Packages

Apps that belong together come as one package: **Drive & Shares**, **Backup & Sync** (with Cloud Sync), **Web & Mail** (with Mail Server and Webmail), the **Media Runtime** (with what was the Video Compute Runtime) and **Docker** (with 1-Click, a tab of the Containers page). The card lists its parts under **Included**. One switch turns the whole package on or off, updates it and removes it.

## Managing an installed app

Each card on **Installed** has:

| Button | What it does |
| :-- | :-- |
| **Open** | Opens its page (Docker's leads to the **Containers** page) |
| **Log** | What the app wrote to its log: the first place to look when it does not run |
| **Restart** | Stops it and starts it again |
| The switch | Off stops it and leaves it out of the next start, keeping everything it holds. On starts it now and at every start |
| **Start** | Shown when an app that is switched on has ended by itself: starts it again |
| **Uninstall** | Removes it |

The state on the card is asked fresh every time the list is shown, so an app that stopped by itself shows as **not running**. Disabling or removing an app that others require says which ones stop working.

## Updates of apps

* Apps are updated on the **Updates** tab, independently of Ignis
* The **gear** of the Extensions page has two switches: **Update extensions automatically** updates every app with a newer package once a day, by itself, and restarts the ones that run. **Update the extensions after a system update** does it right after a system update has been kept. The result appears under the bell
* An app is built for one Ignis system. After a system update, the apps wait until each one that has a newer package has been updated, and then start. With the second switch off, the apps start as they are, and the ones that no longer fit are listed under **Updates**
* An update that fails puts the previous version back and starts it again, and keeps the app on or off as it was

## Good to know

> [!IMPORTANT]
> An app runs with full rights on Ignis: it can do anything Ignis can, including stopping machines and erasing disks. Install only what you trust. Only accounts with the permission for extensions can install and manage them.

* An app's settings and data survive restarts and system updates
* **Web & Mail** needs ports 80 and 443 for your websites. On an Ignis that still has its interface on those ports, it moves the interface to 8080 and 8443, and asks you first. See [Web & Mail](apps/web-mail.md)
* An app that adds firewall ports opens them while it runs. **Network & Firewall › Firewall › Access** lists each app by its name, so you choose whether it is reached from your home network, the internet, both or not at all
* An app page with settings has one save bar: switches and buttons act at once, while a settings view keeps your changes until you press **Save** or **Discard**
* Some apps offer tasks for the **Schedules** page: website and mail backups, WordPress updates, downloads only at night, cameras on and off, game server restarts and more. See [System › Schedules](system.md#schedules)

---

[Back to the guide](README.md) · [All apps](apps/README.md) · Next: [System](system.md)
