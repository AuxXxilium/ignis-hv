# 🐳 Docker

Docker runs containers on your Ignis: self-hosted apps such as Home Assistant, any app that comes as a container, and compose projects you already have. It is a package of two parts: **Docker** itself, which brings the built-in **Containers** page to life, and **1-Click**, a tab of that page which installs popular self-hosted apps such as Jellyfin, Immich, Nextcloud and Home Assistant with one click. Until Ignis 26.12.05, 1-Click was a page of its own called **App Station**.

<img alt="Containers › 1-Click: the catalog of self-hosted apps and the apps you installed" src="../../assets/guide/containers-1click.png" width="100%">

## Installing

Install **Docker** from the [Extensions](../apps.md) page. It needs no other app. The package includes:

* **Docker**: Docker Engine with Compose and buildx, in Docker's own release. It is updated on its own when Docker ships a fix, apart from Ignis. It has no page of its own: once installed, the **Containers** page appears, and **Open** on the Extensions page leads there.
* **1-Click**: the **1-Click** tab of the **Containers** page. It has no sidebar entry; old links and bookmarks to App Station open this tab.

One switch turns the whole package on or off, updates and removes it. Docker starts by itself once installed.

Other apps build on Docker: [Game Servers](games.md) requires it, and [NVIDIA GPU](nvidia.md) lets containers use an NVIDIA graphics card.

## First steps

* **To run an app from the list**: open **Containers**, go to the **1-Click** tab, and press **Install** on the app you want under **Apps to install**.
* **To run your own containers or compose projects**: open the **Containers** page. The [Containers](../containers.md) guide explains it in depth: containers, compose projects, images, volumes, networks, logs, updates and pruning.

## 1-Click

The **1-Click** tab shows two lists. The **?** in the page header opens its help.

* **Apps to install**: the catalog, with a search field and a chip per category. It holds Jellyfin, Plex Media Server, Immich, Nextcloud, Paperless-ngx, Home Assistant, Uptime Kuma, Grafana, Audiobookshelf, Navidrome, Calibre-Web, Mealie, FreshRSS, Stirling-PDF, Gitea, Node-RED and IT-Tools.
  * **Install** needs nothing typed. The app gets its usual port (or the next free one) and passwords made once and kept.
  * **Options**, where an app has them, sets its ports (1024 to 65535) and folders before installing. Choose a folder, such as your media or photo library, with **Browse**, on a storage volume or in a network share. 1-Click never deletes a folder you chose. **Use the default** puts a field back.
  * **Website** opens the project's own site.
* **Your apps**: a card per installed app with its state (**Running**, **Partly running**, **Stopped** or **No containers**) and its ports.
  * **Open** opens the app in a new browser tab, on its own port. It shows only while the app runs.
  * **Start** and **Stop** start and stop all of the app's containers.
  * **Update** downloads the newest version and restarts the app with it. Its data, ports, folders and passwords stay.
  * **Options**, on an app with folders, chooses other folders; **Apply** installs the app again with them and keeps the rest. What is in the old folder stays there. Stirling-PDF has one, for automatic processing: put it on a volume or in a share, and its pipeline processes the files you drop into the folders it watches there.
  * **Remove** takes the app away. Its data stays unless you tick **Also delete its data**.
  * A **GPU:** line names the graphics card the app is given: Intel or AMD, or NVIDIA when the NVIDIA GPU app runs. Whether the app uses it (hardware transcoding in Jellyfin or Plex, for example) you switch on in the app's own settings.

Some apps need a first step right after installing: the first sign-in for Grafana, Calibre-Web or Mealie, the administrator account for Nextcloud, the first user for Paperless-ngx. Do it straight away, because a default password is known to everyone.

Each app is a compose project of its own, so its containers also show on the **Containers** and **Compose** tabs. Its data is in **Appliance data › Apps** on the data volume, so a system update leaves it as it is.

## Connecting devices and apps

Each 1-Click app has its own web address on its own port, for example Jellyfin at `http://192.168.1.10:8096` or Home Assistant at `http://192.168.1.10:8123`. **Open** takes you there. The apps have their own accounts, separate from your Ignis users.

## Good to know

* Containers share the host's kernel. They are lighter than virtual machines and less isolated. Use a [virtual machine](../machines.md) for another operating system or real isolation.
* **Docker is not running**: turn the Docker package on under Extensions. **Install** on the 1-Click tab stays greyed out until Docker runs.
* **port … is not free**: another app or service holds that port. Choose another under **Options**. Plex (32400) and Home Assistant (8123) use the host's network and cannot move to another port.
* **Partly running**: one of the app's containers stopped. Press **Start** again and read that container's log on the **Containers** tab.
* The 1-Click apps speak plain HTTP on their own ports. With the firewall on, their ports are open on your home network, and on an adapter facing the internet only if you switch that on for the app under **Network & Firewall › Firewall › Access**. Do not open an app to the internet unless it is ready for that.
* The **Image store** card, behind the gear on the **Containers** page, can move Docker's images, containers and volumes to a storage volume. The new store starts empty: nothing is copied, and the old one stays until you remove it.
* Disabling or uninstalling Docker stops it and leaves everything in place. Images, containers, volumes, compose projects and the 1-Click apps' data are all there again when you enable it, and a system update keeps them too.
* To reach a container under a web address of its own name instead of its port, add a website of the type **Reverse proxy** in [Web Station](web-mail.md).
* To clean up regularly, add the task **Clean up unused images** on the **Schedules** page. It removes images left over by updates, or every image no container uses, and optionally the build cache. Containers, volumes and networks are never touched.

[All apps](README.md) · [Extensions page](../apps.md)
