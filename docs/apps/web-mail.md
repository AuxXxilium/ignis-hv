# ✉️ Web & Mail

Web & Mail is one package with three parts. **Web Station** hosts your websites and subdomains with PHP, databases, WordPress and phpMyAdmin, each with its own certificate, and runs a DNS server for your domains. **Mail Server** is email for your own domain with a spam filter. **Webmail** reads that mail, and other mailboxes, in the browser.

<img alt="Web Station: websites with their subdomains, PHP versions and certificates" src="../../assets/screenshots/apps/web.png" width="100%">

## Installing

Install **Web & Mail** from the [Extensions](../apps.md) page. One switch turns the whole package on or off, updates it and removes it. Its three parts appear as tabs at the top of its page: **Web Station**, **Mail Server** and **Webmail**.

- **Requires:** the [Media Runtime](media-runtime.md), for PHP's international text support and the mail server's spam filter. It is installed with the package.
- **Works better with:** [Calendar & Contacts](calendar-contacts.md), so mailboxes have an address book in Webmail.

### Ports 80 and 443

Websites need ports 80 and 443. An Ignis installed since November 2026 already has its own interface on ports 8080 and 8443, so they are free. On an older Ignis the interface still answers on 80 and 443, and the header says **Waiting for ports**. The **Ports 80 and 443** card then offers **Move the interface** (to 8080 and 8443 unless you pick others). Your browser goes to the new address and confirms from there; a move that is not confirmed is undone after 2½ minutes. After that, open Ignis at, for example, `https://192.168.1.10:8443`.

### What you need from outside

- **A domain** of your own, for example `example.com`, with DNS records pointing at your public IP address.
- **Port forwards on your router**: 80 and 443 for websites and certificates; 25, 465, 587 and 993 for mail.
- For mail: many home internet lines block outgoing port 25. Mail Server can then send through your provider's relay (see below).

## Web Station

### First steps

1. Open **Web Station** and press **+** (**Add website**). Give it a **Name**, a **Type** (**Static pages**, **PHP** or **Reverse proxy**) and its **Domain names**, for example `example.com www.example.com`.
2. Under **HTTPS**, tick **A Let's Encrypt certificate for every name**. The certificate arrives once the names point at your box and port 80 reaches it from the internet.
3. Or press **Install WordPress** to get, in one go, a PHP website with HTTPS, its database and the newest WordPress.

### The tabs

- **Websites**: each website is a box with its buttons: **Open site**, **Files**, **Databases** and **PHP settings**, **Request certificate** or **Renew certificate**, **Logs**, **Back up now**, **Add subdomain**, **Edit**, **Turn off** and **Delete**. A WordPress website also has **WordPress dashboard** and **Update WordPress**. **Scheduled tasks** on a website runs a command or fetches an address on a schedule. Below the websites, **Containers under a path** lists the containers the **Containers** page serves under a path of your box's address; **Open Containers** goes there to change them.
- **Databases**: MariaDB databases and users. **Create** makes a database and a user of the same name; the password is shown only once. Each database has **Browse**, **Export and import**, **New password** and **Delete**. **Install phpMyAdmin** adds phpMyAdmin as a website of its own.
- **PHP**: the three included PHP versions, the **Default PHP version** and limits for every PHP website. Each website can choose its own version under **Edit**.
- **Web server**: compression, HTTP/2 and timeouts.
- **Mail**: your websites' domains and whether each has mail. **Add mail for this domain** hands the domain to Mail Server.
- **DNS**: Web Station's own DNS server (see below).
- **Logs**: Web Station's logs, or a website's **Visits**, **Errors** and **PHP errors**.

The settings behind the gear hold the **Webspace root** (where websites and databases are kept), **Let's Encrypt** (an email for expiry notices), the interface's ports, and the switches for **Python apps** and **Node.js apps**.

### Kinds of websites

- **Static pages** and **PHP**: the website's folder is Web Station's own folder or a folder in a network share, so you can edit the files from your computer or in Drive. Each PHP website runs on its own account and can open only its own files.
- **Reverse proxy**: passes a domain on to a container, a virtual machine or another device, for example **Forward to** `http://192.168.1.20:8123` for Home Assistant, with HTTPS in front. This is also the way to give a container a web address of its own name.
- **Python** and **Node.js** apps: switch them on in the settings first. Web Station starts your app, restarts it if it stops, and puts HTTPS in front of it.

### DNS server

<img alt="Web Station's DNS server answering on one network card, with two zones" src="../../assets/screenshots/apps/dns.png" width="100%">

On the **DNS** tab, tick **Run the DNS server for this appliance's domains** and choose the network cards under **Answers on**. The server answers only for your own domains and resolves nothing else. Zones for your websites' and mail domains are made by themselves and kept up to date; **Edit** on a zone shows what to give your domain registrar and lets you add records of your own. A zone matters only once your registrar names this server as the domain's name server.

Web Station's DNS server and [AdGuard Home](adguard.md) can run side by side, each on its own network card: for example the DNS server on the card that faces the internet, and AdGuard Home on your home network's. **Give to Web Station DNS** hands a card over from AdGuard Home. The DNS server's network cards are chosen here, not with the adapter chips under **Network & Firewall**.

## Mail Server

<img alt="Mail Server: today's mail, its services and certificates" src="../../assets/screenshots/apps/mail.png" width="100%">

