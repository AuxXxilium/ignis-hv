# 🚫 AdGuard Home

AdGuard Home blocks ads, trackers and other unwanted sites for every device on your network, smart TVs included. It does this by being your network's DNS server: when a device asks for a blocked domain, it gets no answer that leads anywhere. It runs right on Ignis, and you control it from its page.

<img alt="AdGuard Home: a day of queries, the most asked and blocked domains and the busiest clients" src="../../assets/screenshots/apps/adguard.png" width="100%">

## Installing

Install **AdGuard Home** from the [All apps](../apps.md) page. It needs no other app. Its page is for accounts allowed to start and stop host services.

AdGuard Home answers DNS on port 53. If another DNS server on Ignis already uses that port, it cannot start there (see [Good to know](#good-to-know)).

## First steps

1. Open **AdGuard Home**. The **Overview** tab shows **DNS server for your router or devices:** with the address to use, for example `192.168.1.10`.
2. On your router (`192.168.1.1`), set that address as the DNS server its DHCP hands out. Every device then uses AdGuard Home the next time it gets its address.
3. Or set the address as DNS server on a single device only, to try it first.
4. Open the **Query log** after a few minutes: you see the lookups of your devices, and which ones were blocked.

## What you find on its page

The **?** on the page opens its help. Right-click a row, a tile or a box (or press and hold it on a touch screen) for its actions.

* **Overview**
  * **Protection**: **Turn off** stops blocking until you turn it on again (lookups are still answered). **Pause protection** does the same for 1 min, 10 min or 1 h, and then protection comes back by itself; **Resume** ends the pause at once.
  * **Last 24 hours**: queries, how many were blocked, the blocked share and the average answer time. **Reset statistics** empties them.
  * **Most asked for**, **Most blocked** and **Most active clients**: the top ten of each.
* **Query log**: the last 200 lookups, newest first, with time, client, domain, type and result. Search by domain or client, filter by **Everything**, **Blocked**, **Allowed**, **Allowed by a rule** or **Rewritten**, and press **Refresh**. Each row has **Allow** or **Block**, which adds a rule for that domain. **Clear the log** deletes the whole log.
* **Block lists**: the lists in use, with their rule count and when each was last downloaded. Tick **On** to turn a list on or off, **Remove** to delete it, **Check for updates** to download newer versions now. Under **Add a list**, **Popular lists…** fills in a well-known list; **Add** uses it at once.
* **Custom rules**: your own rules, one per line. `||example.com^` blocks a domain and everything under it, `@@||example.com^` allows it even when a list blocks it, and a line starting with `!` is a comment. Press **Save rules**.
* **Rewrites**: a fixed answer for a name, for example `nas.home.lan` answered with `192.168.1.10`, or `*.example.lan` for every name below it. Handy for your own devices and machines by name.

**Settings** (the gear beside the **?**):

* **Upstream DNS servers**: where AdGuard Home asks for everything it does not block, one per line: a plain address (`9.9.9.9`), DNS over HTTPS (`https://…/dns-query`) or DNS over TLS (`tls://…`). A new install uses Cloudflare over HTTPS.
* **Network adapters**: AdGuard Home answers DNS only on the network cards you tick, and always for Ignis itself. A card that Web Station's DNS server uses shows **used by …**; **Give to AdGuard Home** takes it over. Press **Save**.
* **Send all DNS through AdGuard Home**: devices on the ticked networks that ask another DNS server, such as 8.8.8.8, get AdGuard Home's answer anyway, so a device with its own DNS setting is filtered too. **Also block DNS over TLS** refuses port 853, so devices fall back to plain DNS. Both work on networks Ignis is the router of, are off to begin with, and stop when AdGuard Home stops. DNS over HTTPS inside a browser cannot be caught this way: switch it off in the browser.
* **AdGuard's own interface**: its **Port** (3000 to begin with) and **Reachable from the network**, off on a new install. **Save** applies both and restarts AdGuard Home. The sign-in for that interface is shown here, with **Show** and **Change password**.
* **AdGuard Home program**: the version running, and whether it came with the package or was updated here. **Look for a new version** checks AdGuard's releases every week (the default), every day, or only when you press **Check now**. A new version is downloaded, checked against the checksums AdGuard publishes, and started with your settings kept; if it does not answer within a minute, the version before comes back.

**Open AdGuard Home ↗** in the page header opens AdGuard's own interface for everything else. It is shown while that interface is **Reachable from the network**.

On the **Schedules** page, AdGuard Home offers two tasks: **Protection on or off**, and **Block or allow services**, for example games and social media during homework time.

## Connecting devices and apps

* **Whole network**: set Ignis's address as the DNS server in your router's DHCP settings. Make sure the router hands out only this address, or devices may go around it.
* **One device**: set `192.168.1.10` as the DNS server in the device's network settings.
* With the firewall, port 53 (UDP and TCP) is open only on the network cards you ticked.

## Good to know

* While AdGuard Home is stopped, devices that use only it cannot look up any name, also while Ignis restarts.
* A device whose ads are not blocked is not asking AdGuard Home. Check its DNS server and look for it in the **Query log**. A browser with its own secure DNS switched on goes around any DNS server on your network.
* **port 53 is in use by dnsmasq**: turn dnsmasq off under **Settings › Services**, then enable AdGuard Home again. If another program answers DNS on a network card, untick that card under **Network adapters**.
* AdGuard Home and Web Station's DNS server can run side by side, each on its own network card. On the cards AdGuard Home keeps, lookups for your Web Station domains are passed on to Web Station.
* While AdGuard Home is not running, the page shows only **Network adapters**, **AdGuard's own interface** and **AdGuard Home program**, because a taken port or card is the usual reason it does not start.
* AdGuard's own interface reaches more than this page and speaks plain HTTP unless you switch encryption on in its own settings. Leave **Reachable from the network** off if you do not use it, and never open its port to the internet.
* Updates keep the settings, query log, statistics and block lists. **Uninstall** on the **All apps** page deletes all of it.

[All apps](README.md) · [Installing apps](../apps.md)
