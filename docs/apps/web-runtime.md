# 🌐 Web Runtime

Chromium, installed once for the apps that show web pages: the [Web Browser](browser.md) and the [Local Desktop](local-desktop.md) on a monitor at the box. It brings the libraries and fonts Chromium needs. It has no page of its own.

## Installing

You do not need to add it yourself. It is installed with the apps that need it, from the [Extensions](../apps.md) page, where it is listed in the **Runtimes** group.

- It requires the [Display Runtime](display-runtime.md), whose graphics libraries and fonts it shares. The Extensions page installs it too.
- A Web Browser installed before Ignis 26.12.05 brings the Web Runtime with its next update.

## Good to know

- One Chromium serves both apps, so the Local Desktop does not need the Web Browser app.
- Chromium's own menus and error pages are in your language. The Web Runtime keeps only the languages Ignis speaks, which makes it smaller.
- A newer Chromium arrives as an update of the Web Runtime on the Extensions page.
- While it is off or removed, the Web Browser and the Local Desktop cannot start.
- It holds no data of yours. The browser's profile and downloads belong to the Web Browser app.

[All apps](README.md) · [Extensions page](../apps.md)