### First steps

1. Open the **Mail Server** tab, go to **Domains**, enter your domain (for example `example.com`) and press **Add domain**.
2. The DNS dialog lists every record the domain needs (MX, SPF, DKIM, DMARC and more), with the **Value to set** and what DNS shows **Found now**. Set each record at your domain registrar (or let Web Station's DNS server publish them) and press **Check again** until every line has a ✓.
3. On **Mailboxes**, press **Add mailbox**: an address such as `alex@example.com`, a name, a password of at least 10 characters (**Generate** makes one) and a quota.
4. In the settings behind the gear, press **Test outgoing port 25**. If it is blocked, turn on **Send outgoing mail through a relay** with your provider's server, port, user and password.

Until there is a domain, nothing runs and the header says **No domain**.

### The tabs

- **Overview**: today's mail received, sent, refused and deferred, the spam caught, the services with **Restart**, and the **Certificates** of your mail names.
- **Domains**: your domains, their DNS check, and **New DKIM key**. **Edit** on a domain sets a catch-all address and the automatic setup for mail apps.
- **Mailboxes**: each with its own password, an **Enabled** switch, **Forward to (one address a line)** and **Download mail**.
- **Aliases**: addresses without a mailbox, such as `info@example.com`, delivered to up to 50 other addresses.
- **Spam**: when a message goes to Junk (**File as Junk from score**) or is refused, how many mails an hour one account may send, and lists of addresses to **Always let through** or **Always refuse**. Moving a message into or out of Junk teaches the filter.
- **Queue**: mail **Waiting to be delivered**, with **Hold**, **Release**, **Delete** and **Try all now**.
- **Logs**: the last lines of each mail program, filtered by any text.

The settings behind the gear hold **The server's name (MX)**, the **Public IP address**, the largest message, the relay, **Use for the appliance's own email** (sends Ignis's own emails through this server) and **Mail storage**.

A mailbox is not an Ignis user: its password opens that mailbox and nothing else.

### Connecting mail apps

Use the whole address as the user name, for example `alex@example.com`:

| | Server | Port | Encryption |
|---|---|---|---|
| Incoming (IMAP) | `mail.example.com` | 993 | SSL/TLS |
| Outgoing (SMTP) | `mail.example.com` | 465 or 587 | SSL/TLS or STARTTLS |

Use your own mail server name in place of `mail.example.com`. IMAP on port 143 and POP3 on port 995 can be switched on in the settings. With **Automatic setup for mail apps (Thunderbird, Outlook)** on a domain, these apps set themselves up from the address and password alone.

## Webmail

<img alt="Webmail: its addresses and the mail servers it reads" src="../../assets/screenshots/apps/webmail.png" width="100%">

Webmail is Roundcube in the Ignis look. It signs in to the Mail Server's mailboxes, to other mail servers you list (your provider's or your company's), and, if you allow it, to each user's other mailboxes.

### First steps

1. Point a name such as `webmail.example.com` at your box in DNS.
2. Open the **Webmail** tab, enter the name under **Addresses** and press **+** (**Add address**). Its certificate is requested at once and can take a minute or two.
3. Open `https://webmail.example.com` and sign in with a mailbox's address and password.

### What you find on its page

- **Addresses**: the names Webmail opens at, each with its certificate, **Open** and **Remove**.
- **Mail servers**: **This server** (the Mail Server), and other servers that appear on Webmail's login page under a **Name on the login page**, with their **Reading (IMAP)** and **Sending (SMTP)** settings.
- **Users' other mailboxes**: **Let users add their other mailboxes in webmail and switch between them**, either **Only mailboxes on this server and on the servers above** or **Also mailboxes on any other mail server on the internet**.

With Calendar & Contacts installed, mailboxes have their address books in Webmail. With the Mail Server, users can manage their mail filters there.

Each part's page has its own **?** button that explains every part in more detail.

## Good to know

- Let's Encrypt certificates need every name to point at your box in DNS, and port 80 to reach it from the internet. They renew 30 days before they expire.
- Turn on HSTS only once HTTPS works for every name: browsers then refuse plain HTTP to that website for a year.
- Mail sent from here lands in spam elsewhere? Set every record marked ✗ in the domain's DNS check, especially SPF, DKIM, DMARC and the PTR. The PTR is set by your internet provider, not in your domain's DNS.
- Databases are reachable only from the websites on the box (host `localhost`), never over the network.
- Settings views keep your changes until you press **Save** or **Discard** in the bar at the bottom; switches and buttons act at once.
- The firewall opens 80 and 443 while websites are served, the mail ports while Mail Server runs, and port 53 only on the network cards the DNS server answers on. Repeated wrong passwords at mail logins, WordPress logins and password-protected websites can get an address banned.
- Webmail signs users out after 30 minutes without use, and allows three sign-in attempts a minute.
- On the **Schedules** page, the package offers **Dump the databases**, **Back up a website** (its files and databases as one `.tar.gz` into a folder you choose), **Update WordPress** and **Back up the mailboxes**. **Back up now** on a website does the same at once.
- **Uninstall** keeps your websites, databases, certificates, mail and Webmail's user settings, so installing again finds everything. The interface stays on the ports it was moved to: use **Back to 80 and 443** in Web Station's settings first if you want it back there.

[All apps](README.md) · [Extensions page](../apps.md)
