# Release notes

What each Ignis release brings, the newest first.

## 27.01.02

*2027-01-02*

- **Important for RAID: a restart while a RAID was still syncing could, in rare cases, take a drive out of it;** a RAID 5 or 6 could then fail to start. Ignis now stops the sync first and continues it after the start. If a RAID stands still although all its drives are there, Storage offers to start it again.
- **The names of your home network stay at home.** Devices can be reached as `name.lan`, and lookups of their names and private addresses no longer go to your provider or public DNS servers, with and without AdGuard Home. The ending can be changed under Network > Router & DHCP.
- **User data: a place for your own files on the drive Ignis runs on.** With a single drive you can now make shares there. A part always stays free for Ignis, and the free space you see already leaves it out. New installations with one drive have it from the start, others find it under Storage.
- **DNS for virtual machines and containers.** Each private network can use the servers of this appliance, AdGuard Home or your own. On bridged networks it works where Ignis hands out the addresses.
- **A choice of two kernels.** Settings > Kernel & memory offers the newer Linux 7.3 beside the standard one. It is tried for one start and kept only when network, data and the interface are fine; otherwise the standard one starts again by itself. Both are built for more speed.
- **AdGuard Home: custom rules are a simple list** of addresses, allowed or blocked, with search and tidying up. Devices appear there by the names you gave them in Ignis.
- **Network: a clearer map.** Each network is a card with its devices as tiles, and a network without a name is simply the "Home network". Remote access is now called "VPN & DynDNS".
- **Encrypting a large drive starts right away.** The restart before it read the whole drive first, which could take hours.
- **Dialogs on the apps' pages take clicks again,** and scroll bars have the look of the interface again in Chrome and Edge.
- **Your machine's name in the browser tab.** Once you have given Ignis a host name of your own, the tab shows it instead of "Ignis HV", so several machines are easy to tell apart. The sign-in page does not show it.
- **Fewer false alarms:** a container download, an export or a speed test that finishes while the page is asking is no longer shown as broken off, and an Intel graphics unit with little to do shows its clock instead of standby.
- **Drive & Shares (updated on the same day): files on a remote server.** "Download as zip" and "Convert new files here" are no longer offered there; they did not work. Single files download as before. If you updated earlier, get the new version under All apps.
- **Calmer cards:** the coloured corners are gone. Only what needs attention has a gentle tint and a dot beside its name.
- **Overview: the window no longer freezes while you change its size.** At a few sizes the drawing of the mainboard went back and forth without end, and the browser tab stood still.
- **Pages stay where you are reading.** When new figures came in, Network > Overview could go back to its top. Only what changed is drawn again now, and a page that goes to its top by itself is put back, in the apps too.
- **Network and firewall: everything on the page is kept current.** The firewall's state, the adapters, WiFi, Blocked and unusual traffic stayed as they were when the page was opened. One reading that fails no longer empties the map.
- **Security: Backup & Sync and rights on folders.** A folder put back from a backup older than its rights was open again as it was on that day. Now the rights of today hold.
- **Web Station: WordPress is safer and faster.** A PHP file that got into the uploads through a hole in a plugin no longer runs. Pictures, fonts, styles and scripts stay in the visitor's browser for a while, so the next page opens faster.
- **Benchmark 2.1: what the kernel gets through, and honest storage figures.** Storage is measured past every cache, with 4K accesses and the time the slowest 1% take; older storage results do not compare. The new kernel test leaves the disks out. CPU and GPU scores stay comparable. Results you publish go to nDesk and the public score list. The processor's clock is measured, so it is right on every processor.
- **Background work leaves the fast cores to you.** On processors with performance and efficiency cores, backups and Ignis's own background services run on the efficiency cores from the start. What you have chosen yourself stays as it is.

## 26.12.31

*2026-12-31*

**With this release Ignis moves from alpha to beta.** Everything planned for the first stage is in: storage, network and router, virtual machines and containers, apps and backup. Things can still go wrong, so keep a backup of what matters to you, and tell us what you find.

- **Drive & Shares: rights for single folders inside a share.** They are the same over Files, the network, SFTP and FTP, and in the media apps. The rights dialog of a folder shows who may do what.
- Security: a folder downloaded as a zip, also through a public link, no longer brings along what a link inside it points to elsewhere.

## 26.12.30.1

*2026-12-30*

- **Security: please update Ignis and its extensions.** A file with a specially made name could make Files, share links, Photos, Video, Audio, Documents and Game Servers send another file of the device.
- **Ignis speaks Turkish (Türkçe)**, the interface, all extensions, the recovery screens and the Ignis app. English fills in whatever is missing. Corrections are welcome.
- **Link, Hosts:** every linked device shows its readings, and the gear chooses which.
- Arc Control's Fleet shows more values of an Ignis host.
- **Storage: a RAID from another system that is not running is protected, whatever its kind.** Its drives are no longer offered as free, and erasing one asks for the name of the volume.
- **Local Desktop: set resolution, refresh rate, orientation and size for each monitor**, at the box with a right-click and Screen, or from any other device.
- Local Desktop: several monitors side by side, each with its own desktop, or the same picture on all. Every monitor has a number and can show it large on its own screen.
- Local Desktop: a screen change goes back by itself after 15 seconds unless you keep it. Ctrl+Alt+Backspace puts every monitor back to automatic.
- Local Desktop: touch and pen turn with the picture.
- Local Desktop: the box's own screen opens in the desktop layout again.
- **iPhone and iPad: a long press opens the menu** of a file, a machine, an app and every other row, without marking the text under your finger.
- **Overview: choosing a picture of your own works again.** Larger pictures never arrived before.
- Overview: beside a picture of your own, the boxes with the hardware are in even rows.
- **Web Station: wildcard certificates with an external DNS.** Ignis now looks at the public name servers of your domain, not at the DNS of your own network, and says what it waits for. Records to copy, "Check now" and "Try again" help when you enter them by hand. With one lasting record they renew by themselves.
- Unusual traffic: with "Look at all traffic", a connection a device keeps open to a new place is listed after half an hour instead of an hour, also on ports 8080 and 8443.
- Benchmark: the shared result no longer has a "Loader" line. "OS" names Ignis and its version.
- **AI: other apps now reach your AI over HTTPS**, with the certificate of your Ignis. If you already have tokens, HTTP stays on until you turn it off under Other apps.

## 26.12.30

*2026-12-30*

**Security**

- **A deleted or disabled account is out at once.** Until now somebody who was signed in while their account was deleted could have the rights of an administrator for about a second. An account disabled between password and code could still sign in.
- **A new account with an old name inherits nothing.** Apps that signed in with the deleted account are refused.
- Open file shares of a disabled or deleted account are closed.
- The Ignis app may ask you to sign in once more after this update.

**Loading times**

- **Every app answers sooner.** The check in front of each app takes a tenth of the time (196 → 20 ms). Network, Git, Web Station, AdGuard Home, VPN, Downloads, Video, Documents, SAN Manager and SNMP show their content up to half a second sooner.
- The process list in the Monitor appears sooner and uses less of the processor.

**Look**

- Buttons such as Details, Check now and Statistics are symbols, with their name when you point at them.
- The most important readings of a page stand as tiles with a small picture. The rings at the top are smaller.
- The cards for drives, volumes and network ports show with one coloured corner how all of them are. Only the one with a fault is marked inside.
- Monitor: arrows show what is read and written, received and sent.
- Overview: a volume with many drives shows four of them and the number of the rest.

**Smaller fixes**

- A few transfer errors at a network port since the start are ordinary and no longer cause a warning.
- The list of installed apps is kept when the settings could not be read for a moment.
- **Storage:** a RAID 6 from another system that is not running is recognised, plain or encrypted, and its drives are not offered as free.
- Storage says whether such a RAID is encrypted or not. Encrypted ones are recognised with every layout.
- A broken connection while a page loads no longer shows an error message about the desktop.

## 26.12.29

*2026-12-29*

**Your data**

- **A volume in use can no longer be opened a second time.** If a failed drive had been taken out of a RAID5, RAID6 or RAID10 with ext4 or btrfs, the Assistant could take the running volume for a closed one and open it again as "<name>-2". Files written afterwards could be lost. This was possible in 26.12.28 to 26.12.28.2. Encrypted and XFS volumes were not affected.
- If you have such a second volume, Ignis keeps it closed after the update, and the Overview says so. **Remove from the list** on the Storage page takes only the second entry away, your files stay in the first volume.
- "Open with the key" only starts when you press the button.

**Loading times**

- **Files, Backup, Power & UPS and Storage open much faster.** Storage shows its content up to 80 % sooner, the others about 40 to 60 %. When you come back to Backup, Power & UPS or Storage, the content is there at once.

**Overview**

- **How busy it is, beside the picture of your machine.** Processor, memory, temperature, fans, network and drives each have a tile with the figure of right now and a curve of the last hour. Several fans have a row each, with their percentage or their revolutions. Without a recorded history, the curve shows the last minutes.
- **The sentence at the top knows about your protection.** If the firewall or AdGuard Home is switched off, paused or not running, it says so and has the button that takes you there. It no longer says that everything runs in that case. Red means that the firewall is switched on but does not protect you.
- The corner of the Network card says the same. The tiles for the firewall and AdGuard Home say "active" or "inactive", with their figures when you point at them, and a DHCP server that has stopped, for example, has a tile there too.
- What happened lately is in the bell only. **What's running** has the whole width.
- With three to six volumes, each one stands there with its own ring and its own drives.
- A volume with a problem says which drive it is, with its model and its place. Drives keep their order.
- The network adapters show their addresses, and controllers have short names.
- **Check now** stands in the head of the Network card. When the internet was last checked shows when you point at it.
- **The Network card shows your network as a map:** internet, router, the ports in use and Ignis. Ports that work together are one point.
- The picture of your machine and its values appear much faster, above all on boards with many devices.
- The temperature is the same everywhere: the one of the processor, unless a drive or a graphics card is too hot.
- Arrows from and to the drives show what is read and written. The fans have names like "Front 1" and a bar each, also where only their revolutions are known. **Details** only shows when there is something to say.
- There is less empty space at the top and at the end of a page.
- The menu on the left ends after its last entry.
- Monitor: the sentence at the top speaks of the readings only.

**Machines**

- The resources show which machine takes how much of your drives, as a bar like the memory.
- The assistant for a new machine shows the signs of Windows, Windows Server and Linux.
- **DSM machines:** the platforms stand there by name with their models under them, as in Arx itself. A green tick or a red minus says whether Synology's services work.
- With Arx installed, the Assistant offers a new DSM machine. Without it, you find "Synology DSM as a machine" there under Apps.
- On AMD Ryzen and EPYC up to Zen 4, giving back memory is a little faster, for example when a large machine stops.
- **Windows machines on AMD processors run more reliably.** On Ryzen and EPYC, a Windows machine could crash with a blue screen in rare cases, sometimes only after days. One known cause of this is gone.
- **Large memory pages are ready up to 53 % faster on AMD Ryzen and EPYC** (15.7 → 24 GiB/s). Machines with large memory pages start sooner, above all big ones.

**Storage**

- While one drive of a RAID is being replaced and another is still missing, the Overview stays red and names the missing one.
- Small writes on RAID6 are up to 15 % faster.

**Network**

- **The Networks page is clearer.** Every port and every network has one card: where it leads, its speed, its address and what uses it. Ports without a cable are short lines below.
- **One plus for everything new:** home network, private network, isolated, Docker, VLAN and several ports as one, each with a small picture.
- An entry named "bonding_masters" no longer shows among the adapters.
- Intel network ports on boards with Core Ultra no longer lose packets because of a power saving state. It is switched off there, which costs very little power.

**Monitor**

- EPYC 9005 processors show the temperature of each group of cores.
- **A gear on every card leads to its settings.** From the temperatures you get straight to the warnings, from the fans to their control, and from the processor, memory, network and storage to theirs.

**Settings**

- Performance: how many threads run is now set in the card **Frequency & cores**, right above the cores. The update interval of schedutil stands beside the governor.
- Fans: **Hand back to the board** only shows while Ignis controls the fans.

**Smaller fixes**

- With the glass look, a window that opens from inside a card always lies in front of the other cards.
- With the glass look, the windows of the desktop let less of the wallpaper through and are easier to read.

## 26.12.28.2

> **Important:** if a drive in a RAID5, RAID6 or RAID10 has failed or is being replaced, do not use "Open with the key" on the card "RAID array" in Assistant > Storage: new files can be lost. If you see a second volume with "-2" at the end of its name, stop writing to the volume, do not restart, and contact us. Fixed in 26.12.29.

*2026-12-28*

**Interface**

- The tabs of a page and of an app stand under its title again, not above it.
- Overview: the Network card shows whether the firewall and AdGuard Home protect your network, how much the firewall turned away and how many requests AdGuard Home blocked. A click opens the page.
- Overview: with a picture of your own machine, its parts now stand beside it in boxes with their names, each half the width.
- AdGuard Home: the "..." button of the statistics is drawn in one piece again.

**Web Station**

- **Who may open a website.** For each website you choose: everybody, only your own network, only certain addresses and networks, or everybody except these. IPv4 and IPv6 both work. If a rule would shut you out yourself, the page says so before it saves.
- **Paths open to everybody.** With such a rule you can leave single pages or whole folders open, for example the start page and the pictures. The list of websites shows at a glance how many networks and open paths a website has, and the firewall shows the sum.
- The choice goes along with test copies and backups. Certificates are still renewed. Behind Cloudflare or another proxy, Ignis sees the address of the proxy, not that of the visitor.
- **Memory per upload:** in the settings, under **General**, **Web server**, **For experts**, you set how much of an upload stays in memory before a temporary file is used. A larger value stops the log line about it.

## 26.12.28.1

> **Important:** if a drive in a RAID5, RAID6 or RAID10 has failed or is being replaced, do not use "Open with the key" on the card "RAID array" in Assistant > Storage: new files can be lost. If you see a second volume with "-2" at the end of its name, stop writing to the volume, do not restart, and contact us. Fixed in 26.12.29.

*2026-12-28*

- **Virtual machines in pictures.** Every machine is a tile with its screen, its load, its address and the space it takes on its volume. The colour tells the system: blue for Windows, violet to pink for Linux, green for others. Below, you see which processor threads and how much memory each machine has, also where two share a thread, and how each one reaches your network. From seven machines on, those that are off become short lines. A click on a machine shows everything about it.
- **Containers in pictures.** Your apps stand there with their state and **Open**, your Linux systems below them, and one sentence says how many are running and what needs a look. You see which app uses how much memory and processor, what Docker keeps on your storage and what can be cleaned up, and how each app is reached in your network. Every container has a page of its own with its figures, addresses and tools. With many apps, those that are off become a short list.
- **Containers: a newer version that is already here.** If a newer image of an app is already downloaded while the container still runs the old one, the page says so. It does not look on the internet for new versions.
- **Arx DSM in pictures.** Every DSM machine has its own picture with its address, the space it takes and its DSM and loader version, and you can start it right there. A new machine takes four short steps with picture cards, and the card at the top tells you what needs doing and has the button for it. A right-click or a long press on a machine opens its menu.
- **Machines behind Ignis find names on the internet again.** On an Ignis without IPv6, a machine whose network goes through Ignis (NAT) could not look up any name. A new DSM machine could not download its boot file because of this.
- **Overview:** a device with several processors says so above its board, for example "2 × EPYC". With many graphics cards, adapters or drives of the same kind, the picture names them together instead of leaving some out.
- **Menus in apps:** a long press on a phone opens the menu of what you touched, and it stays open when you lift your finger.
- **Networks lists only real adapters.** While an LXC container ran, its inner connection stood there as an adapter with an address starting with 169.254, and so did the VPN. Both are gone from the list, and Ignis no longer gives a container's connection such an address.
- **Drive & Shares:** the inner files of Ignis Sync, such as .stfolder, no longer show in a synced folder. **How to connect** names only addresses your computers reach, the main one first.
- **Monitor: the processor as a picture.** Every core is a field that fills with its load, split where a core has two threads. The numbers show when you point at a core. A device with several processors shows each on its own, with its clusters of cores and how busy each cluster is.
- **Monitor:** a graphics card that is fully busy shows orange instead of red. Only heat turns a card red.
- **Monitor:** three or more graphics cards stand together, all in the same size.
- **Monitor:** a RAID shows what is really read and written. On a mirror, writing was counted once for each copy, so it showed twice as much.
- **Monitor:** memory, temperatures and fans use the whole height of their card.
- **Overview:** the line beside the latest messages reaches from dot to dot.
- **Pages stay current.** What a page shows is read again every ten seconds while it is open, the drives every fifteen. Before, some pages took up to a minute.
- Scrollbars are thin and without arrow buttons in Chrome and Edge.
- **Storage:** a RAID 10 says that one drive may fail in each of its pairs. Before, it said "One drive may fail", however many drives it had.
- **Containers: Clean up** removes the images no container uses, as its question says. Before, it removed nothing. Volumes are not touched by it.
- **Virtual machines and Linux systems:** when something fails, the reason stays on the page until you close it. An export opens in a folder it may use, and a snapshot shows the right time.
- **Networks:** the network card of a VLAN for machines gets no address of its own any more, and machines in a private network keep their address after a restart.
- **Accounts with limited rights:** the list of running and past jobs names only the Linux systems the account may see.
- **Benchmark:** a graphics card that is too old for the NVIDIA drivers, such as a GeForce GTX 570, is named as too old. Before, the result asked for GPU Support Runtime, which does not help with such a card.

## 26.12.28

> **Important:** if a drive in a RAID5, RAID6 or RAID10 has failed or is being replaced, do not use "Open with the key" on the card "RAID array" in Assistant > Storage: new files can be lost. If you see a second volume with "-2" at the end of its name, stop writing to the volume, do not restart, and contact us. Fixed in 26.12.29.

*2026-12-28*

### 🖥️ Interface
- **Coloured corners in the apps.** A card or a row shows at its corner how the thing stands again: green while it runs or protects, grey while it is off, blue while it works, amber or red when it needs you. On the Overview, Storage and Network show it too, and a word stands there only when something is wrong.
- **New Overview.** One sentence at the top says whether everything runs, what is wrong and what to do about it. Below it you see your device, whether the internet answers, how much space is free, what runs, what happened last and your apps. The name of your mainboard stands above its picture.
- **The Overview uses its space.** Cards side by side fill their height with more of your adapters, drives, machines and messages. Each storage volume shows its own free space, its protection and the drives it lies on.
- **The Monitor says how things are.** One sentence at the top tells you whether everything runs normally, and if not, what to do. Below it you see the load of every core, the memory, every temperature, fans with their speed, and what each network adapter and drive is moving right now. The processor's card says how many cores and threads it has, and how many of them are P and E cores. The clock of each core and names for experts are behind **All details**.
- **Drives hang on their controller.** The Monitor and the Check page draw every drive under the controller it is plugged into. A green corner means it is healthy, amber or red that it needs a look. On the Monitor each drive says which array and volume it belongs to; point at an array and the other drives step back. Volumes have a card of their own, and every network port is a tile with its speed and address, grey without a cable.
- **History shows each adapter, drive and array.** The Monitor shows now, History shows how it got there: a button on the cards opens the matching chart. New is the range **5 min**, which is live and works even when recording is off; it holds what was measured while Monitor or History was open. Read and write of the drives are recorded from this version on.
- **A shorter menu.** Virtual machines and containers first, then your apps from A to Z, then this device. System and Info are now one page, **Settings**, and Extensions is called **All apps**. Restart and shut down have a power button at the top. Old links and bookmarks still work.
- **A new user in a few steps.** Choose what the account is for: everyday use, running machines or managing everything. The sign-in name comes from the person's name, a good password is suggested on request, and you choose which machines the account sees.
- **LXC and Docker are both under Containers.** One entry in the menu, one list for each. Without Docker the page shows your LXC containers and offers Docker with one button. Old links to LXC still work. Messages and helps now call every page by its new name.
- **Files: everything in one place.** Your shares, files on other servers, what you shared, the recycle bin and, if you may set up storage, the volumes stand side by side under **Files** in the menu. Share, rename, move and restore right at the file. Everyone sees only what they may open. **Drive & Shares** keeps a page for its settings only, and old links lead to the same folder. The new Drive & Shares needs this version of Ignis.
- **My files: a folder of your own for every account.** With **Drive & Shares** each person has their own folder at the top of **Files**, and there only they see it. Whoever manages the storage can still reach it through the volumes. It can be opened on your own computers with one switch. Under **Users** you can set a size limit per account, and folders of deleted accounts stay there until you delete them.
- **Your apps work right in Files.** With **Office Editor** you make a new document, spreadsheet or presentation in any folder. With **Backup** you bring a file or folder back as it was on an earlier day, beside the current one or in its place, and back up a folder with two choices: where to and how often. Backup can now also take in everyone's personal folders. **Antivirus** checks a file or folder and says at once what it found, **Photos**, **Audio Station** and **Video Station** open what is in their library, **Documents** takes in copies, and **Download Station** starts the download of a torrent file. Only apps you have and may use show up in the menu of a file.
- **The recycle bin is really empty when you empty it.** It now also lists what was deleted from a computer on the network, puts it back, or removes it together with the rest, and it says first how much goes.
- **Backup: see at once what is backed up and what is not.** The new page **Backup** shows your folders, apps, machines and computers with a mark for each, and one sentence names what to do first. A new backup asks three things: what, where to and when. Restoring starts in the folder a file was in, and versions from the same minute show their seconds. It also tells you when every copy is inside this device, where it would be lost with it. Under **Move** you take the settings along in one file, restore them, or move your machines to a new device, each in a few steps.
- **Bring back your own files yourself.** Everyone who has files in a backup can get an earlier version back in **Files**, without asking an administrator: in **My files** and in shares they may change. Deleted files come back the same way, from the folder they were in.
- Fixed: when several backups started or ended at the same moment, the whole list of backups could be lost. The backups themselves were still there.
- **Backups that went missing from the list are shown.** If a backup ran before and is no longer in the list, the page **Backup** names it, with its last run, its folders and its place. **Set up again** fills these in; you choose the times and the rest anew. You can also hide the entry.
- **All apps on one shelf, all updates on one page.** Under **All apps**, **Discover** shows what else there is, sorted by what it is for, with the 1-Click apps beside the others; press an app to see what it does and what it needs. An app that does not run stands at the top with the way to fix it. **Settings › Updates** lists new versions of Ignis and of your apps together.
- **Remote access** under Network brings together how you reach Ignis from outside: VPN for your devices with a QR code to scan, Dynamic DNS, the certificate, port forwards and the ports of the interface. The first tab of Settings is now called **General**.
- **Power & UPS and Speedtest show it in pictures.** One sentence at the top says how things are and what to do. You see the way of the power, what uses it, the week with its times to switch off and on, and whether your internet is as fast as usual. When you set them up you choose from cards with small pictures and see all your answers before anything changes.
- **More apps say first how things are.** Antivirus, Status Monitor, Passwords, MQTT Broker, Git Server, Documents, Calendar & Contacts, AdGuard Home, SNMP, LED Control, WiFi and the runtimes open with one sentence and the button that helps. Pictures show the way your data takes, choices are cards with a small drawing, and an empty page shows the first step. On a phone each row is a box of its own.
- **Download Station, Ignis Sync and SAN Manager in pictures.** One sentence says what is running, what is missing and what to do. A new sync folder asks three short questions, a phone joins by scanning a code, and the choices for a network disk are cards that say what they mean.
- **VPN, Remote Desktop, Web Browser, Windows Apps, Android Apps, Local Desktop, Game Servers, Arx DSM and 1-Click apps in pictures.** Each opens with one sentence: what runs, what is missing and what to do. A new device, server, program or machine is set up in up to four short steps with cards, and before anything starts you see your choices once more. What you need less often is behind the three dots. Apps in 1-Click install with one press, and when you remove one you choose whether its data goes too.
- **Photos, Audio Station, Video Station, Live TV and Office Editor start with what matters.** An empty library asks for your folder and offers the ones that fit, and while it is being read you see how far it is. Every empty page shows the first step, settings are clear cards on a page of their own, and you share your photo timeline in three short steps. The setup of Live TV works again, and running the setup of Photos a second time keeps smart search and captions as you set them.
- **Live TV finds more DVB sticks.** Tuners whose chip drivers are loaded later, as with many USB sticks, are recognised. When a stick needs a firmware file that is not there, the page names the file.
- **Surveillance is easier to set up.** Adding a camera takes three steps: Ignis finds it by itself, by its brand or with its stream address, asks it at once, and shows everything once more. The page says when a camera that should be recording is not. Alerts have their own page, and each choice says where a picture or message goes. An alert you added is no longer lost when you save a camera right after it.
- **Chat & Calls says what to do.** When a browser cannot read your messages yet, one card offers both ways: approve it from another device or enter the recovery key. With no conversation yet, the page starts with writing to somebody. When Chat is not running, it says so and comes back by itself.
- **AI starts with one question: where should it run?** On this device or with an online service, and the card says what is sent where. Getting a model and connecting a service are short steps, a key is tried before it is kept, and what slows the AI down is named together with the button that helps. "Start with this device" switched off in the set-up now stays off.
- **Web & Mail begins with a question: what do you want to put online?** WordPress, your own pages or an app on your network go online in four short steps. Every website has a page that says whether it is online and what is missing, with backups, test copy, visitors and firewall in one place. Mail for your own domain is set up in three steps, and each DNS record can be copied where it is needed. The databases and the mail server now also start on devices where they had no access to their own folders.
- **Web & Mail: all websites at a glance.** Each website is a row with its state, its size and this month's traffic, and subdomains stand under their website. Press one to open it: what it uses, what is wrong with the button that fixes it, and a tile for everything you can do with it, from files, databases and backups to certificate, firewall and tasks. Each tile leads straight to the right place for this website.
- **Web & Mail: FTP and SFTP for a website.** Its tile shows which Ignis users can reach the folder and the address to use, and you let another user in with one press. For somebody without an Ignis account, you can create an account that sees only this website's folder. It is off until you create it and goes away with the website.
- **Web & Mail: databases belong to a website.** Assign a database you made yourself to its website, and undo it at any time. Nothing in it is moved or renamed. When you delete a website, Ignis asks about each assigned database and keeps it unless you choose otherwise.
- **Web & Mail: the last backup of every website.** The tile shows when the website was last backed up and whether its files and databases are really in there. If a backup failed, is incomplete or is missing, it says so, with a button to set one up.
- **Web & Mail tells you when a website is down.** Ignis asks each website every five minutes from the device itself and tells you in the bell after three failures in a row, and again when it is back. This does not show whether visitors from the internet get through. You can switch it off for each website.
- **The bell knows what ran while nobody was looking.** Ignis itself writes down when a scheduled task finished or failed, with the time it ended, and a virus scan you started says how it ended. If you like, your browser shows new notifications on the desktop too, as long as a tab with Ignis is open: switch it on in the menu under your name.
- **The bell works without an open page.** Ignis itself now writes down storage problems, volumes that are nearly full, machines and containers that start or stop, apps that are down and new updates, and each message reaches you once. When a problem is over, its line goes away. Scheduled deduplications were never started; they run now, and you see when they ended and how much space they freed.
- **Fewer words on buttons.** Buttons such as New, Edit, Delete, Search, Copy and Stop show only their icon in headers, toolbars and lists, on every page and in every app; point at one to read its name. On an empty page and in dialogs the words stay.
- **Dialogs close with the x alone.** Where there is something to save, Save stands at the bottom. Questions keep Cancel and the answer.
- **Drives under their controller.** The storage check shows which drive hangs on which controller. An SSD cache stands beside the drives of its volume.
- **Monitor.** The clock statistics show how long the CPU was asleep, and in the history you choose which temperatures the chart shows. Its Network card lists the real ports and bonds; bridges, VLANs and the adapters of virtual machines are in the details.
- **Network disks stay online when a settings file is damaged.** SAN Manager goes back to its last saved copy, your disks and their connections stay as they are, and the bell tells you. In Web Station, a website's folder opens in Files with one press.
- **Drive & Shares asks what happens to deleted files.** Into a recycle bin, or gone at once: the set-up shows both as pictures.
- Fixed: a share link without **Download** still offered to save a video, a song or a PDF in the menu of the browser's player. The page now offers no way to save it. What someone can watch can still be recorded, so this is no copy protection.
- Hiding **Single sign-on** for an account is saved now.
- **Create volume in clear steps.** Pictures show what each file system and RAID level does, how much space you get, how fast it is and how many drives may fail. A good choice is already made, and before anything is erased you see which drives it is.
- **Storage shows your volumes with their drives.** Each volume has a card of its own: how much space is free, every drive as a picture with its port, size and temperature, and one line that says how many more drives may fail. A drive that has failed is marked where it sits, and the drives that are still free stand at the end.
- **Usage: what takes the space, in one picture.** Storage › **Usage** shows how full each volume is and draws every folder as large as the space it takes; a click looks inside, and **Kind** shows films, pictures, music and the rest. Snapshots and the recycle bin have their own share of the bar. Beside it stands what you can tidy up: recycle bin, duplicate, old and large files. The files in the personal folders of others are no longer named there, only how much each folder takes.
- **Replace a drive of a volume.** When a drive has failed, is missing or reports errors, "Replace drive" on the volume and on the Overview leads through it in three steps: which drive leaves, which one comes in, a last look. The new drive is erased and filled in the background while you keep using the volume, also after a restart. A drive that still works stays in use until the new one is ready.
- **When a volume lost more drives than it can.** The Overview and Storage now say plainly what to do once the drives are back, their tiles name the volume they belong to, and creating a volume warns before you use one of them. Such a volume can also be removed from the list now.
- **Networks shows where each adapter leads.** A small picture on every adapter goes from Ignis to the router and the internet. It is marked where the way is broken, and one line says what to check.
- **Right-click on links.** Links and the entries of the menu on the left have a menu of Ignis's own: open in a new tab and copy the address.
- **The board on the Overview shows what is in it.** Lines lead from the picture to the processor, graphics, memory, network adapters and drives, each with its live readings: clock, temperature, power, size or link speed. In a window of the desktop the details stand below the picture, and every row of boxes is filled. With a picture of your own it stays as it was, and on phones the picture stands above the details. NVMe drives are called NVMe. The board is bigger, and long names take a second line.
- **Details in small pills** on the boxes of the Overview: cores, memory speed, link speed and address, size and kind of a drive. The date of the BIOS is gone.
- **Products instead of nvme0 and eth0.** Overview, Monitor, History, Storage Health and the network pages name drives and network adapters by maker and model. The system's name appears when you point at one.
- **Graphics by the name you know.** Intel graphics are called what Intel sells them as, such as Intel UHD Graphics 730, everywhere a card is named: on the Overview, in the Monitor, in virtual machines and in the apps that use the card.
- **This appliance** has a **Monitor** button.
- **Links lead where they say.** A tile, a hint, a notification or a desktop icon opens the page it names, or the first page of an area or app, never the one last used there. **Drivers** in System Health opens the drivers, and a notice about a full volume opens **Storage > Disks**.
- **Set up Ignis** is now called **Assistant**. Its symbol stands beside the question mark on the first view of every page and app. In an app with a setup of its own it opens that setup. In the help it is at the top, with its name.
- **The Assistant shows what it asks in pictures.** Every part is a short dialog with large cards, like creating a volume: storage, apps, media folders, networks, snapshots, sign-in, email and router. The cards say what is set up already, and at the end you see everything once more before anything changes.
- **Getting started and the Assistant are one list.** A line in Getting started opens that part of the Assistant, and both agree on what is done.
- **The Assistant can do more:** set up a virtual machine, a backup to another disk, remote access, and the time and place of your device.
- Empty pages no longer show the same buttons twice, and the gear is as tall as the question mark beside it.

### 🌐 Web & Mail
- **Bring a website back from its backup**, over the old one or as a new website.
- **Test copy of a website.** Try changes on a copy and take them over when they are right.
- **Move in from another host.** Websites over FTP or SSH, mailboxes over IMAP.
- **Visitor statistics** for each website.
- **Web application firewall**, switched on for each website.
- **Updates from Git.** A push to the repository updates the website.
- **Virus check for mail** with the Antivirus app. Infected mail is refused.
- **Wildcard certificates** through your DNS provider.
- **Password protection for single folders** of a website.
- **WordPress** has a maintenance mode and a security check.
- **Access logs** with the addresses of visitors are deleted after 30 days. The number of days can be changed.
- The page that confirms new ports for the interface is in your language, its messages too.

### 💻 Virtual machines
- **New virtual machine** is one short dialog: pick Windows, Linux or something else, upload the installation disc right there, choose a size and a network, then start it and see its screen. Every single setting is still one button away.
- **New Docker container, new compose project and new LXC container** are short dialogs too. Look up an app or paste the command from its instructions, and its ports and folders are filled in for you. A port that is already taken is swapped for a free one, and at the end you see whether the app stays running or what to look at when it does not. A new LXC container starts from Debian, Ubuntu, Alpine, Fedora or any other system in the list and opens its console.
- **New task** asks what should happen first: back something up, start or shut something down, take a snapshot, update Docker apps, check the stored data or run a task of an app. Then you pick when, and the last step shows when it runs next.
- **SSD cache** and **Encryption** now go step by step. For a cache you see what gets faster and what happens if an SSD fails, and you confirm once more which SSDs are erased. Before a volume is encrypted, Ignis tells you when you need the recovery key and what is lost without it.
- **Link a host** and **Replicate** now go step by step. You choose which of the two devices shows the code, and if linking fails Ignis says what to do. For copies to another device you pick what, where to and how often.
- **An app that needs others says so on one page.** You see which apps come along and in which order, and install them all with one button or only the app itself.
- Fixed: several changes at the same moment could start the detection of unusual traffic more than once.
- **Restart.** The system in the machine is asked to restart, the power is never cut. If it has not done so after three minutes, the machine keeps running and its card says so.
- **Shut down** no longer ends a machine the hard way when it is too busy to answer. Only **Power off** does that.

### 🗂️ Git Server
- **The web interface looks like Ignis**, light or dark as your browser is set, in the accent color you chose in Ignis. **Ignis** in the top bar leads back. A theme you picked yourself stays, and others can still be chosen in your Git settings.
- The administration no longer shows two red notes: one about old settings, one about the address when you open the page by IP or by another name.
- A person no longer gets two Git accounts when two pages open at the same moment.
- A release that is waiting or has just started is no longer shown as failed.

### 🔒 Security and memory
- **Folders and file names only for those who need them.** Until now every signed-in account could list folders of the storage through the interface, with the names of pictures and videos in them. The files themselves could not be opened. Now only accounts that set something up with folders can list them.
- **Single sign-on, network loop detection and the sign-in of the Git Server** are new programs. They need less than half the memory in most cases and answer faster. Nobody is signed out by the update.
- **Wrong passwords** sent many at once stay within the limit too, on protected websites and in the Git Server.
- **Audio Station:** an account that may only listen can no longer start a scan or change settings of the app with a crafted request.
- **Download Station** also refuses links to devices in your own network that have a public IPv6 address.
- **Protected websites:** when you take away access or an app password, it counts at once, not after a minute.
- **Single sign-on:** a sign-in code sent several times at the same moment is accepted once.
- **Git Server, Status Monitor, MQTT Broker, Download Station and Passwords** run on new programs too and need about 40 to 70 % less memory.
- **A lost or damaged list of accounts** takes nothing away from anybody. Before, the AI app could delete conversations and Passwords could lock vaults when the list was empty. Conversations go only when an account is really deleted.
- **Settings stay when several people or windows are at work at once.** With a page open twice, or two tasks starting in the same minute, UPS, MQTT Broker, SNMP, Backup & Sync and other apps could fall back to their first settings. Looking at a page no longer writes anything. A settings file that cannot be read is kept, and a message says so.
- **Passwords:** somebody who invites themselves can no longer take over a vault that is there already. Only an administrator links an existing vault.
- **Status Monitor:** the user name and password in a checked address are not sent on when the server redirects to another one. Addresses with umlauts get the warning about the certificate too, and a server with only outdated encryption is named as such.
- **MQTT Broker:** a stored switch command no longer runs again at every connect, and switches of apps show their new state at once.
- **While a volume is encrypted or decrypted, Ignis stays on.** Restart, shutdown, updates, moving network adapters and the power button are locked until it is finished, and a shutdown time is skipped. The Overview, Storage and the shutdown dialog show the percentage and the time left. A UPS with an empty battery still shuts Ignis down properly, and the work goes on afterwards.
- Fixed: after a power cut, signing in could fail for every account.

### 🔌 Network
- **Dynamic DNS with IPv6.** The name can lead to the IPv6 address, beside the IPv4 address or alone. That helps on lines whose provider shares one IPv4 address between customers. Automatic picks what can be reached from outside, and the page says so when a DNS provider takes only IPv4, as ArcDNS does.
- **VPN over IPv6.** WireGuard and OpenVPN can be reached over an IPv6 address too. The tunnel itself stays IPv4.
- OpenVPN: devices signed in but reached nothing when the provider's own network was sent into the tunnel.
- IPv6 switched on in System works at once, without a restart.
- **Networks for machines:** Ignis keeps its way to the internet when the router gives a bridged network another address.
- A network card has IPv6 again at once after its bridged network is deleted.
- **New network** is one short dialog for every kind: a picture and a sentence for each, the port, and everything once more before it is created. A VLAN for Ignis itself and several ports as one are in it too.
- **Copies to another device** never fill its storage any more: when the space runs short, the new copy is given up and the earlier ones stay. When a copy fails, the page says why and what to do.
- **Linked devices:** protecting a machine and adding a DSM box go step by step, with what happens when one of the devices fails. An address without a port is enough to link.
- **Apps that need others** list everything that is installed or switched on with them.
- **Backups and containers:** a scheduled backup says so when its folder is on the same drive as the original, and a new container says so when its app would lose its data at the next update.
- **Recovery medium:** a restore that broke off in the middle, or whose backup cannot be read, says so and no longer reports the computer as restored.
- **Router:** devices on different ports of the home network see each other, and a new address range for the home network stays. The DNS is chosen already, others are under More options.

## 26.12.26

*2026-12-26*

> [!WARNING]
> Please update to 26.12.28 before you turn encryption on or off or change an SSD cache.

### 🔄 Updated apps, 27 December
- **Backup & Sync 1.4.4.** Fixed: when several backups started or ended at the same moment, the whole list of backups could be lost. The backups themselves were still there.
- **Power & UPS 1.1.3, MQTT Broker 2.1.7 and SNMP 5.9.5.4.** Fixed: with the page open twice, the settings could fall back to their first values.
- You get them under **Extensions**, or by themselves if automatic updates are on.

### 👤 Accounts
- **Groups.** **Users > Groups** gives several accounts the same permissions and machines at once. What your present accounts may do does not change.
- **Accounts from an LDAP server or an Active Directory.** **Users > Directory** takes users and groups from OpenLDAP, FreeIPA, Active Directory or Synology LDAP Server. They sign in to Ignis, its apps, FTP and SFTP with the password they have there, always over an encrypted connection. What they may do is decided in Ignis; a new account may only look at first. Network shares (SMB) take the password after the first sign-in to Ignis, or at once where the server gives out what they need.

### 📁 Drive & Shares
- **NFS server.** Linux computers, other hypervisors and players mount a share by NFS version 4. It is off until you turn it on in the settings of **Drive & Shares**. Each share names the computers or networks that may mount it, and whether they may write.
- **Shares for groups.** The list of who may use a share takes groups as well.
- **Folder tree.** The shares on the left open into their folders. Whoever manages the storage also finds every volume there under **All storage**, without the data of the system, of apps and of other people.
- **Share a folder with a right-click.** The dialog for a new network share opens with the folder filled in, also for the folder of a single website.
- Fixed: deleting, moving, renaming or copying a link in Drive now affects the link itself, not the file or folder it leads to. Links have a mark in the list, and **Properties** shows where they lead.

### 💻 Virtual machines
- **Export and back up while the machine runs.** **Export OVA** and scheduled backups no longer need the machine to be shut down. With the QEMU guest agent in it the copy is clean; without one Ignis says that it is like a copy after a power cut. Free space is checked first, and an export can be canceled at any time. Backup tasks you already have keep shutting the machine down until you turn on **Back up while the machine runs**. Physical disks passed through to a machine are left out.
- **Export a snapshot.** **Snapshots** in the menu of a machine writes the machine as it was at that point to an OVA, also while it runs.
- **Faster start.** Machines and containers no longer wait for networks that are already up or that they do not use; with several bridged networks that took a minute or more.
- **View settings.** The menu of a running machine shows all its settings without being able to change them.
- **USB devices, told apart.** The list in the editor of a machine follows what you plug in and shows which devices are in use. Of two sticks with the same id, a machine keeps the one you gave it, and it does not start with a stick that another running machine or container is using. Changing the USB devices of a machine now asks for the same permission as PCI devices.
- Fixed: **Power off** of a machine could end in "internal error" although it was off.

### 📦 Containers
- **Files inside a container.** Administrators browse, download and upload files and edit small text files in Docker and LXC containers, under **Files** in the menu of the container, also while it is stopped.
- **Docker: export and import.** A container or a whole compose project becomes one file with its image, settings and volumes, and comes back from it here or on another Ignis. **Schedules** can write such files as backups.
- **USB sticks in containers.** Docker and LXC containers take serial sticks for Zigbee, Z-Wave and smart meters from a list, in Docker under **Advanced**, in LXC under **Devices**. The stick keeps its name after replugging and restarts, and you say under which path the program finds it, for example in Home Assistant or Zigbee2MQTT.
- **LXC: backup without stopping.** On btrfs, and on ZFS for containers with a size limit, a container keeps running during its backup.
- **Security:** a compose file can no longer read values of the current sign-in, such as the session cookie, when a project is started.
- Fixed: a running LXC container that was backed up by hand stayed off afterwards, and the dialog to restore a backup did not list any.

### 🌐 Web Station
- **More folders for a PHP website.** Its PHP can use folders beside the web root, such as `../www_login`, and folders in Network Shares or on other volumes. Visitors cannot open them.
- **Parts of a website forwarded to other services.** A path such as `/api` can lead to another service, with WebSockets. The website's password protection and its sign-in with Ignis apply there too.
- **More for PHP.** New modules for PostgreSQL, Microsoft SQL Server and LDAP, off until you switch them on. Modules and further php.ini values can be set for each website, or for all of them under **PHP** and **Settings**.
- **Response headers for every website**, not only for forwarded ones.
- **Certificates to download.** Admins can download a website's certificate or the one of Ignis with its key, as a ZIP or a PFX file, after entering their password again.
- Fixed: large uploads to a website filled the memory. They are kept on the storage volume now.
- Fixed: after changing the PHP version of a website, it and other PHP websites answered with error 502 for several seconds.
- Fixed: moving Web Station's folder to another volume failed with "the copy does not match" while MariaDB was running.
- Fixed: after moving Web Station's folder, MariaDB could keep working in the old folder, so the newest data of your databases was only there. A move now takes MariaDB along. If an earlier move left it behind, Web Station says so and offers **Bring the databases over**, and the old copy cannot be removed before that.
- Fixed: a website opened for editing right after saving could still show its old settings, and saving again put them back.
- Fixed: PHP wrote "Zend OPcache can't be temporary enabled" to its log again and again.
- Fixed: websites with password protection answered with an error once somebody had opened Web Station in Ignis.
- Fixed: updating WordPress, by hand or on a schedule, now updates its plugins and themes too. Before, only WordPress itself was updated. A schedule you already have may therefore update many versions at once on its next run, so back up the website first.
- **Security:** importing a database dump takes only the data of the database from it. A manipulated dump could reach the system before.
- **Security:** the tables of a website's database are shown and changed with an account that reaches only this database.
- **Security:** the login protection for WordPress is written with the rights of the website, so a manipulated website can no longer use it to change files outside its folder.

### 🧩 More
- **Serial numbers of disks.** **Storage** shows each disk's serial number under **Disks** and **Health**, also for the members of an array, so you pull the right one.
- Fixed: signing in to the web page of the **Git Server** with your Ignis account works again. Its page shows the web address with https:// now, so it opens as copied.
- Fixed: the page of **Passwords** shows its web address with https://, so it opens as copied.
- Fixed: Remote Desktop lost the connection to VNC servers that fit their screen to the window, such as TigerVNC, after a few seconds, and such a server could shut Ignis out because the page looked whether it was reachable.
- Fixed: when you stopped Android while it was still starting, its next start decoded videos on the processor instead of the graphics card.
- Fixed: signing in took longer with every account; with 150 accounts it was eight seconds.
- Fixed: with several hundred accounts, the pages of **Drive & Shares** and **Live TV** and sharing a chat in **AI** took up to a minute and more.
- Fixed: in the dark look, the names of the networks under **WiFi > Join a WiFi** were black on dark grey.
- Fixed: your own messages in **Chat & Calls** and **AI**, and today in the calendar, were hard to read in white on the light accent color.
- Fixed on 2026-12-27 (**Surveillance** 1.2.11): a camera added from the live view could not be saved. Update the app under Extensions.

## 26.12.24

*2026-12-25*

> [!WARNING]
> Please update to 26.12.28 before you turn encryption on or off or change an SSD cache.

### 🖥️ Interface
- **Three looks for the menu.** **One UI** is the new default, with a color for each group of the menu; **Corner** marks the open page with a line round its corner, and **Simple** is the look so far. Choose it under **Appearance** in the menu under your name; it applies at once and is kept in this browser. The rows have the same size in all three.
- **More room for the page.** Where a page has only a few views, such as Monitor, Storage or Extensions, they now stand in a bar above it instead of a column beside it, and the page uses the whole width. Longer lists, such as System, and phones keep the menu as it was.
- **Calmer lists.** The lists of machines and containers on the left show the name and the most important facts; CPU and memory stay on their cards.
- **Live updates can rest.** In the menu under your name, **Live updates** stops an open page from asking for new figures after a time without activity that you choose, and it goes on with your next move. Checks, alerts and schedules keep running on the appliance, and a page that plays a video, music or a camera never pauses. The default is **Always**, as before.
- **Browse instead of typing.** Folder settings of Git Server, Web Station, Mail Server, Surveillance, Download Station and the AI extension have a **Browse** button that opens the folder dialog.
- **Folders right in the folder dialog.** Wherever Ignis asks for a folder, you can now make a new one, rename one and delete an empty one, without a detour through Storage. Volumes, Network Shares and the appliance's own folders stay protected.
- **Processes in plain words.** Monitor › Processes says what each process is (Web interface, Firewall, Windows shares, Git Server: web server) instead of its command line, which is now in the details.
- **Setup at hand.** **Set up Ignis** beside the help on the Overview starts the guided setup again at any time.
- **Monitor.** Shared graphics memory is shown once, and Intel's integrated graphics show the processor's temperature, whose chip they share. The CPU card shows the processor, its mode and its power beside the title. The graphics card takes less room beside it. Graphics built into the processor are named with its generation, such as Intel Graphics (Wildcat Lake).
- **Small settings, small window.** The settings of History, Analyzer, Extensions and Update open in a window over the page instead of replacing it.
- Fixed: when a certificate or a setting of the web server changed while the screen of an app or a console was open, the interface did not answer for up to 15 minutes. It now stays reachable, and the open screen stays connected.
- Fixed: without a graphics card, the screen of an app, such as Web Browser, Remote Desktop, Windows Apps or Android, could stay without a picture or keep connecting again, depending on the height of the browser window.
- Fixed: on AMD graphics cards, the screen of an app, such as Android, stopped when the size of the window changed or a phone was turned. On every graphics card, a screen that stayed open also took a little more memory with each change of its size.
- Fixed: films in the screen of an app, such as YouTube in Android or a video in Web Browser, turned blocky after a while although the network was fast. They now keep their full quality. On a slow or unreliable network the picture still adapts within seconds, and it comes back to full quality afterwards.
- Fixed: the screens of apps showed slightly wrong colors, most of all reds, on Intel graphics and without a graphics card.
- Fixed: the guided setup of AdGuard Home showed blocking as on when it was off, and turned it on again when you went through it.
- Fixed: the gear of some extensions, such as GPU Support Runtime, opened their settings but did not close them again.
- Fixed: some views of extensions, such as GitHub in the Git Server, had no symbol in the menu.
- Fixed: a Let's Encrypt certificate could not be requested when a container was reachable under a path of Ignis, such as /grafana.
- **One certificate for everything.** FTPS, the mail server, Web Station and Local Desktop use the certificate of Ignis again instead of one of their own, and take a renewed one without a restart.
- Fixed: TLS could not be switched on in the MQTT Broker, and FTP and SFTP of Drive & Shares could fail to start after the certificate of Ignis was changed.
- Fixed: in rare cases Ignis could be reached only over HTTP after its certificate was changed and it was restarted. HTTPS now comes up at every start, and a change of the certificate that fails leaves the one in use as it is and says why.

### 🛡️ Firewall
- **A quieter log.** Late answers of servers to connections that are already closed, common on a router after a restart, are still dropped but no longer logged, and each sender is logged at most a few times an hour.
- **Failed sign-ins count.** Unusual traffic now knows which addresses keep failing to sign in to SSH, Ignis or an extension. The built-in AI judges a connection flood from such an address a threat at once. It also finds what Sign-in protection does not block: guessing from the internet that is too slow for it, and a device of your own network that keeps trying passwords. A device that only uses an old password is listed as **Unclear**, without the bell.
- **Connections kept open for hours.** Many of today's bots hold one quiet connection to whoever commands them. With **Look at all traffic** on, Unusual traffic now also lists it when a device keeps a connection to a new destination open for more than an hour, on a port it never did that on before. It is listed as unclear and does not ring the bell.
- Fixed: the router's DHCP server did not start when a network with its own DHCP was already running on the appliance, such as a NAT network for machines and containers, LXC or Android Apps.
- Fixed: Sign-in protection did not see failed SSH sign-ins, so nobody guessing passwords over SSH was blocked. From now on five wrong passwords within ten minutes from the internet block that address for an hour, longer each time, as set under Network & Firewall › Sign-in protection. Your own network is never blocked, unless you changed that there. If you sign in over SSH from outside, a key or an **Always allowed** address keeps you from locking yourself out.

### 📱 Android Apps
- **Videos play.** Fixed: videos in Android apps, such as YouTube, showed a green picture without the film. They now play with picture and sound. On Intel and AMD graphics cards the card does the work and the processor stays free; **Video on the graphics card** in the settings turns that off.
- **Your keyboard in Android.** Android takes the layout of the keyboard of the computer you open it with, so umlauts, accents, Y and Z arrive as they are printed on the keys. Another layout can be chosen in the settings.
- Fixed: Network Shares chosen for Android were empty for its apps. They are now under **Shares** in Android's storage, for reading and, where your account may, for writing.
- **Everybody has their own Android.** The setting **One Android for everybody** is gone: each account sees only its own apps, files and sign-ins. An Android that was shared so far belongs to the main admin after the update, with everything in it, and the others start with a new one. When another account takes over, Android starts again with that account's shares. An admin can delete an account's Android data, but not look into it.
- When an account loses its right to a share, its Android stops within a minute.
- Fixed: the screen of an app that was only watched, such as a long video, broke off for a moment after some minutes.
- Fixed: the folders of an account's Android data are now protected against links that could have led Ignis to files outside them.
- Fixed: an app opened from the list was started but not shown while Android was already open.
- Fixed: now and then Android did not finish starting and then ran on the processor instead of the graphics card until the next update. A start that gets stuck now goes on by itself. If the graphics card really fails, Android runs on the processor for that start only, and gives the card up only after three failed starts in a row.
- Fixed: when an app could not be installed, no message came. Ignis now says why, for example that an app is made only for ARM processors.

### 👤 Accounts and their data
- **What belongs to an account goes with it.** When you delete an account, its saved connections in Remote Desktop, its download queue, its calendars and contacts, its recordings and series rules in Live TV and its sign-in to the chat go too, as Android, Web Browser and Windows profiles already do. A new account with the same name starts empty. Files on shares, downloaded ones too, TV recordings it shared with others, and messages in shared chats stay. Until now its TV recordings and rules went to the main admin, who could watch them; that no longer happens. The window that asks before deleting says all this.
- **Leftovers of deleted accounts.** What accounts deleted before this update left in these apps is set aside. No new account gets it; an admin finds it there as **From deleted accounts** and can delete it, but not look into it.
- **Nothing lost when accounts are missing.** When the list of accounts cannot be read for a moment, or an older backup of it is restored, no app deletes anything any more. What belongs to an account that is missing for a longer time is set aside, also in Android Apps, Web Browser and Windows Apps, and it is back as soon as the account is. Only deleting an account deletes its data.
- **Remote Desktop: private unless you share.** A connection made in the guided setup now belongs only to whoever made it. On each of your own connections that is shared, the card says so and has the switch to end it.
- Fixed on 25 December: Remote Desktop did not get its update to this version. Its package has been replaced and now installs correctly; you find the update under **Extensions**.
- **Download Station: only your own downloads.** Accounts that manage storage no longer see what others download. They see how many downloads each account has, how large and how fast they are, and can pause or remove them.

### 📁 Network Shares
- Fixed: accounts that are not allowed to manage storage were not offered their shares in Windows Apps, Android Apps, Download Station and LXC containers, and could not share their folders with a partner in Photos. Everywhere now the rights set for the share under Network Shares count.
- **Shares stay just files.** Programs in Windows Apps and Android can no longer leave a file on a share that would run with full rights on the appliance, and websites in Web Station cannot start one with more rights than their own.
- **Require signing.** A new switch in the settings of Drive & Shares, under **How to connect**, lets only connections in that sign every message, so nobody in the network can change the data on its way. Guests have no password to sign with and stay unsigned. The switch is off at first, because signing costs speed in fast networks. The help says which Windows PCs require signing by themselves and how to turn that off.
- **A safer signature, which is slower.** With the update of the file server Samba, a signing method that could be forged is gone. Computers that require signing, such as those with Windows 11 Pro from version 24H2 on, now copy noticeably slower in networks faster than about 2.5 Gbit/s. In slower networks and for all other computers nothing changes.

### 🔐 VPN
- Fixed: signing in over IKEv2 and over L2TP did not work. Both do again, with the users and the settings you have.
- Fixed: with the firewall on, devices in your own network, or all devices when Ignis is your router, could sign in over IKEv2 and L2TP, but no data came through.
- Fixed: devices signed in over VPN could not reach your home network when Ignis gets its own address from the router.
- Fixed: an IPsec tunnel to another place stayed down after **Reconnect**, or when the other side could not be reached at the first try. It now keeps trying until it is up.

### 🎬 Video
- Fixed: converting HDR videos to normal colors on AMD graphics could hang the graphics card for a moment, with a broken picture for everything else that used it. Drive and Video Station now use only a way that keeps the card running, and convert on the processor when the card does not manage it.
- Fixed: converting a video on Intel graphics could stop now and then at the end of a file.
- Fixed on 25 December: on newer Intel processors, such as Core Ultra and Core 3, videos could still crash apps when several were converted at once. The packages of Media Runtime and Android Apps have been replaced; you find both updates under **Extensions**.

### 🔒 Security updates
- OpenSSL, OpenSSH, Samba, curl, GnuTLS, Expat and dnsmasq are updated and close known security holes, and so are the previews of Drive.
- **Web Station.** The web server nginx and the compression library Brotli are updated. They close holes that a visitor of a website, or a server a website asks for data, could have used without signing in.
- **VPN.** strongSwan, which answers IKEv2 and L2TP/IPsec, is updated and closes security holes. Your users, certificates and settings stay as they are.
- **Backup & Sync and Link.** rsync, which copies the files, is updated and closes security holes. Copying to and from devices with an older rsync still works.
- Ignis Sync: the internal key of Syncthing can no longer be read by other programs on the appliance, such as a website in Web Station.

### 💻 Virtual machines
- **One Intel graphics card for several machines.** Processors from the 11th to the 14th generation (except Rocket Lake) and the N series, such as the N95, can split their graphics into parts, one for each machine, while Ignis keeps using the card too. Turn it on under **Virtual Machines** › **Host devices**, restart, and choose a part in the settings of a machine. It is off by default, and Ignis says first what works less well with it: image recognition may run on the processor, and AI models should. If the graphics card does not go along, everything starts as before and the bell tells you.

### 🐳 Containers
- **USB sticks in containers.** Common serial sticks for Zigbee, Z-Wave and smart meters are now recognized by Ignis, so a container can use them, such as Home Assistant or Zigbee2MQTT. Give it the path of the stick, such as /dev/ttyUSB0, under **Advanced** in the form of the container.

### 📦 LXC containers
- Fixed: a container with a Network Share did not start, or could not read or write the share. This works again, and a container restored from a backup gets only the shares that whoever restores it may use.
- **Read only at first.** A share you add to a container is now read only until you allow writing. Containers you already have keep their setting.

### ⚡ Performance
- **Less load at rest.** The services in the background now look at what changed instead of doing all their work again every few seconds: firewall, router and DHCP, Link, the log, AdGuard Home, Git Server, Antivirus, the media server, Video Station and Photos. A small router with nothing else to do uses a fraction of the processor time it did, and open pages of the interface ask for less as well. Changes to the network, to ports or to the firewall take effect as quickly as before.
- **Honest numbers in Processes.** Monitor › Processes now measures from one refresh to the next, so a service that does almost nothing no longer shows 1.9 %, the list opens faster, and it leaves out its own work.

## 26.12.23

*2026-12-23*

### 🎵 Audio Station
- **Go on on another device.** Audio Station keeps your queue and the place in the song for your account. Open it in another browser, or in a Subsonic app that keeps its queue on the server (Symfonium, Feishin, Substreamer and others), and it goes on where you stopped; **Play** starts it there. Bookmarks from apps work too.
- **Audiobooks.** .m4b files, songs with the genre Audiobook and the folders you mark as **Audiobooks** in the settings get their own view. Each book remembers where you are, on every device, shows its chapters or parts, and has **Continue**, **Start over** and **Mark as finished**.
- **Podcasts.** Subscribe to a podcast with the address of its feed (RSS). New episodes are downloaded on a schedule you set and the newest ones are kept, as many as you choose per podcast; older ones can be downloaded by hand. Episodes remember where you stopped and are marked played at their end. Each account has its own podcasts, in the browser and in Subsonic apps. Feeds come only from the internet; a podcast server at home needs **Allow feeds on the local network** in the settings.
- **Ratings and smart playlists.** Rate songs with one to five stars (apps can rate albums and artists too). A **smart playlist** fills itself from rules such as genre, year, your rating, how often you played a song, never played or recently added, and stays up to date by itself; apps see it as a playlist.
- **Gapless, crossfade and a waveform.** Songs follow each other without a gap, and **Crossfade** in the output menu blends them over 2 to 12 seconds (never inside one album, a book or a podcast). The seek bar shows the song's waveform.
- **Your year in music.** The start page shows your plays, hours, top artists and songs of the year, and what you listened to a year ago today.
- **ListenBrainz.** Under Apps you can send what you play to ListenBrainz with your own token. It is off until you switch it on.
- Fixed: genres and playlists whose songs have no cover showed a broken picture; they show their symbol now.

### 🎬 Video Station
- **Seek previews.** Hold the pointer over the bar under a video to see a small picture of that moment, with the time and the chapter. Video Station makes them in the background, at the lowest priority, on the graphics card where it can. The Jellyfin apps show them too (Trickplay).
- **Skip intro and Skip credits.** Video Station finds the intro the episodes of a season share by its sound, and the credits at the end, also of films. While they run, a button skips them; at the end of an episode, **Skip credits: next episode** goes on to the next one. Jellyfin apps that skip intros get them as well.
- **Chapters** of a video are marked on the bar and listed in the player.
- **Subtitles from OpenSubtitles.** Switched on in the settings with your own free API key, **Find subtitles online…** in the player looks for subtitles in your languages and adds the one you pick, for everyone who plays that video. It is off until you switch it on. Jellyfin apps now also get the subtitle files beside a video.
- **Watch together.** Open a room from the player and send its link: everyone who opens it with their Ignis account watches the same video at the same place, and play, pause, jumps and the next episode are shared.
- **Your own libraries.** Each account now sees only its own video libraries and those shared with it. **Share…** beside a folder in the settings gives it to the accounts you choose, or to everyone who uses Video Station, to watch only. Search, lists, Continue watching, downloads, Watch together, Drive's player and the Jellyfin apps all keep to this. Libraries you had before are the main administrator's and stay shared with everyone who had Video Station, so nothing disappears; narrow them when you like.
- Fixed: subtitles inside a video file did not show in the player in the browser.

### 📁 Drive
- **Videos through Video Station.** With Video Station installed, a video in Drive opens in its player: files your browser cannot play, such as MKV with HEVC, AVI or WMV, are converted while they play, on the graphics card where there is one. Choose the sound track and the subtitles, also subtitle files beside the video (.srt, .vtt). Drive remembers where you stopped, for your account; for a video in a Video Station library it is the same place Video Station shows.
- **Music through Audio Station.** With Audio Station installed, music plays in a bar at the foot of Drive that keeps playing while you browse, with title, artist and cover. **Play folder** puts the folder's music in the queue, with its subfolders if you like, and a right-click adds songs to the queue. Formats your browser cannot play, such as ALAC, APE or WMA, are converted by Audio Station.
- **Pictures with Photos.** With Photos installed, pictures in Drive get a **Slideshow**, **Details** with the date, camera, lens, exposure and place, **Live** to play motion photos and Live Photos, and **Open in Photos** for a picture in one of your Photos libraries.
- Each app only plays what Drive lets you open. Without them, Drive plays pictures, videos and music as before; share links for people without an account are unchanged.
- **Earlier versions.** When a share is replicated to a linked host, **Earlier versions** in Drive shows a folder as it was in one of the copies kept there, also with what was deleted since, and puts back the files and folders you tick. A file that is there now is kept beside it. You see this only in shares you may change.
- **One access list.** Who may use a share on the network now has it in Drive too, with the same rights, set in one list in the share's editor. What Drive allowed on its own was added to the shares' lists. A share that lets guests in gives nothing more in Drive unless you switch on **Guests' level also applies in Drive for signed-in users**.
- The office editor no longer starts its welcome tour by itself when you open a document; **Help › Show Tour** still has it.

### 🖼️ Photos
- **Smart search.** Describe what you are looking for in your own words, in any language: *dog on the beach*, *Hund am Strand* or *chien sur la plage* find the same pictures. Photos reads every picture once in the background with the Vision Runtime, at low priority, and goes on where it stopped after a restart; the search page shows how many it has read so far. Everything happens on this appliance.
- **Text in photos.** Words on signs, receipts and documents in your pictures are read and found by the search, in Latin and Cyrillic script. A photo's info shows the text read in it.
- **Similar photos.** **Similar** in a photo's view lists the pictures that look most like it.
- **Results best first.** Photos whose name, folder or place has your words come first, then those with the words in their text or caption, then those that look like what you described. A small mark on a picture says what it was found by.
- **Describe photos with AI** (off until you switch it on in the settings): a model of the AI extension running on this appliance, such as Gemma 3, writes a sentence about each photo in your language, which the search finds as well. Online AI services are never used for this.
- **Memories.** Over the timeline, Photos shows what you took on this day in earlier years (1 year ago, 2 years ago ...) and, from December to February, your year in review with your favourites and best rated photos. A tap plays it as a full-screen slideshow. Under the gear, **Tell me when there is a new memory** lets the bell tell you once a day, and email or webhook as you set them up in System › Notifications.
- **Map.** Your photos with a place on a world map, gathered into circles you can click to see the photos taken there. The map comes with Photos and asks no server. **Detailed map from OpenStreetMap** loads OpenStreetMap's map instead; it is off until you switch it on.
- **Duplicates.** Photos finds files that are the same and photos that look alike (saved again, smaller or slightly edited). Pick the one to keep, and the others go into Drive's recycle bin, where you can restore them.
- **Archive.** Archived photos leave the timeline, memories and the map, and stay in albums, folders and search.
- **Locked folder.** Photos you move there are hidden behind a PIN of your own: they leave your timeline, albums, search, memories, the map and everything you share.
- **Ratings and tags.** Stars and keywords a camera or another program saved in your photos are read, and you can change them, also for many photos at once. The timeline and the search filter by rating and tag. Your stars and tags are yours alone; the files stay as they are.
- **Stacks.** A RAW photo and the JPEG your camera saved with it, and the shots of a burst, show as one picture with the number of photos; one click shows them all.
- **Motion photos and Live Photos.** Motion photos from Google and Samsung phones and Live Photos from iPhones move when you point at them, or when you press and hold them in the viewer.
- **Partner sharing.** Give another account your photos to look at, from a date if you like: you pick which of your own folders it sees, your library folders in shares that are yours and the folders your phone backs up to. Other accounts' photos are never part of it, also not for an admin. Your partner sees your photos in their timeline and can switch them off there; what you archived or locked away stays private. You can stop sharing at any time, and so can they.

### 🎮 GPU Support Runtime (new)
- **One extension for your graphics cards.** The GPU Support Runtime takes the place of Intel Compute, NVIDIA GPU and its legacy driver. It looks at the cards in your machine and downloads only what they need: the compute part for Intel graphics and NPUs, the current NVIDIA driver, or the legacy one for older NVIDIA cards. The legacy driver 580 is for GTX 750 to GTX 1080 Ti, TITAN X, Xp and V and Quadro M and P; a computer with an older and a newer NVIDIA card takes it for both. With cards of both makers, you get both parts. If the automatic choice does not work for you, pick the driver by hand on the page. AMD cards need nothing here; their drivers come with the Media Runtime, and the page says so.
- **Your installation moves over by itself** with the update. Settings, the choice of driver and what you switched off stay as they are, and a part that is already current is not downloaded again. If a download fails, what you had goes on working and the page offers to try again; an interrupted download goes on where it stopped.
- **Without internet**, you can download the part on another computer and upload it on the extension's page.
- Fixed: Docker containers with an NVIDIA card failed to start with an ldconfig error.
- Fixed: `docker run --gpus` and GPU reservations in Compose files failed after the NVIDIA driver was installed, until Docker started again.
- **Runtimes in a group of their own.** On the Extensions page, the runtimes that other apps build on are in a group at the bottom, closed until you open it; updates still show on it. If your machine has an Intel or NVIDIA card and the GPU Support Runtime is not installed, the page suggests it once, and you can hide that.

### 👁️ Vision Runtime
- **Smart search and text in pictures** for Photos: a picture and words in a hundred languages compared in one space (SigLIP 2), and text read in pictures (PP-OCRv5). On the graphics card where that is faster, else on the processor. The package is larger because of it, about 630 MB.
- **AMD and NVIDIA graphics cards.** Image recognition for Surveillance, Photos and Documents now also computes on AMD and NVIDIA cards, through Vulkan; until now it used only Intel graphics and the processor. A short test at the first use finds out for each kind of recognition whether the card or the processor is faster, and the page shows the times. **Compute device** lets you pick the card by its name. When a card is given to a virtual machine or fails, recognition goes on on the processor and the page says why.

### 🪪 Single sign-on
- **Sign in to your apps with your Ignis account.** Under **System › Single sign-on**, Ignis becomes the sign-in of other apps that speak OpenID Connect, such as Grafana, Nextcloud, Gitea or Portainer. Add an app with its redirect address, enter the client ID, the secret and the discovery address in the app, and its users sign in with their Ignis account, two-factor sign-in and trusted devices included. The app never sees a password.
- **You decide who may sign in where.** Each app is open to every account or only to the roles and accounts you pick. Every account is asked once what an app may know (name, email address, role), and an app's sign-out can sign you out of Ignis too.
- **Secure by design.** Only the authorization code flow with PKCE, exact redirect addresses, codes that last a minute and work once, signed ID tokens with a key that renews itself every 90 days, and refresh tokens that change with each use. Secrets are kept only as hashes.

### 🌐 Web Station
- **Sign in with Ignis first.** A reverse proxy can ask for an Ignis sign-in before anyone reaches the app behind it, for every account or only the roles and accounts you pick. The app gets the signed-in account in the usual headers (Remote-User and X-Forwarded-User), and /_ignis/logout signs a visitor out of the site.
- **App passwords for apps on a protected site.** A site that asks for an Ignis sign-in can also take app passwords (Basic auth) from apps that cannot sign in in a browser. It is off until you switch it on, works only over HTTPS, and takes only app passwords switched on for **Protected websites** in the account's profile, never the Ignis password. Wrong tries count for the sign-in protection.
- The app behind a protected site no longer receives the visitor's Ignis session cookie.

### 📈 Status Monitor (new extension)
- **Know when something stops working.** Status Monitor checks your websites (the answer, a word on the page, the certificate and when it expires), TCP ports, ping, DNS records, devices on your network (by IP or MAC address, also those that ignore ping), Docker containers, virtual machines and extensions, each as often as you like. A check counts as down only after the retries you set, and you are told when it goes down and when it comes back: under the bell, and by webhook, email or the Ignis app as set under System > Notifications.
- **History and uptime.** Each check shows its recent results, response times, uptime for 24 hours, 7 and 30 days, the last 90 days at a glance and what happened when. **Test** tries a check before you save it; **Check now**, **Pause** and **Resume** are in the list.
- **Public status page.** Off until you switch it on behind the gear: a read-only page for visitors without an account, with only the checks you pick, showing their name, whether they are up and their uptime, never addresses or error messages.
- Every account can look at the checks, their history and uptime. Only accounts with the System permission add, change, pause or delete checks and change the settings; for the others a website's address is shown without user name, password or query.
- The public status page is also at the short address **/status** of your Ignis while it is switched on.
- A website address with a user name and password in it (https://user:password@host/) signs in with them.

### 🔑 Passwords (new extension)
- **A password manager for everyone on Ignis.** Passwords keeps your passwords, notes, cards and files on the appliance, for the Bitwarden apps on phones and computers, the Bitwarden browser extensions, the Bitwarden command line and the web vault at `/vault` on Ignis. Each account has its own vault, encrypted on your device with your master password before anything reaches Ignis, so neither Ignis nor an administrator can open it. Changes show up on your other devices at once. It is Vaultwarden, running on Ignis itself.
- **Nobody signs up on their own.** An administrator invites an Ignis account on the page, with the email address from its profile or another one, and it creates its vault in the web vault or an app. Accounts may also create their own vault if you allow it behind the gear. With the appliance's email set up, invitations are mailed too. A vault of a disabled or deleted Ignis account is disabled, never deleted.
- **Safe sign-in.** Wrong master passwords, admin tokens and two-step codes are slowed down and count for the firewall's protection against guessing, and the last day's failed sign-ins are listed. Vaultwarden's own admin page is behind an admin token of which only a hash is kept; show it or make a new one behind the gear.
- Backup & Sync backs up the vaults, their attachments and the settings. Nothing leaves Ignis by itself: website icons are only fetched when you switch them on.
- **A name of its own.** With Web Station installed, give Passwords its own name such as vault.example.com behind the gear: Web Station makes the website with its certificate, and the web vault and the apps answer there. /vault on Ignis stays.
- **Push to phones.** The Bitwarden apps learn of changes at once when you enter this server's installation id and key from bitwarden.com/host behind the gear. Bitwarden gives them per server, not per person, so one administrator sets them once for everyone. It stays off until you do.
- **Invite by user name.** An administrator picks the account to invite by its user name.

### 🏠 MQTT Broker (new extension)
- **An MQTT broker for your smart home.** Home Assistant, Zigbee2MQTT, Tasmota, Shelly, ESPHome and other devices can now talk to each other on Ignis, through Eclipse Mosquitto. Port 1883, and port 8883 with TLS on the appliance's own certificate; which networks reach it you choose with the adapter chips under Network & Firewall › Access. Home Assistant itself is not part of the extension: it runs as a virtual machine or a container on Ignis, or on another device.
- **Users and topics.** Nobody signs in without a user of the page. Give an Ignis account MQTT access (it can set its own MQTT password on the page; a disabled or deleted account cannot sign in any more), or make a user for a device or app. Each user gets the topics it may read and write.
- **Ignis in Home Assistant.** Switch it on and Ignis shows up in Home Assistant by itself, as one device: CPU, memory, load, temperatures, each disk's temperature and SMART health, the space on each volume, the UPS, which machines, containers and extensions run, the network throughput, and power and energy from Power & UPS, ready for Home Assistant's Energy dashboard. It can also send to the broker Home Assistant already uses. The **?** on the page explains how to add it in Home Assistant.
- **Switches you choose.** Machines and extensions can be started and stopped from Home Assistant only once you pick them, one by one, and only by MQTT users you allow to. A machine is shut down cleanly.

### ⚡ Power & UPS (the UPS extension, now with Energy)
- **One page for power.** UPS is now **Power & UPS**: the UPS this appliance runs on and what it draws and costs, on one page with **Overview**, **UPS**, **Energy** and **Schedule**. It updates in place; you lose nothing.
- **What Ignis draws and costs.** The power now, and the energy per hour, day and month, with the cost at your price per kWh. Measured where the hardware can (a server's BMC, or the UPS: its output counts as the total unless you switch that off under the gear, for a UPS other devices hang on too); otherwise from the processor's and graphics cards' own counters plus an estimate for the rest, always marked as estimated. Without a UPS, pick **No UPS** and the power use is counted all the same.
- **Off and on by itself.** **Schedule** sets when Ignis shuts down (machines, containers and extensions are stopped cleanly first) and when the board's clock switches it on again, with the next time and what the clock really holds, and a warning when something would keep it off. What happens when the power fails, and the order things shut down in, is on the same view.
- The setup asks for your electricity price too.

### 🧩 Hardware support
- **New hardware.** Ignis runs on Linux 6.18.70, with support taken over from newer Linux versions: the onboard Intel network card and the graphics of Panther Lake, with deeper idle states that save power, the Realtek network chips RTL8125K, RTL8125CP and RTL9151A, the USB network adapter TRENDnet TUC-ET2G v2.0, and the NVMe SSD Memblaze PBlaze5, which showed no disk before.
- **More sensors.** Temperatures and fans of boards with the NCT6126D or NCT6122D chip and of the ASRock Z890 Pro-A and B650I Lightning WiFi, and the temperature of more AMD processors.
- **SSD fixes.** The Micron 2200 could return wrong data on some reads, the ADATA XPG GAMMIX S70 BLADE was slow at every synced write, and Samsung 860 and 870 SATA SSDs on AMD controllers ran into timeouts. The Samsung 990 PRO, 990 EVO Plus and PM9D3a can be passed through to a virtual machine.
- **Passthrough.** Devices behind a Pericom PI7C9X2G304 switch get IOMMU groups of their own, and the Intel DG1 and AMD's NPU are no longer reset in a way that hangs them.
- USB network adapters with the RTL8156B chip could show no link; they connect again. The wireless receivers of EWEADN mice and Keychron keyboards work.

### 📄 Documents
- **Text read by PP-OCR.** With the Vision Runtime on, its PP-OCR reads your scans and photos of letters: Latin and Cyrillic writing line by line, without choosing a language, and photos and small print often better than before. Tesseract still reads when the Vision Runtime is off. Choose under **Reads the text** in the settings.
- **PDF/A.** The searchable PDF of a scan or photo is now PDF/A, the format for keeping documents for decades.
- **Better search.** Put words in quotes to find them together, and sort by **Best match**. The search index is rebuilt by itself after the update.
- **Keeping times.** A document type can say how many years its documents are kept. After that they are listed under **Past their keeping time**, or deleted by themselves if you choose so; a document you mark is kept beyond it.
- **Export.** Download the documents of a search, or the ones you marked, as one ZIP with the originals, the searchable PDFs, the text and a list of their filing.
- **Date rules.** A rule can take the document's date from right after words such as "Rechnungsdatum" or "Date of issue".
- **A scan folder per person.** A folder in the inbox named like an Ignis account belongs to that account: what a scanner saves there is that person's.
- Uploads work before an archive folder is chosen: documents are kept in Documents' own folder until you pick a folder in a share.

### 🔗 Several hosts
- **Replication to a second Ignis.** Under System › Link › Replication, choose a share or a virtual machine and a linked host, and it is copied there on a schedule you set: every few minutes, hourly, daily at a time or only by hand. The last copies are kept there, as many as you choose. Only what changed travels: a share file by file, a machine block by block. A running machine is copied as of one moment without stopping it, with its file systems frozen for that moment when its guest agent is installed. The copies go over SSH, encrypted, with a key the other host only lets write copies, and a bandwidth limit keeps them from filling your line. Each job shows its last run and its history, and the bell tells you when a copy fails, by email or webhook too as set under System › Notifications.
- **Start a machine on the other host.** When a host is gone, **Start here** on the host holding the copies makes the newest copy (or an older one) a machine of that host and starts it, and **Make writable here** copies the copy of a share in full into the shares there, showing its progress, and shares it; the copies kept stay as they are. This never happens on its own: it is refused while the machine still runs on its host, and while that host cannot be reached only after you confirm it is down. The first host then pauses the replication and does not start its own copy again, also after a restart.
- **Fail back.** **Fail back** copies the machine or the share back while it keeps running, stops it, copies the last changes and puts it in place on the first host, which starts the machine and goes on replicating. A machine that does not shut down within three minutes is powered off only if you switch on **Power off if it does not shut down in time**. What the first host had is kept beside it for 14 days and then deleted; the bell tells you when it is kept, the day before and when it is gone.
- **All your hosts at a glance.** System › Link › Hosts shows each linked host with its version and whether an update is out, how many machines run, its free space and what System Health finds there. **Check for updates** asks it to look now, and its machines can be started and stopped from here. Each host checks these against its own account of your name.
- **Open the other host signed in.** **Open** takes you to the other host's interface already signed in, as your account of the same name there, if that account may change its settings. Its second factor is not asked again if you signed in here with one, or if your account has none on either host; otherwise you see its sign-in page.
- Fixed: a machine protected by high availability was copied to its standby only once; every later copy failed.
- **Manage your other hosts from one Ignis.** Pick a linked host in the list on System › Link › Hosts, or press **Manage** on it: install its system update and follow its progress, restart it or shut it down, install, update, start, stop and remove its apps, start, stop and reset its machines, LXC and containers (**Console** opens it signed in on that page), restart its services, read and dismiss its alerts and System Health warnings, run its scheduled tasks and read its system log. The other host does each of these itself, as your account of the same name there and only with that account's rights; your account has to be an administrator on both. Restart, shut down and the update ask for your password first, or the code of your second factor when you have one. **Activity** lists everything asked both ways, and both hosts write it to their system log.
- **DSM boxes beside your Ignis hosts.** **Add a DSM box** on System › Link › Hosts takes the pairing code from Arc Control 5.1.19 or later (Fleet, Share this box) and shows the box with its DSM and loader versions, waiting updates, disks with their temperatures and health forecast, volumes and System Health, with **Open** into Arc Control and **Check for updates**. Only the box with the certificate in the code is accepted. The other way round, **Share with Arc Control** makes a code for this host, so Arc Control 5.1.25 or later shows it in its Fleet; **Revoke** takes that back.
- **Replication as a complete backup.** Besides shares and machines, a replication job can now copy **the settings of this host** (the file System › Backup & move downloads) and **an app's data** (apps that support it, such as Passwords and Git Server), with the versions you choose to keep. **Restore** gives an app its data back from a copy. **Restore files** browses a copy of a share and puts the files and folders you pick back where they were, keeping a file that is there now beside it; the share itself stays as it is. Only what your account may see in that share can be browsed.
- **Settings onto a new box.** **Settings from a linked host** on System › Link › Replication lists the settings copies a linked host keeps, also those of another host, and fetches one into System › Backup & move, where **Move to this machine** applies it. Secrets travel along when the job has a passphrase; without one, the restore dialog lists what you have to enter again.
- Fixed: after **Move to this machine**, the links of the new box to other hosts stopped working and had to be made again.
- **Links move with the settings.** A settings file protected with a passphrase, from System › Backup & move or from a replication job for the settings that has one, now also carries the links to your other hosts. After **Move to this machine**, also onto hardware with another TPM, the new box takes the old one's place: the linked hosts, replication and DSM boxes go on working. Without a passphrase the links stay behind, and Backup & move says which hosts to link again.

### 🛡️ Network & Firewall
- **A built-in AI judges unusual traffic.** Each finding now gets a verdict at once: **Harmless**, **Unclear** or **Threat**, with the reasons and what Ignis recommends. It happens on your device, without an extension and without the internet. By default Ignis only recommends; if you like, let it block attackers from the internet or cut devices off. Guessing passwords from the internet is never judged harmless, and it is a threat when it keeps going or tries several services.
- **Fewer notifications.** What Ignis judges harmless stays on the **Protection** page and no longer rings the bell. Unclear findings and threats still do.
- **A harmless address is unblocked again.** With **Block automatically**, Ignis blocks a flood of connections at once, before it can know what they are. When they turn out to be harmless, a phone uploading its photos for example, Ignis now lifts that block by itself after a few minutes, and the finding and the bell say so. If the address comes back within a day, it is checked first instead of blocked right away. Threats and unclear findings stay blocked, and so does everything you blocked yourself.
- **Look at all traffic.** New switch under **Protection**, off by default: the built-in AI then watches every place your devices connect to, not only what the rules found unusual. It can notice what is too slow for the rules, such as regular contact with a suspicious server, slow password guessing or data leaving bit by bit. For the first day it only gets to know the usual connections. Suspicious ones are listed, only a clear threat rings the bell, and it never cuts a device off by itself because of this.
- **It learns from you.** **This is normal** on a finding of one of your devices also teaches Ignis: similar findings are judged milder on that device. **Learned from you** lists each one, and you can take it back.
- The **AI extension** stays available as the judge of unusual traffic. If you had its review switched on, it stays as it is.
- **Router self-check: no false alarm after a start.** Right after Ignis starts, or after a change, a service that is still coming up (AdGuard Home or the DNS of a network, the DHCP server, a network's address, the routing) shows as **Starting…** instead of **Problem**, rings no bell, and the card checks again by itself when its time is up. For DNS the check waits for the service that really answers there, AdGuard Home included, and asks again before it reports nothing answering. A service that is still down after that shows as a problem as before.
- Fixed: a network port set to a fixed address could still take a second address and a default route by DHCP, on a router from its own DHCP server.
- **Rules for Ignis's own ports.** If you add a firewall rule that blocks a port Ignis needs itself, such as the web interface or SSH, or an address on all ports, the page now tells you under the rule that Ignis's own ports stay open on home adapters, and where you limit who gets in.
- The notes of the two firewall rules every Ignis starts with show in your language.
- Fixed: in a narrow window and on a phone the fields of a firewall rule were too small to use, the note most of all.
- Fixed: an adapter with a fixed IPv4 address could also ask for an address by DHCP while IPv6 was on, and so get a second address or a second default route.

**How good is the built-in AI?** Measured on 115 findings it had never seen, 70 attacks and 45 harmless ones:
- **Attacks:** it calls 59 of 70 a threat, fixed rules 49. It called none of them harmless; the other 11 are listed as **Unclear**, for you to decide.
- **False alarms:** it calls 3 of 45 harmless findings a threat, fixed rules 24.
- **Speed:** a verdict takes far less than a millisecond, also on a small Intel N95. A language model (gemma3:4b in the AI extension) took about 6.5 seconds and raised as many false alarms as the fixed rules.

**What does Look at all traffic add?** It finds slow attacks that the rules nearly always miss:
- **Guessing passwords or looking for victims, a few tries a minute:** all of them found, before almost none.
- **Data leaving over hours or days:** 99 % found, before 13 %.
- **Regular contact with an attacker's server:** 56 % found with real malware and 83 % in simulations, before none.
- **False alarms:** none in 562 days of ordinary traffic from 24 devices.

Except for the real malware these attacks were simulated, so expect somewhat less in practice. A single connection that stays open for hours is not noticed. Updates, good passwords and backups stay just as important.

### 💾 Backup & Sync
- Fixed: Backup & Sync came without Ignis Recovery, so a system backup of a computer offered no recovery stick or CD to download and network boot had no recovery to start.

### 💻 Virtual machines
- **Console:** the Ctrl+Alt+Del button works again when the Display Runtime is installed, and on a phone its buttons no longer run off the screen.
- Fixed: the list of machines could take 5 to 13 seconds to appear when guests did not answer, for example while they were still starting. It now shows right away, and the CPU figure a moment later.
- Fixed: a machine with a passed-through device that the host still used failed to start with a bare QEMU error. It now says which device is still in use by the host and that you hand it over under Virtual Machines › Host devices.
- Fixed: a machine on the NAT network, most often one with a TPM, very rarely failed to start (about 1 start in 150). With autostart it then stayed off.
- **Passed-through devices after a restart.** A machine with a passed-through device takes it over by itself when it starts, also by autostart after Ignis restarted, once someone with the passthrough permission has given that device to virtual machines. A device the host still needs, such as the controller of your data disks or the network adapter you reach Ignis through, is refused with the reason.
- **NVIDIA cards while they are in use.** You can give an NVIDIA card to a virtual machine while Vision or an AI model computes on it: they let it go within seconds, carry on without it, and use it again once you take it back. If another program still uses the card, Ignis names it instead of waiting forever.
- Only accounts with the passthrough permission may add, change or remove a machine's PCI devices.
- **SR-IOV removed.** Host devices no longer splits graphics or network cards into virtual functions (Shared parts). A machine that used one starts without it and says so in the bell and in its settings: choose passthrough of a whole device, a virtual GPU or a virtual network adapter instead.

### 📦 Containers and extensions
- Fixed: the Containers list showed no address for a running LXC container.
- Fixed: when a graphics card's driver cannot start, the Extensions page now says why.
- Fixed: upgrading an extension such as Git Server or Web Station could report "Install failed" although the upgrade had worked.
- **Runtimes stay while they are needed.** Media Runtime and the other runtimes can no longer be uninstalled while installed extensions need them; the Extensions page names those extensions.
- Fixed: cloning an LXC container that has a fixed address gave the clone the same address. The clone now gets its own address by DHCP.
- Fixed: a fixed IPv6 address of an LXC container did not stay, and on AlmaLinux and other images with NetworkManager a fixed address left the container without a network. A clone now also gets its own host name.
- Fixed: LXC containers created after the web server had been restarted from an SSH session did not start.
- Fixed: a certificate from Let's Encrypt requested from an SSH session could fail, and its renewals after it.
- Fixed: the Git Server answered every request with an internal server error, on its page, in the browser and for Git over HTTPS.
- Fixed: right after a system update, an extension could be replaced by a much older version when the new release list could not be reached yet. It now stays as it is until a version that fits is there.

### 🖥️ Interface
- **A new layout in columns.** The menu on the left lists the pages, a second column beside it the parts of the page you are on, with a short status such as On, Off or a count, and the rest of the width belongs to the page. A search field on top of the menu finds pages and their parts. A page with only one part has no second column, also for an account that may see only one part of it.
- **On the phone** you go step by step, from the sections to a page's parts to the page itself, and back with the back button or a swipe from the left edge.
- **Every page and every part has an address of its own**, for bookmarks and for reloading where you are.
- Machines, LXC and containers are listed in the second column with their state, and the one you pick opens beside it with its views, such as **Overview** and **Screen**.
- **CPU and memory at a glance.** A running machine or container now always shows both rings, CPU and memory, in the list and on its card. A value that is not measured yet, or that the guest does not report, is an empty ring that says so when you point at it, and the CPU figure comes within seconds of opening the page. **New machine** and **New container** now sit top right on the page with its other buttons.
- **Navigation in desktop windows.** In the desktop layout every window of a page with several parts now shows its list on the left, as the classic layout does: the machines with All machines and the search, the settings pages of System, the parts of Storage or Network. A smaller window shows the icons alone, a narrow one shows the list and the page one after the other with a back button.
- **A clearer mark for where you are.** In the menu on the left, in the list next to it, on a tablet and on a phone, the selected entry now has its icon filled in its colour on a slightly raised row, instead of a line down its left edge. Machines and containers in the lists have their icon too. Coloured edges and corners now always mean a status.
- **Calmer status corners.** The coloured corner on a card now only shows the state of something that runs, such as a machine, a container or a service, or something that needs your attention. Plain on/off settings and rules no longer get one, as their switch already says it: the API access card, the clock, the services under Sign-in protection (each shows a small On or Off pill instead), the filing rules in Documents, series rules and sources in Live TV, and conversion rules in Drive (a small Off pill on what is off).
- **Restart services on a schedule.** Schedules has a new task, **Restart services**: pick system services such as SSH, the file shares, the firewall or the Docker engine, and your apps, from one list with a search. Apps that build on a picked app are restarted with it, in the right order, and the web server is only reloaded, last, so open pages stay signed in. What is not running is left alone unless you switch on **Start what is not running**. Each run lists every service as restarted, failed with the reason, or skipped, **History** keeps the last ten runs, and a failure shows in the bell.
- **Benchmark: submitted results name Ignis as the system.** The entry now carries the line "OS: Ignis HV" with the version, as the Benchmark page shows it, instead of calling it DSM.
- **Benchmark: why a graphics card gave no result.** When the GPU test cannot run on a card, the benchmark now says why in a few words: no GPU device because the driver is not loaded, no render device, no permission on the render device, GPU firmware not loaded, VA-API not available, or the encoder failed. When an extension is missing it names it as the Extensions page does, for example **Media Runtime missing**. The page shows these in your language. The system row that said DSM is now called **OS** and shows Ignis with its version.
- **Menus with the keyboard.** The menus behind right-click and the "..." buttons can be used with the arrow keys, and Escape brings you back to where you were.
- Fixed: a long title ran out of a small dialog and pushed the close button under it.

### 🗄️ Storage
- **Data volume check at start.** When the data volume's file system has recorded errors or was not shut down cleanly, Ignis checks and repairs it before mounting it, and tells you in the bell, by notification and in the log. A healthy volume starts as quickly as before.
- Fixed: erasing a disk was always refused.

### ⚙️ Settings backup
- **All secrets travel with a passphrase.** A settings backup with a passphrase now carries every sealed secret, such as certificates, SSH host keys, app passwords and the extensions' passwords and keys, and the machine you restore it on seals them with its own key. Without a passphrase, the restore lists what you have to enter again.
- **Move or Copy.** Restoring a backup from another machine asks whether this machine takes the other one's place (**Move**) or becomes a second machine with the same settings and an identity of its own (**Copy**), so the two can be linked afterwards.

### 🔒 Security
- **Every secret sealed, and locked to your hardware.** Ignis now keeps every password, token and key it stores sealed with one key of its own: the email password, the dynamic DNS password or token, the notification webhook, the API token, WiFi passwords, the secrets of linked hosts, the BMC password, two-step sign-in codes and container registry logins, the single sign-on signing key, the web certificate's key with the local root and the Let's Encrypt account, the SSH host keys, and in the extensions the keys and passwords of VPN, Backup, Cloud Sync, Sync, Drive, Web Station, UPS, SNMP, SAN, AdGuard, Remote Desktop, Download Station, Audio Station, Video Station, Documents, Calendar & Contacts, AI, Surveillance, Git Server, Status Monitor, MQTT and Live TV, Web Station's DNS, DKIM and site certificate keys, Webmail, Live TV's playlist addresses and the Surveillance alert webhook. Programs that can only read a file get theirs in memory, never on the disks. On a machine with a TPM 2.0 that key is kept in the TPM, so a copy of the disks or of a configuration backup can no longer open any of them on another machine. Everything you stored before is sealed by itself at the first start after the update, without losing a value. Firmware and system updates do not affect it. If the TPM is cleared or the disks move to other hardware, Ignis stays reachable: it makes a new web certificate and new SSH host keys by itself, and the bell and the Users page list what has to be entered again, **Reset app passwords** under Users starts over, and System › Backup & move says the same before you move. Machines without a TPM keep the key on the data volume as before. If you go back to 26.12.20, that version cannot read what is sealed: sign in with a recovery code instead of the app's code, and Git Server, Backup & Sync, Ignis Sync and Remote Desktop do not start there. Nothing is lost: everything works again once you return to this version.
- **Fewer services running.** An unused TFTP server that listened on every network and accepted uploads no longer starts; network boot keeps working as before. Unused start scripts are gone too, so System › Services no longer lists a "dnsmasq" that never ran, nor Cron, which nothing in Ignis used. **Start** on a service that is already running simply says so.
- **The terminal in the browser is only yours.** While a terminal was open under System › Terminal, any device that could reach Ignis on the network could open the same root shell without signing in. It now has no network port of its own: it is reached only through the web interface, at a secret address made for your session. It ends when you close it, sign out or lose the permission, ten minutes after its last browser went away, and after eight hours at the latest. If other people or guests use your network, install this update soon.
- **Game Servers: a password of its own for every server.** The remote console (RCON) of many games came with the password CHANGE_ME, and its port was open to the whole network. A new server now gets a random RCON and admin password, which you find in its settings, and other devices reach the RCON port only when you switch that on there. A server you already have keeps its password and its open port: if it still has the default password, its page tells you and sets a random one with one click. Close the port in its settings if you do not use it from other devices.
- **Your sign-in stays out of web addresses.** The key of your session no longer appears in any address the interface or an extension opens; it travels in a header instead. A reverse proxy in front of Ignis that logs addresses no longer logs it. Downloads, pictures, music and videos get an address of their own that opens only that one file, for a limited time, and stops working when you sign out.
- Fixed: signing in to a container registry in your profile saved the wrong token, so pulling private images failed. Enter the token once more after the update.

## 26.12.20

*2026-12-20*

### 🌐 Network
- **Bonds and VLANs in a section of their own.** Under Networks, **This appliance** now lists only the hardware: network adapters, WiFi cards and USB adapters. Bonds and the VLANs of this appliance have their own section, **Bonds & VLANs**, between it and Virtual networks. A bond's card shows its address, its mode, its members with their link and speed, and the virtual network bridged to it; a VLAN's card names the adapter it runs on. **New bond** and **New VLAN** in the section's header start the same dialog as New network.
- **Change a bond's mode.** A bond's mode can now be changed after it was made, under **Bond mode** in the bond's settings. Each mode says in a line what it does and whether the switch has to be set up for it (802.3ad, balance-rr, balance-xor and broadcast need grouped ports on the switch; Active/backup, balance-tlb and balance-alb do not). balance-tlb and balance-alb rewrite MAC addresses, so with a virtual network bridged to the bond you get a warning to use Active/backup. The bond pauses for a moment while its mode changes; when your browser reaches Ignis through the bond, you keep the new mode within 90 seconds, or the previous one comes back by itself.
- **Bonds: their adapters show as members, not as missing.** The adapters of a bond (for example eth2 and eth3 in bond0) were listed under Networks as "not present" with a warning. They now appear with the other adapters, each marked "in bond0", and the bond's card lists them with their link and speed. An adapter that is really gone still shows the warning. The bonding driver's control file no longer shows up as an adapter called "bonding_masters", on the Networks page, in the monitor, the firewall, the router, DHCP and the extensions that list adapters.
- **Network for machines on large servers.** On a server with many PCI devices (a dual Xeon has over 300) the setup of a network for machines stayed on "Loading", because reading the hardware took longer than the page waited. It now takes a fraction of the time.
- **"Default route" instead of "Internet" in an adapter's settings.** The switch that picks the adapter for the default route was labelled "Internet", which was easy to misread. It is now called **Default route**: traffic to addresses outside the local networks leaves through that adapter, and the firewall and DNS stay as they are.
- **Bonds keep the mode they were saved with.** A bond named bond0 could come up in balance-rr although it was saved as Active/backup, because the bonding driver made a bond of its own when it loaded. Ignis now starts every bond in its saved mode and corrects one that runs in another.
- **Bond members no longer get their own address.** The adapters in a bond could still ask the DHCP server for an address of their own (with a route past the bond) or show a 169.254 address. They now leave addressing to the bond.

### 🖥️ Hardware
- **CPU power on all machines.** The watts the processor draws (the CPU pill on the Monitor and the CPU page, and the CPU power series in History) never showed, because the kernel lacked the driver for the processor's energy counters. They now appear on Intel processors from Sandy Bridge on, on AMD Ryzen, EPYC and Hygon, and on the newest Xeons. Ignis only reads them and never sets a power limit.
- **Performance and efficiency cores on the Monitor.** On a hybrid processor (Intel Alder Lake and newer, such as a Core 3 304 with 1 P and 4 E cores) the Monitor's CPU card shows a "1P | 4E" pill next to the processor's name, P in blue and E in green, counted per core and not per thread, and every processor tile carries a small P or E. The CPU page and the core picker of a machine mark them the same way. Processors with only one kind of core show nothing extra.
- **Server fans and sensors from the BMC.** On servers whose fans are run by a BMC (Dell iDRAC, HPE iLO, Lenovo XCC, Supermicro, ASUS ASMB and other IPMI boards), Ignis now reads the BMC's sensors: fan speeds, temperatures, power draw, power supplies and voltages. Where the firmware announces a BMC it is read directly inside the server over IPMI, without any setup; otherwise you can connect it over the network with Redfish under System › Tuning › Fans (the gear): its HTTPS address, a user name and a password, which stays on the appliance and is never shown again. A read-only BMC user is enough, and if the BMC has its own certificate, **Test** shows its fingerprint so you can compare and trust it. Ignis only reads: it never changes a fan mode or anything else on the BMC. The values are marked **BMC** and appear on the Monitor (BMC temperatures with the others, and a new Server management card), on System › Tuning › Fans, in History, in System Health, in the monitoring API (a new **bmc** function, for Home Assistant and Prometheus) and in the SNMP extension (**bmc-sensors**). A sensor the BMC calls critical, such as a failed power supply or a stopped fan, raises an alert, and so does its return to normal. While the BMC's fans are read, a sensor chip that reads 0 RPM on every fan is no longer shown and raises no fan alert, since its fan headers are wired to the BMC; a chip with a fan turning stays visible, also on workstations whose fans sit on the board's own sensor chip next to a BMC. Readings no sensor can give, such as a fan at millions of RPM, are left out.
- **Tuning, as in Arc Control.** The processor's settings and the fans are together under System › **Tuning**, in two views: **CPU** (clock control, policy or governor, energy preference, turbo, lowest and highest clock, and the cores) and **Fans**. The processor's readings moved to the Monitor's CPU card: who picks the clock with its energy preference or governor, whether turbo is on, the rated clock and **Frequency statistics**, next to the power it already showed. What is left on System, the virtualisation, security and memory settings, is now called **Kernel & memory** (it was CPU & memory). Who may see and change what stays as it was, and links to the old Fans page open Fans under Tuning. In Dynamic mode the policy now comes first and the energy preference second: under **Always Performance** the energy preference is greyed, with a line saying it only applies with **Follow the energy preference**.
- **Fans that follow the disks.** Under System › Tuning › Fans, a fan can follow **Disks – the hottest**: the hottest of the disks you check, or of all disks when none is checked, each shown with its current temperature. No disk is woken for it: the readings are the ones Ignis already takes once a minute. When all chosen disks are asleep, the fan runs at the curve's lowest point; without current readings it follows the hottest sensor, and the page says so. Fans set up before keep what they follow.
- **Three more CPU settings under Tuning, as in Arc Control.** **Threads online** sets how many of the processor's threads run (fewer save power and heat), physical cores first or both threads of a core together; CPU 0 always stays on. **Update interval** sets how often schedutil may change the clock (Responsive 2 ms, Balanced 10 ms, Power Save 20 ms or the kernel's own), shown in Classic mode with schedutil. On processors with performance and efficiency cores, **Workload cores** puts extensions, Docker containers, media transcoding, backup and sync, and Ignis's own background services on the P or E cores; virtual machines keep the cores chosen in their own settings. All three are kept and applied again at every start.
- **Monitor: disks in order and as a tree.** The Storage card lists the disks by name, NVMe first (nvme0, nvme1, ...) and then sda, sdb, ..., and shows what is on each disk as a tree under it, with lines as in Arx's System Info. A RAID array lists its disks in the tree above the volume on it. The Temperatures card uses the same order: the processor first (package, then the cores), then the disks, then the other sensors, a server's BMC last.
- **Monitor: Standby and Shared for integrated graphics.** An Intel graphics chip that is idle (for example one run by the xe driver) now shows **Standby** for its load and clock instead of a dash and 0 MHz, and an integrated GPU shows its memory as **Shared** (it uses the system's memory) instead of a dash, as Arc Control does.
- **Balanced Performance marked as the default.** In the energy preference lists, Balanced Performance, which Ignis sets in Dynamic mode, is now marked as the default.
- **Benchmark: no score from a clock it cannot trust.** The benchmark checks its CPU timing against clocks that do not depend on the kernel's measurement, as Arc's benchmark does. A run whose timing cannot be trusted says so and is not submitted, and without a result from its main CPU test there is no CPU score.

### 🖥️ Interface
- **Pages load faster on large servers.** On servers with many processor threads, disks or PCI devices, Storage, the CPU settings and the hardware lists of a machine's settings open in a fraction of the time they took, because Ignis reads the hardware with far fewer steps. What the pages show is unchanged.
- **Load as rings, without the Live stats switch.** The cards of running machines, LXC containers and Docker containers show their CPU and memory load as rings at all times, so the **Live stats** switch and the extra row of figures under each card are gone.
- **Memory in GB.** The memory of a virtual machine and the memory and swap of a container are now entered in gigabytes, with decimals (for example 0.5 or 1.5), and the hint reads "Up to 374.5 GB; 372.3 GB free on this host". Existing values stay exactly as they were. Game Servers takes its memory limit in GB too, Mail its mailbox quota, and update leftovers and Docker image sizes show in GB once they are large enough.
- **Change or eject the ISO of a running machine where you see it.** A running machine with a CD/DVD drive now has a disc button on its card, and its menu has **Change ISO…** and **Eject ISO** (Eject ISO takes the disc out at once when only one drive has one). The card shows which ISO is inserted, and the file picker opens in the ISO folder. The guest keeps running, and the next start has the same disc. Only .iso files from a storage volume can be inserted, so a link named .iso that leads to a virtual disk, a folder or a device is refused. A drive added after the machine started, or a drive the guest holds locked, now gets a message that says so.
- **Security card: the vulnerability list behind Details.** On System, the Security card shows how many CPU vulnerability checks there are and keeps anything still vulnerable in view in amber; the full list opens under **Details**, so the card no longer towers over its neighbour.
- **Install Ignis as an app.** Chrome and Edge now offer **Install** for Ignis. Installed, it opens in a window of its own without the address bar, with the Ignis icon in the taskbar or start menu, and machine consoles open as windows of the app. The browser offers this once it trusts the appliance's certificate (Let's Encrypt, or this Ignis's own certificate authority installed on your computer); until then, Chrome's **Create shortcut** with **Open as window** gives the same window with any certificate.
- **Consoles inside Ignis.** Under the gear of Virtual Machines, **Open consoles inside Ignis** opens a machine's screen in a window inside the page instead of a browser window of its own. Drag it by its title bar, resize it at its edges, maximise it, or open several side by side; the one you click comes to the front, and its place and size are kept in this browser. The keyboard, Esc included, goes to the machine only while you work in its screen, so the rest of Ignis stays usable beside it. The console's toolbar is the same, with a new **Full screen** button (also in the separate window). The setting is off by default, so consoles keep opening in their own window until you turn it on.
- **More room on phones.** On a phone the whole page now scrolls instead of a box inside it, so Safari and Chrome tuck their address bar away and the page runs on behind it. The top bar stays at the top, and the menu and dialogs work as before. Remote screens (Remote Desktop, Web Browser, Windows Apps, Android Apps, Local Desktop) and the AI and Chat pages keep their own scrolling. A tap outside a text field now closes the keyboard, and the round menu button steps aside while you type.

### 🖥️ Machines
- **Intel iGPU passthrough without Code 43.** An Intel integrated GPU (00:02.0) passed to a machine now gets the setup its driver needs: it sits at the guest address 00:02.0, as on real hardware, and gets a copy of the host's OpRegion. Under the device in the machine's **Passthrough** tab you find **Intel iGPU mode (OpRegion)**, on by default, and an optional **Option ROM** file. With UEFI, the machine's firmware now puts the OpRegion and the iGPU's stolen memory in place itself (both the normal and the Secure Boot firmware), so a Windows guest needs no ROM file for that. A ROM with Intel's GOP for your iGPU generation (for example the ARL/MTL file of the intel-igpu-passthru project for Arrow Lake and Meteor Lake) is only needed to see the firmware screen on the iGPU before Windows has loaded its driver; put it in an ISO folder or on a storage volume and pick it there. Ignis ships no ROM, because Intel's GOP may not be passed on. With the i440fx chipset there is also an **LPC bridge** switch. Other graphics cards are passed through as before.
- **A calmer machine editor.** The settings of a virtual machine are grouped in tiles with an icon each: **System** (guest OS, name, description, architecture), **Processor**, **Memory** and **Firmware & security**, two side by side on a wide screen; the Display tab has **Console** and **Display adapter**. The tabs carry icons, and the guest OS, firmware and TPM show theirs in the list. The explanations under every field moved behind a small info icon next to its name: point at it, or tap it, to read it. Only the memory line ("Up to ... free") and warnings stay in view. The dialog's header has one set of buttons: **Extended settings**, **Start automatically**, **?**, **Cancel** and **Save**, without the extra close button.
- **Calmer container editors, as the machine editor.** The settings of a Docker container and of an LXC container are grouped in tiles with an icon each, two side by side on a wide screen: for Docker **Container**, **Image** and **When the host restarts** on General, and **Resources**, **Network**, **Program**, **Devices** and **Permissions** on Advanced; for LXC **Container**, **Image**, **Security** and **Autostart** on General, and **Processor**, **Memory** and **Root filesystem** on Resources. The tabs carry icons. The explanations under the fields moved behind a small info icon next to their names (point at it, or tap it), and the longer texts of a tab behind the **?** in the header; warnings, such as the one for Privileged, stay in view. The restart choices show the line for the one you picked. Both dialogs have their buttons in the header (**?**, **Cancel**, **Create** or **Save**), without the extra close button. A Docker container's memory limit is now entered in GB with decimals, like the other memory fields; an existing limit stays exactly as it was. Every setting works as before.
- **UEFI variables and TPM stay with the machine's disks.** A UEFI machine's variables (its boot entries and Secure Boot keys) and its TPM were always kept on the data volume, even when all of the machine's disks are on another storage volume. They now live in the folder of the machine's first disk when that disk is on a storage volume, and on the data volume only for machines whose first disk is there. Existing machines move them by themselves at their next start, and again whenever their disks move to another volume; if a move does not succeed, the machine goes on using them where they are. Deleting a machine removes them wherever they are, a clone gets a copy of the variables, and an OVA export or scheduled backup now carries them, so a UEFI machine imported from it on Ignis boots with its own boot entries and keys.
- **Only reachable addresses on a machine's card.** A guest's card lists only the addresses you can reach it at from outside: no longer the bridges of containers, VMs and VPNs inside it (such as Docker's 172.17.0.1, Tailscale or ZeroTier), loopback or 169.254 addresses. The addresses are part of the one pill with the guest's name, separated by a thin line.

### 💾 Storage
- **Drag and drop on the Storage page.** Drag files from your computer onto the file list to upload them into the folder you are in, or onto a folder's row to put them in that folder; several files go one after the other, and the list shows where they will land while you drag. Upload now works in every folder of your volumes, not only in Disk images and ISOs, and **Upload** takes several files at once. **New disk image** makes the disk in the folder you are in. Folders themselves are not uploaded here (Drive takes whole folders). A file let go anywhere else on the page is no longer opened by the browser.
- **No virtual disks in the ISO folder.** The ISO folders, on the data volume and on each storage volume, are for install images only: Ignis no longer creates, uploads, converts, copies or moves a virtual disk into one, nor renames a file there into a disk, and says why. Disks that are already there keep working.

### 🧩 Extensions
- **Web Station with PHP 8.6.1.** Web Station now brings PHP 8.6.1, which includes the latest security fixes.
- **Drive: drop files onto a folder.** Files and folders dragged onto a folder's row in Drive now go into that folder, and the row lights up while you drag.
- **SNMP, a new extension.** Home Assistant, LibreNMS, Zabbix, PRTG and other monitoring tools can now read Ignis over SNMP: load, memory, disk space, network traffic, CPU and disk temperatures, disk health and the number of machines, and the UPS of the UPS extension as the standard UPS-MIB (battery charge, minutes left, load, voltages, on battery or not). It is read-only, answers only on the adapters you pick (never on an internet adapter), and the firewall opens UDP port 161 on those adapters only. Sign in with SNMPv3 (SHA-256 and AES) or a community of your own, made at random when you install it. **Copy the sensors** gives ready-made entries for Home Assistant's configuration.yaml, and the help lists the UPS values' OIDs. Reading the values never wakes a sleeping disk. For the UPS alone, Home Assistant's NUT integration with the UPS page's NUT server stays the simpler way.
- **Intel Compute: OpenCL and Level Zero on older Intel graphics too.** Besides Tiger Lake and newer, the extension now brings Intel's compute runtime for Broadwell, Skylake, Kaby Lake, Coffee Lake, Comet Lake, Apollo Lake, Gemini Lake, Ice Lake and Elkhart Lake graphics (Gen8 to Gen11), so OpenCL programs such as FFmpeg's OpenCL filters (HDR tone mapping) work on them as well. Each graphics card is driven by the one runtime made for it. Update it with this release.
- **Git Server: sign in with your Ignis account, and choose where the repositories live.** There are no separate Git accounts any more: opening the Git Server signs you in with your Ignis account, and Git over HTTPS takes your Ignis name with an app password for **Git over HTTPS** that you make in your profile (access tokens from the Git Server still work; your Ignis password itself is not taken there). Each account sees its own repositories and those shared with it, anyone who may open the Git Server can use it, and those who may manage services are its administrators. Git accounts made before keep their repositories and are linked to the Ignis account that made them; their own passwords no longer work. In the setup or under Settings you can now pick the folder for the repositories, on any volume with Unix permissions; the Git Server moves them there, checks the copy and starts again, and goes back if anything fails. Needs this Ignis release; update the extension to 1.1.0.
- **NVIDIA GPU and NVIDIA GPU Legacy: Docker containers with the GPU start again.** `docker run --runtime=nvidia` (and `--gpus`) stopped with "error opening host ldconfig: open /sbin/ldconfig": the program that tells a container where the driver's libraries are was missing on Ignis. Both extensions now bring it, and they also describe the cards for Docker's own GPU option, so `--device nvidia.com/gpu=all` works too. Update both extensions with this release.
- **Arx: "Arx Loader", written like "Arc Loader".** The Arx extension's page, its messages and the description of new machines now say **Arx Loader**, the same way Arc says **Arc Loader**.
- **AI: calmer settings, as the machine editor.** The engine settings are grouped in tiles with an icon each, **Computing**, **Memory** and **Service**, two side by side on a wide screen; the API settings have **For apps** and **Network**, and the chat settings **Instructions**, **Answers** and **Web search**. The explanations under the fields moved behind a small info icon next to their names: point at it, or tap it, to read it; warnings stay in view. The tabs carry icons, and the protocol of an endpoint, the compute backend and the search engine show theirs in the list. The dialogs for the chat settings, a token and web search have their buttons in the header, without the extra close button. Every setting works as before, and saved API keys are still never shown.

## 26.12.17

*2026-12-18*

### 🔒 Security
- **Linux kernel 6.18.68**, which brings about 2,270 fixes since 6.18.65, among them security fixes in BPF, TCP and IPv6, netfilter, KVM, vhost, io_uring, the SMB client and server (ksmbd), Btrfs, XFS and ext4, WiFi (mac80211) and USB, and fixes for Intel's xe graphics driver. The extensions with drivers of their own (NVIDIA GPU, NVIDIA GPU Legacy, WiFi, Live TV) come built for the new kernel; update them together with Ignis.

### 🌐 Network
- **Bandwidth & priority.** A new pane under Network & Firewall keeps your line responsive while it is full: turn on **Shape this adapter** for the adapter to your modem or router and enter about 90 % of the upload and download speed your provider gives you, with the connection type (fibre or Ethernet, cable, VDSL). Below it, **Priorities** lists kinds of traffic in order of importance: telephony, video calls, games, TV & IPTV, web, and downloads, backup & sync below **Everything else**. Drag an entry by its handle or move it with its arrows, switch entries on or off, and add your own by ports, a device (IP or MAC address), a virtual machine or a running service such as an extension or a Docker app. A change is in force at once, also for connections already open, and covers Ignis itself, its machines and, in router mode, every device of your local networks. The card shows per direction how much each priority sent and dropped. Shaping is off until you turn it on.
- **MTU per adapter and network.** Each adapter, bond, VLAN and virtual network has an **MTU** section: 1500 bytes as before, or larger, for example 9000 for jumbo frames, up to what the adapter's driver takes. A network's MTU is also set on its ports and the machines' connections to it, and a VLAN can be at most as large as its adapter. The setting is kept and comes back after a restart.
- **Loop protection.** A cable plugged into two ports of the same network makes packets circle without end. Each network bridged to an adapter now has **MTU & loops**: Ignis watches for a loop and tells you under the bell. On request it also takes the port the loop came in through out of the network (never the uplink) until you let it go or for 30 minutes, and it can run the spanning tree protocol (STP) together with your switches.

### 🖥️ Interface
- The page you are on in the sidebar keeps the normal colour of its name, and the mark at its corner now has the colour of its section (blue in Files, amber in Host and so on) instead of the highlight colour.
- **CPU power in the History.** System History records what the processor draws, and the memory where the processor counts it, as the average over each sample, and shows it in a new **CPU power (W)** chart for every range. It follows the History's recording switch, interval and retention, and it is recorded in memory and saved with the rest of the history, so it wakes no sleeping disk. Nothing is shown in a virtual machine or on a processor without power counters.
- **The CPU power pill no longer shows an old value as current.** When a reading fails, the pill on the Monitor and on System › CPU & memory turns grey and its tooltip says how old the value is; after a second failed reading it disappears until the next good one. The CPU page now reads the power together with the processor's status.

### 🧩 Extensions
- **Arx DSM: Restore keeps a DSM that updated itself.** If DSM has installed an update of its own since **Upgrade loader**, **Restore** now puts DSM's new boot files on the restored loader disk too, and the loader builds once before it starts DSM. Before, the restored disk started DSM's new system with the older boot files of its last build.
- **NVIDIA GPU and NVIDIA GPU Legacy: Docker containers with GPUs named by CDI start again.** A container that names its GPUs as `nvidia.com/gpu=all` (or `--device nvidia.com/gpu=...`) stopped with "fork/exec /usr/bin/nvidia-cdi-hook: no such file or directory": the program was missing from both extensions. Update them to 595.99.02-26.12.18 and 580.196.11-26.12.18.

## 26.12.16

*2026-12-17*

### 💾 Storage
- **Swap a disk of the system while Ignis runs.** On a machine installed on several disks, **Remove safely** on a drive (Storage › Disks) takes it out of the system and data arrays, spins it down and switches it off, so you can pull it, for example when its health has turned red. It is refused while an array would be left without a complete copy (the last healthy disk, RAID 0, a rebuild still running) or while something else uses the disk. The dialog says whether the port takes hot plug (SATA hot plug in the BIOS, a hot-swap bay) and offers **Remove safely, then shut down** where it does not. A disk pulled or put in now shows on the Storage page without a reload, also one pulled without Remove safely, and **Erase and add** wipes a disk from another Ignis or a NAS completely, including its old arrays and its old boot entry.

### 🖥️ Interface
- **Pages open faster.** After signing in, the interface now loads only the page you open instead of every page at once, and the help texts only when you open the help, so the first page shows sooner, especially on a phone or a slow connection. Ignis also answers most requests faster, the Network & Firewall Overview shows its network map sooner, and the browser keeps the interface's files after the first visit instead of asking for them again.
- **Pages keep themselves up to date.** Network & Firewall (the turned-away counter and AdGuard Home's figures), Storage, Virtual Machines, LXC, Containers, the Overview, Extensions and AdGuard Home now read their figures again every 10 to 30 seconds and update them in place, without reloading the page. It waits while you type, have a field selected, a dialog or menu open or unsaved changes, and while the browser tab is in the background, so nothing you are doing is interrupted and the scroll position stays.
- The status pills at the top right of a card and the card's button (for example **Open firewall settings**, **Open AdGuard Home**) now sit next to each other in one row instead of the button on a line of its own below them. On a narrow window they still wrap.
- One row of tabs instead of two: on Virtual Machines › Host devices the **PCIe | USB** switch, in Network & Firewall › Firewall the switch between **Protection**, **Outgoing**, **Port forwards** and **Blocked**, and in Storage › Analyzer the choice of volume now sit at the right end of the page's tab row instead of in a second row below it.
- **Schedules** is a list again: each task takes the full width, with its switch and name on the left, **Run now**, edit and delete on the right, and when, what, which machine and the last run in one line below.
- **One click opens in Drive & Shares and Storage.** A click on a folder opens it, and a click on a file opens it too: the viewer in Drive, the player for pictures, videos and music in Storage (disk images and ISOs, which have nothing to open, are still marked by a click). To mark items, use the checkbox in front of each one, now also on the tiles of Drive's grid view, where it shows when the pointer rests on a tile; Ctrl-click, Shift-click and the Space key mark as well, and Enter opens. A right-click, or a long press on a phone or tablet, opens the menu for the item under the pointer without changing what is marked: on a marked item it acts on all marked items, on any other item on that one alone.
- **What the processor draws, and who sets its clock.** System › CPU & memory and the Monitor's CPU card show the processor's power as a pill such as **CPU 18 W | RAM 2.1 W**, updated every few seconds. It covers the processor and its memory, not the whole machine, and it does not show in a virtual machine. The CPU page now says in plain words who picks the clock speed: **Dynamic** where the processor does it itself (Intel HWP, AMD CPPC), steered by the energy preference **Performance**, **Balanced Performance**, **Balanced Power** or **Power Saving**, or **Classic** where a governor such as schedutil does. **Dynamic is now the default** wherever the processor supports it, also after **Reset to default**; Classic with schedutil stays the default only where it does not. An existing installation moves to Dynamic at the next start, unless you picked a governor other than schedutil yourself, which keeps Classic. You can switch between the two on the page, and the governor list only shows where a governor really sets the clock.

### 🌐 Network
- **Unusual traffic: leave out networks.** Under Network & Firewall › Protection › Unusual traffic, **Leave out networks** takes whole networks of your own out of detection: tick adapters such as **eth1 · 10.0.0.1/16**, or **All my local networks** to watch only traffic from the internet. Devices there are no longer learned, reported, cut off or judged by the AI review, and their open findings and what was learned about them are cleared. Attacks from the internet are still found and blocked as before. **Always allowed** stays for single devices, addresses and ranges. Nothing is left out until you choose.
- **Firewall: networks are recognised again.** Ignis could not tell whether an address belongs to a network, so every adapter counted as reachable from the internet and **Leave out networks** offered no adapters, and limiting management access to a network (such as 192.168.1.0/24) was refused as if it would lock you out. Both work now.

### 🧩 Extensions
- **Ignis Sync: leaving files out made easy.** **Leave out** on a folder now opens a guided view next to the plain text. Tick common groups such as system junk (.DS_Store, Thumbs.db), temporary files, sync conflicts, caches and build folders or Git repositories, and add your own rules by name, file ending, folder or path, with switches for **Ignore upper/lower case**, **May be deleted with its folder**, **Include again (exception)** and **Also in subfolders**. Each rule shows the line Syncthing gets; you can move rules up and down, and an exception placed after the rule it should override is pointed out, with a button to move it above. **Include a file** takes the rules from a file in the folder, such as `.stglobalignore`, when you save; after the file changes, save again. **Check a path** tells whether a file would be left out and by which line. Lines the guided view cannot show, and comments, stay exactly as they were. A line Syncthing cannot read is shown with its reason next to it, and the list is then not saved, so the folder keeps working.
- **AI: AMD cards through Vulkan only.** The ROCm backend is gone: it ran on few cards and was no faster. An engine that had it switches to Vulkan by itself when the extension is updated, and the space ROCm took is freed.
- **AI: OpenRouter in full.** OpenRouter's model list in the chat now shows each model's context, an image symbol where it takes images and a wrench where it can call tools; type `free` in the filter for the free models. **Test connection** checks the key too, a model that takes no images refuses them before sending, and a wrong key (401), an empty credit (402) or a rate limit (429) is said in plain words, in the chat and through the API.

### 🧩 Smaller fixes
- **Cloud Sync with FTP servers:** a folder with [ or ] in its name, such as Thunderbird's `[Gmail].sbd`, no longer stops a sync with "dirExists: unsupported LIST line". Cloud Sync checks how each FTP server lists such folders and picks the listing that works. Where none does, it leaves those folders out, names them at the task and deletes nothing for them at the destination; SFTP copies them as well.
- Storage › Disks: the spin-down choice on a disk card is no longer cut off, the size sits in a pill at the top, and a drive in a volume shows the volume's layout as a pill too (for example RAID 1 | 1/2).
- **Fan and temperature sensors on boards with an ITE chip:** the sensor driver no longer sends a board-information request to the firmware of every Gigabyte board while it loads. It now asks only on the newer chips that use the answer, and only after it has recognised the chip. On some older boards the request could make the machine switch itself off a few minutes later.
- **Benchmark:** the single-core test always runs on the fastest core of the processor, so the score no longer depends on where the system happens to run it. On processors with different kinds of cores (Intel P-cores, E-cores and LP E-cores, AMD's compact cores), each other kind adds its own single-core result, for example "Single Core E-core". For Intel graphics the GPU line also says how busy the graphics engine was and names a power or heat limit when one held it back, and the GPU test skips the video's sound, which saves processor time.
- **Network name for Windows follows the hostname:** a hostname set under System › Name & access now also renames the appliance for file sharing (SMB) right away. Drive & Shares and Explorer show `\\IGNIS-DXP` instead of `\\IGNIS`, and Explorer's Network and the Finder on a Mac list it under the new name. Windows allows at most 15 characters, so a longer hostname is shortened for it; the hostname card shows the name it gets.
- **Antivirus and Documents:** turning them on in Extensions no longer leaves the page waiting until it gives up; they were running, but the page was never told. The same for Media when it starts its DLNA server.
- **Navidrome (1-Click app)** starts again: it could not create its database in its data folder and stopped right after every start. A new install works; for an existing one, install it again from App Station, your music and settings stay.
- **Notifications:** a finished or failed scheduled task cleared from the bell, such as an Antivirus scan, no longer comes back when the page is reloaded, and it is cleared in your other browsers too.

### 🐳 Containers
- **Start with Ignis, for every container (new).** Containers, compose projects and 1-Click apps have the same **Start with Ignis** switch: on, Docker starts them when Ignis starts and again when they stop on their own, unless you stopped them; off, they stay off until you start them. Before, a compose project whose services had no restart policy stayed off after a reboot. A container of its own has the switch on its row in the Containers list. A compose project has it on its card and on its heading in the list; your compose file stays as it is, and a service with its own `restart:` in the file keeps it, which the card shows. A 1-Click app has it on its card; it is on for the apps you have, as before. An app you turn it off for, or stop yourself with **Stop**, now stays off after a restart of Ignis or of the Docker extension, like any other container. Docker starts all of them at once and does not wait for `depends_on`, so a service whose database is not ready yet may need a second try, which its restart policy gives it. **Details** of a compose project's container now has a button to open the project's compose file, where its settings live.

### 🖥️ Machines
- **A cloned machine keeps its disks.** The copies of the disks were made, but the clone was not connected to them and started without disks.

## 26.12.14

*2026-12-14*

### 🔒 Security
- **Hidden pages are locked.** A page an administrator hides from an account on the Users page now refuses that account, also when it is opened by its address: every extension page, a page inside one (Drive in Drive & Shares, Cloud Sync in Backup & Sync), Users, Extensions, Sign-in protection, and System's Time, Fans, Link, API, Backup & move, Update and Terminal. The other built-in pages show the same data elsewhere too, so they are only hidden; their row says so, and taking the permission away locks them. Nobody can hide Users from their own account.
- **Users: every page switches with one click.** Switching on a page the account may not use yet gives it the permission it needs (and System for a pane of it) and says so; taking a permission away says which pages go with it. A row says what it needs instead of being greyed out until something further up is ticked.
- Hiding System's API, Licence or Backup & move, or Sign-in protection, from an account was dropped on Save. It is kept now.
- **A new account with the name of a deleted one starts empty.** AI, Web Browser, Windows Apps, Live TV, Photos, Audio Station, Video Station and Drive's share links now keep what belongs to an account by a fixed id instead of its name, so nothing of the deleted account (chats, profiles, recordings, albums, playlists, lists, links, or what was shared with it) reaches the new one. What the deleted account owned goes away with it, or to the main admin where it did before. Hiding Audio Station or Video Station from an account now also locks out its music and video apps (Subsonic, Jellyfin), and a new account can no longer be named like an account id (16 letters a-f and digits, or starting with sys-).

### 🧩 Extensions
- **Old extensions that are now part of others are no longer offered:** Drive (in Drive & Shares), Mail Server and Webmail (in Web & Mail), Cloud Sync (in Backup & Sync), App Station (in Docker) and the Video Compute Runtime (in the Media Runtime). Installing one of them, from the list or as an uploaded package, installs the extension it belongs to now, or says that one is already installed. Where the old Drive was installed beside Drive & Shares (both sidebar entries lit up together and the SMB settings seemed gone), Drive & Shares takes it in at its next start and keeps what Drive had.
- **Drive & Shares: guest access per SMB share.** A share can now let guests in without a user name or password (**Allow guests**, off by default), and guests only read unless you turn **Guests may only read** off. Guests see and open only those shares, never the others. Macs, Linux, TVs and players connect as they are; Windows 11 (24H2 and later) blocks guest access until two policies are changed, and the help (?) says which.
- **AI: conversations per account, and sharing.** With several accounts, each one sees only its own chats; nobody else does, administrators included. Chats from before are moved to the main admin (root) once, and nothing is lost. A chat can be shared with other accounts that can open AI (**Share** above the chat): they read it, marked "Shared by" you, and can **Continue as my own copy**; you can stop sharing any time, and deleting the chat removes it for them too. Chatting now only needs the View permission, so family members can use AI without System; models, providers and keys, the engine, GPUs, the API and the web search stay for accounts with System, and the others see the chat alone. A deleted account's chats go with it.
- **Live TV: recordings per account, and sharing.** With several accounts, each one sees only its own recordings, series rules and favourite channels; nobody else can see, change or delete them. Recordings and rules from before go to the main admin (root) once. **Share with…** on a recording lets the accounts you pick see it, marked "Shared by" you, and watch it with the new **Watch** (recordings now play right on the Live TV page); they cannot delete it, and you can stop sharing any time. Two accounts can now record the same programme, which still takes one tuner. Tuners stay first come, first served for everyone, and a recording with **no tuner free** now says which channel and time holds the tuner (another account's recording without its title). Recording notifications go only to the recording's account. Channels, the guide, sources and settings stay shared, and the settings still need System. A deleted account's recordings and rules go to the main admin.
- **Photos, Video Station and Audio Station: share links per account.** The **Shared links** list shows each account only the links it made, with their addresses, and only those can be stopped there. Accounts with the Storage permission also see links made by accounts that were deleted, marked as such, so they can stop them.
- **Photos: each account sees only its own photos.** With several accounts, the library shows each account the photos in the folders it may open in Drive & Shares (accounts with the Storage permission see the whole library), and nothing else, by direct address either. Albums, favourites and the names you give people are each account's own; faces are still found once for everybody. **Share with…** on an album shows it to the accounts you pick, marked "Shared by" you: to look at, or with **Can edit** to add and remove photos too. You can change or stop sharing any time. Albums, favourites, names and merging people no longer need the Storage permission; editing a photo and deleting it need write access to its folder in Drive & Shares. The library folders and settings, moving faces and forgetting a person still need Storage. Albums, favourites and names from before go to the main admin (root) once.
- **Audio Station: Share with… for playlists.** Your playlists stay your own; **Share with…** shows one to the accounts you pick, under **Shared with me**, to listen to, or with **Can edit** to change its songs. Only you can rename, delete or share it.
- **Video Station: My lists (new).** Each account can keep its own lists of films, episodes and home videos (**Add to list** on a video). **Share with…** shows a list to the accounts you pick, to watch, or with **Can edit** to add and remove videos too.
- **Web Browser: a browser of your own for each account.** With several accounts, each one now gets its own browser: its own tabs, history, cookies, sign-ins, bookmarks and downloads folder (on a share: a folder named after the account inside the downloads folder). Nobody can see or use another account's browser. Administrators see whose browsers are running (**Status and log**) and can stop them, but not look into them. Several browsers can run at once; **Browsers at once** in the settings sets how many (automatically by the memory, up to 8), and when all are in use the next one is told to wait. A browser nobody uses stops after the idle time, each on its own. The one profile and downloads from before go to the main admin (root) once, and nothing is lost. Using the browser still needs only the Console permission.
- **Windows Apps: your own Windows profile in every environment.** Each account now has its own Windows user folder (Desktop, AppData, recent files) and its own user settings in every environment, so sign-ins and settings a program saves stay with the account that saved them; the next account to open the environment does not see them. Installed programs are still shared, so an administrator installs a program once for everybody; a program installed only for the current Windows user shows up only for that account. The profile everybody shared before goes to the main admin (root) once. An account's first session in an environment takes a few seconds longer while its profile is set up.
- **Drive: Share with… for your files and folders.** **Share with…** gives other accounts one file or folder to view or, with **Can edit**, to change. They find it under **Shared with me**, marked "Shared by" you, and reach only that item and what is in it. A shared item is never more open than your own access to it, follows renames and moves in Drive, and stops being shared when it is deleted, when you stop sharing it under **Shared by me**, or when either account is deleted. An account made again under the same name inherits nothing, and a disabled account neither shares nor receives.
- **Download Station: a queue for every account.** Using it needs only the View permission: each account sees and changes only the downloads it added, and downloads into a share it may write to. Accounts without Storage download only from the internet over web links and metalinks, never from the appliance or the local network (not through redirects or mirrors either); torrents, magnet links, FTP and SFTP need Storage. Accounts with Storage manage the settings and see every download, with who added it.
- **Speedtest:** any account that may open the page can run a test. Getting the program, Ookla's terms and clearing the history stay with System, and only whoever started a test, or an administrator, can stop it.
- **Sync, Backup and Cloud Sync:** the pages, task logs and file names are for accounts with the Storage permission only.
- **Documents:** anyone can add correspondents, types, tags and fields while filing, but only accounts with Storage can rename or delete them or change the rules. The numbers beside them count only the documents you can see.
- **Arx DSM: Upgrade loader (new).** Beside **Update loader**, which replaces the loader's files as Arx's own Update does, **Upgrade loader** writes a release's whole boot image over the loader disk, as Arx's Upgrade does. Arx 2 needs that: it is a new loader and is not installed as an update over Arx 1, so a machine on Arx 1 now shows **Upgrade loader** instead of **Update loader**, with a note why. Choose the version (the newest is preselected); the image is checked against GitHub's checksum and the release's SHA256SUMS before anything is touched. Unlike Arx's own Upgrade, the machine keeps its configuration (model, DSM release, serial, MAC addresses, addons, tweaks), the loader password, DSM's hardware key for encrypted shared folders and DSM's boot files, then builds the loader again on its next start; a running machine is shut down and started again. The old loader disk is kept as a backup, with its size on the machine's card, until you remove it, and **Restore** puts it back. Tested in a DSM 7.4.1 machine (SA6400): Arx 1.1.24 upgraded to 2.0.1 then updated to 2.0.2, restored to 1.1.24, and upgraded straight to 2.0.2; each time with the same serial, MAC address and addons, DSM started as before, and a download with a wrong checksum changed nothing.

### 🐳 Containers
- **Edit a container after creating it (new):** **Edit** in a container's menu opens the same form as New container, filled in with its settings: image, ports, folders and volumes, variables, network, restart policy, limits, labels, command, devices. **Save** recreates the container with the new settings and keeps its name, volumes and folders. If the changed container does not start (a port already taken, say), the previous one is started again as it was and the form says why. Variables that look like passwords stay hidden and are kept unless you type a new value; settings the form does not show are kept as they are and listed under Advanced. For a container of a compose project or 1-Click app, Edit opens the project's compose file.
- **Console for containers (new):** **Console** in a running container's menu opens a shell inside it in the browser (bash where the image has it, else sh). Closing the window ends the session and stops what was started in it. Only for administrators, like Run a command.

### 🧹 Smaller fixes
- **For extension makers:** every account has a stable id that extension scripts get as `IG_USER_ID` beside `IG_USER`, so what they keep per account is not inherited by a new account with an old name, and deleting an account runs each extension's `control user-deleted <name> <id>` (optional), so it can drop what it kept for it.
- **Benchmark:** when the GPU test cannot run, the report says why again ("not possible" with the reason) instead of leaving the graphics card out, as if it had not been tested at all.
- **Benchmark:** a GPU test that cannot run adds one short line of facts under the reason: the graphics driver in use, whether the Intel graphics firmware (GuC) started, and the IOMMU settings, so a report alone shows the usual causes.
- **Benchmark:** a GPU test that ran adds one short line with the highest clock the graphics chip reached during the test, so a slow result shows whether the chip was held back by a power or clock limit.
- **Benchmark:** the CPU test adds one short line with the highest clock the processor reached during the test, so a low score shows whether it boosts at all or is held back by a power or clock limit. It is left out where the clock can not be measured, as in a virtual machine.

## 26.12.13

*2026-12-13*

### ✨ Set up Ignis
- **Set up Ignis (new):** short wizards that ask in plain words instead of settings pages: which apps you want (picked by what you want to do), the network for your machines, email, safe sign-in and nightly machine snapshots. Start one on its own or go through all of them; open it again any time and what you set before is filled in. It is offered once on a new appliance, and later under the **?** with **Set up Ignis**. The network guide from Networks is now part of it.
- **Every app has its own wizard:** AdGuard Home, Photos, Audio Station, Video Station, Live TV, Surveillance, Download Station, Drive & Shares, Backup & Sync, Ignis Sync, Documents, SAN Manager, VPN, Web & Mail, Speedtest, UPS, LED Control, Antivirus, WiFi, Docker, AI, Game Servers, Git Server, Office Editor, Remote Desktop, Web Browser, Windows Apps, Android Apps and Local Desktop. A few questions each, from **Set up** on the app's card in Apps or from Set up Ignis.
- **Router (new in Set up Ignis):** makes Ignis the router of your home network in four steps: the port to the internet, the ports and the WiFi that become one home network, its addresses, DNS (AdGuard Home where installed) and the firewall. It shows what will happen before it starts, and **Undo** puts everything back afterwards.
- **A default Media share (Set up Ignis › Media folders):** one Network Share, **Media**, on the data volume with the folders Music, Movies and Pictures. What you upload there with Drive shows up in Audio, Video and Photos without more setup: an app whose library is still empty takes its folder, one with folders of its own is never changed and offers **Media/Music**, **Media/Movies** or **Media/Pictures** to add. Each app says so in its empty library, and the share can be made later on an appliance that is already set up. A share called Media that already exists on the data volume is completed, not refused.

### 🌐 Network
- **System disk in a new machine (new):** move the disk to other hardware and the network keeps working. Ignis notices that the adapters its settings name are gone and gives their names to the new ones, so every setting moves along: address, gateway, the router's internet side and local networks, bridges, VLANs, DHCP ranges, firewall zone, service uplinks and Wake-on-LAN. When it is clear (as many adapters as before, and the cable decides), it is done by itself and the bell says which adapter became which, with **Change**. Otherwise you choose after signing in, or on the box's own screen after signing in as root: old adapters with what they were used for beside the new ones with link, speed and a **Flash its light** button. On a router, the new adapter with a link at the first start is the local network, and nothing from the internet side reaches Ignis until you have chosen. A different choice is used after a restart and goes back by itself unless you keep it within 10 minutes.
- **Router: fixes from a user's report.** A WiFi can now share one network with a wired port, and be taken out again (**Ports** on the network). A network the router uses can no longer be removed under it, which left the router, its DHCP and the WiFi pointing at nothing: no addresses and no internet, with nothing on the page to remove. A local network whose adapter went into a bridge is followed there, and one that is gone shows with **Remove from the router** instead of breaking **Save and apply**. The router can be set up from the network in front of Ignis while the firewall is off; switching the firewall on from there says where to do it instead.
- **Router: wake computers from the device list (new):** as on a home router, switch **Wake-on-LAN** on for a device in **Router & DHCP › Devices**, then **Wake** switches it on over the network. Off for every device until you allow it; the page tells you when the device answers.
- **Router: start a computer when it is reached from the internet (new):** a device that may be woken and that a port forward sends to can also **Start automatically when reached from the internet**: when the forward is used and the device does not answer, Ignis wakes it, at most once a minute. The firewall log says when, and on which port.
- **Router: open a device's web interface from the device list (new):** where a device has one (a printer, a NAS, AdGuard Home, Cockpit), its IP address is a link to it, HTTPS before HTTP; a small **+** beside it lists the others. Ignis looks for them now and then, on your local networks only.
- **Router:** devices on your local networks that ask Ignis for the time (NTP) now get it; the firewall turned their requests away. Only the local networks may ask, never the internet.
- **Service uplinks (new) under Router & DHCP:** a second connection to your provider for one service, such as telephony on its own VLAN (VLAN 232 beside the internet on 132). Ignis takes an address there without its default route, puts the routes the provider sends into a table of its own, and only the devices you choose (a FRITZ!Box behind Ignis, say) use it, with their addresses translated; nothing comes in from it but answers. The card shows the address, gateway, routes received, translation and each device.
- **Routing table (new) under Router & DHCP:** the main table and each uplink's, with where each route came from, and static routes of your own to add, change and delete, kept across restarts.
- **First steps (new):** a button on Networks that asks in plain words what your machines should be able to do (join your home network, use the internet but stay private, or talk only to each other), fills in everything for you and says what to do next.
- **DHCP for virtual networks:** a private network (with internet) or an isolated network can now hand out addresses to its machines itself. Switch it on in the network's **Address**, or when you make the network; the card shows the range, the lease time and which machine got which address.
- **Machines on the built-in NAT** no longer time out on DNS on networks that block outside DNS servers: they now ask your network's own DNS server first.
- **Wake-on-LAN per adapter (new):** each network adapter that can switch Ignis on has a **Wake-on-LAN** switch in its **Address** section, with the MAC address to send the magic packet to. Ignis keeps the setting, also when a driver forgets it.
- **Firewall: one first tab, Protection.** At a glance: what the internet can reach, what is blocked right now, unusual traffic and what waits for you, the blocklists and port scans. Below it one **Access** card (who may reach Ignis, and each app and service), then the blocklists, port scans, the log and unusual traffic with its findings. Links and bells that named Access lead here. An address whose block is over can be blocked again with one click: **Block for good** keeps it out until you lift it.
- **Firewall:** **Save and apply** is kept even when the connection to Ignis drops while it is applied: Ignis stores the change first, answers, and then applies it on its own, and the page sends it once more if it never arrived. A connection from your own network stays open while it is applied.
- **Back to the defaults and undo (new):** every setting can now be put back or removed.
  - **Networks** (behind the gear): switches the router off and gives every adapter DHCP again; the adapter your browser uses keeps its address, so the page stays reachable.
  - **Firewall › Protection › Back to the defaults** resets the rules as on a new install while the router, the Internet adapters and your browser's way in stay (port forwards only if you tick to keep them).
  - **Router & DHCP** lists each network's reserved addresses with **Edit** and **Remove**, and **Delete range** removes a DHCP range.
  - **AdGuard Home** has **Default servers** for the upstream list and **Back to the defaults** for all its settings (the query log and statistics stay unless you tick to clear them).
  - **Drive & Shares** has **Defaults** on its FTP, links and network cards.
  - An uploaded or Let's Encrypt **certificate** can be removed, with this Ignis's own one taking its place at once.
  - **Clear** for dynamic DNS and email, and the WiFi country goes back to the one of your time zone.
  - Apps that support it have **Reset settings…** in their menu under Apps (Audio, Video, Photos, Documents, Download Station, Speedtest, Antivirus, LED Control, AI, Vision), which never touches their data.
- **VPN: make new server keys (new).** If keys may have leaked, **Server keys › Make new keys…** makes new WireGuard keys, a new certificate authority for OpenVPN and IKEv2 or a new L2TP key. Every device then has to import its profile again; the old keys are kept and **Put back** undoes it.

### 🧩 Apps
- **Audio Station, Video Station and Photos pick up new files right away** (new setting **Pick up new files right away**, on by default): the library folders are watched, so a file you upload with Drive, change, move or delete shows up within seconds, and only those files are looked at instead of the whole library. The periodic scan stays as a safety net, and is all that finds files on network or remote drives.
- **Drive: converting follows who may do what.** You convert what you may open, also from a share you may only read: the new files then go into a folder you may write to. Rights are checked again right before each file is converted; a conversion whose rights are gone fails and says why, and a folder rule whose maker lost access stops (the page says why) until the access is back.
- **Drive: one view of the folder rules.** Everyone sees the rules on folders they may open, who made each one and the last files it converted; only its maker or who manages the storage changes or deletes it. A folder has one rule at most (counting the folders above and below it): the rule already there is shown instead of making a second. **Conversions** lists your own conversions and those of the rules on folders you may open.
- **Drive: a file is converted only once,** also when things overlap: two rules, a rule and converting by hand, a restart, a file renamed or moved, a folder moved in. Converting a converted file by hand says when and into what, with **Convert again** to do it anyway.
- **Drive:** converted files are made like uploaded ones instead of copying the original's permissions; a manager's folder rule gives the new file to whoever owns the file that arrived. Who manages the storage now also sets **quiet hours** (files wait until then) and what a new conversion starts with; everyone can still choose otherwise for each conversion.
- **AdGuard Home:** choose how often the block lists are updated (every hour, every 12 hours, every day, every 3 days, every week, or only when you check) under the gear. The statistics on the Overview can now cover 24 hours, 7 days, 30 days or 90 days, picked right on the card, with a new chart of allowed and blocked lookups per hour or per day; AdGuard Home keeps its statistics at least as long as the period you pick.

### 🖥️ Machines and hardware
- **Newer Intel graphics:** Arc A-series cards now get HuC, which Quick Sync needs for its best encoding; Panther Lake and Wildcat Lake start their security engine (GSC) and one more Panther Lake model is recognised. The graphics firmware is from November 2026, with Panther Lake's NPU firmware.
- **Mesa 26.3.2** for Vulkan and OpenGL, and **Vulkan on older Intel graphics** too: Ivy Bridge, Haswell and Broadwell.
- **Intel video drivers updated** (media driver and Quick Sync runtime 26.4.4, gmmlib 22.10.2, libva 2.24.1) for the newest Intel graphics.
- **HDR to SDR on AMD graphics cards:** Drive and Video Station now tone map HDR videos on an AMD card instead of on the processor; when a card cannot, the processor does it as before. Drive's log says which tone mapping ran.
- **Intel Compute (new):** OpenCL and Level Zero on Intel graphics from Tiger Lake on (Core, Core Ultra, Arc), and Level Zero on the NPU of Core Ultra processors. With it, the Vision Runtime can run on Intel graphics, and FFmpeg's OpenCL filters work.
- **Power schedule (new):** on **Schedules**, Ignis can shut down by itself on the days you pick at a set time, and switch itself on again: on some days at a time, once at a date and time, or both. Running machines are shut down cleanly first, the bell warns five minutes ahead, and if a scheduled task or an update is still running at that time, that day's shutdown is skipped and the bell says so (you can switch that off). The shutdown dialog says when Ignis comes back.
- **NVIDIA:** if loading the driver ever froze Ignis, it is not tried again at the next start: the bell says so and **Start** tries again. Before loading, PCIe power saving is switched off on the card's link and the driver does not put the card to sleep while running (both are logged), and the link and the bridges above it are kept awake. If a Turing to Ada card (RTX 20 to 40, RTX A-series) is lost at its first use with NVIDIA's GSP firmware, the driver switches by itself to running it without that firmware; the bell says so, and switching NVIDIA GPU off and on tries it again.
- **Safe graphics** in the boot menu now starts Ignis without the NVIDIA drivers, so you can always get back in.
- **Logs survive a freeze:** the system log, with the kernel's messages, is kept on the data volume. **Info › Logs** shows the previous boot, and **Download logs** includes the last two boots and whether each ended cleanly. After a kernel crash the bell tells you its last messages are saved. The system log can also be sent to another computer (the gear on Logs), and the kernel's messages can be sent live to another computer on your network (netconsole), up to the last line before a freeze.
- **Freezes restart instead of hanging:** a processor stuck with interrupts off makes Ignis restart after 10 seconds and keeps the kernel's last messages, which the bell offers after the restart.
- **Monitor:** Intel graphics on the newer xe driver (Core Ultra 200V, Arc B-series, Core Ultra 300) show their clock again.

### 🔒 Security
- **CPU vulnerability mitigations (new, System > CPU & memory > Security):** a switch, on by default, to start Ignis with the kernel's Spectre/Meltdown defences off (`mitigations=off`) for more speed. Turning it off asks first: virtual machines, containers and extensions are then no longer isolated against this class of attacks, so only do it if all of them are your own and trusted. It applies at the next restart (the page says so), for both system slots and after updates, and shows what the kernel reports for each vulnerability.
- **Isolated networks are really isolated:** their machines reach only each other, no longer this appliance, your network or the internet.

### 🧹 Smaller fixes
- **AdGuard Home:** the list of services you can block on a schedule was empty; it lists them again. The **Query log** no longer fails with "Unexpected end of JSON input" once the log holds more than about 150 entries.
- **Antivirus:** switching **Scan new files as they arrive** off now frees the scanner's memory (about 1 GB) again, unless you keep the scanner loaded on purpose. While new files are scanned, **Keep the scanner loaded** shows as on by itself.
- **Backup & Sync:** a new nightly backup made during the day no longer starts within a minute; it first runs that night at its time. The same goes for a backup whose time you change. Hourly backups now run every hour (they could run over and over in the evening and not at all in the morning), and a backup set to run only when you start it no longer starts by itself.
- **Benchmark:** when the GPU test fails, the result gets one more line saying why: the graphics chip's ID, its driver, and the first error the system logged for it (for example missing firmware or a GPU that would not start).
- **Live TV:** recordings find Video Station's library, and Live TV its own data, also when the data volume is not in the usual place.
- **Photos:** a scan interval set through the API (for example every 12 hours) is shown as it is on the page and in the setup wizard, and saving keeps it instead of turning it into every 6 hours.
- **Remote Desktop:** two connections saved at the same moment (for example from two browsers) are both kept.
- **Video Station:** saving the settings no longer switches **Play on** back on or resets its port when you had changed them in its settings file.
- **Console:** the login screens on the monitor are no longer cleared and restarted every 30 seconds; the banner's readings (load, memory, uptime) still refresh for the next prompt, and the screen is redrawn only when an address changes.

### 🪟 Interface
- Every card shows its state on the right of its title, the same way on every page and in every app; buttons that were there sit right under it.
- **On a phone:** after signing in on an iPhone, pages are no longer zoomed in and cut off at the edges (fields are 16 px there, so Safari does not zoom in when you tap one). A save bar (**Unsaved changes**, **Discard**, **Save**) sits at the bottom of the screen instead of over the page's text, with the menu button and the **Host** tab above it.

## 26.12.08.1

*2026-12-08*

### 🧹 Smaller fixes
- **Menus:** the **…** menu of a compose project that is alone in its card is no longer cut off at the card's edge, so **Delete** can be reached again. Every **…** menu now opens over the page, whatever card it is in.

## 26.12.08

*2026-12-08*

### 🧩 Apps
- **Git Server (new):** your own Git server on the appliance, with private repositories you push to and clone over HTTPS or SSH, and repositories brought over from GitHub. For each repository you choose what goes to GitHub: its code (kept in step by itself after every push, or with **Send code now**), its releases with their files, both, or nothing.
- **Backup & Sync:** a task can now back up **Apps on this appliance**, starting with the Git Server: its repositories, releases and settings. Under Restore, **Restore into the app** puts an app's data back while the app keeps the data it had before for 7 days, and the bell tells you when it is done.
- **LED Control:** drives every UGREEN model's LEDs the way UGREEN's own system does, now also the DXP2800 GT, DXP4800 GT, DXP6800S, DX4600+, iDX6012, the iDX6011 Pro (with its second network LED) and the DH2600, and both boards of the DXP2800. Warnings show in UGREEN's orange instead of yellow, and the DXP480T Plus's front LED turns orange from 60 °C. The supported models are listed in [LED Control](docs/apps/led-control.md#supported-models).
- **Antivirus:** a running scan shows what is being scanned and since when, a real progress bar with the number of files, the percent and the time left, and Stop beside it. In the settings, what a full scan covers is two cards: **Scanned** and **Left out**. The Last scan tile counts a stopped scan too instead of saying "None yet".

### 🌐 Network
- **Networks is the one place for every network**, grouped: this appliance's adapters (each with the virtual networks on it), virtual networks for machines and LXC, and Docker's networks, which moved here from Containers. Up to four cards side by side on a wide screen, each with its state in its corner.
- **New network** also makes a Docker network. Right-click an adapter for **New network**: a bridge, a VLAN (for the machines or for this appliance) or a bond on that adapter, with the adapter already chosen; right-click the empty space for every kind. The gear holds only DNS servers, IPv6 and the WiFi country; VLANs and bonds are made and removed on their own cards.
- Clicking **Networks** while an adapter is open takes you back to the list of networks.
- On the network map, a click on a network the router serves opens Router & DHCP with its device list. Its settings are in its menu (⋯ or right-click). Other networks still open their settings.
- An adapter's "Default route" switch is now called **Internet** and says what it does: whether this appliance goes to the internet through this adapter or through another one. The firewall and DNS stay as they are. On the adapters the router uses, the switch is gone: the router decides there.

### 💾 Storage
- **ZFS volumes are faster for machines:** disk images on ZFS use smaller records and ZFS's memory cache, which almost doubles their small random reads. Existing volumes switch at the next start; disk images written from then on get the smaller records. The [storage guide](docs/storage.md#which-filesystem) now shows how fast each filesystem and encryption really are.
- **Encryption (new):** under Storage › Disks, a switch for the appliance's data and for each ext4 or btrfs volume. Turned on, the volume is encrypted from the next restart on, in the background while you keep working, with its progress and the time left on the card; turned off, it is decrypted the same way. You get a recovery key once, to download or copy, and **New recovery key** replaces it. The key itself stays on the system disk, so the appliance still starts by itself, and disks taken out on their own cannot be read without the recovery key. A volume on the system disk itself is marked, since its key leaves with that disk. On a processor without AES instructions the card warns that encrypted volumes are slower.
- **Cut, copy, paste and download** in Storage's file view: from a file's or folder's menu, the toolbar, or Ctrl+X, Ctrl+C and Ctrl+V. A copy onto a name that is taken is saved as "name-copy". The appliance's own folders and the files of a running machine are left alone.
- Uploads and pastes show their progress as a message at the top of the screen, on every page, until they are done.
- The numbers of disk images and ISOs update after an upload, a paste or a delete, without reloading the page.

### 🎨 Interface
- The Monitor and History boards keep their fixed layout: the card size menu and moving cards by drag and drop are gone.
- Tidier pages: **CPU & memory** has the governor, turbo, frequency limits and cores in one card. **Fans** shows four fans to a row. The **mail server** is one card, with the test email beside Save. **Update** has this appliance and the published updates in one card, beside Install an update.
- The notifications list has the same glass look as the user menu.
- **Status at a glance:** a card shows its state as a coloured line along its upper-left corner with a soft glow: green for what runs or protects (machines, containers, apps, the firewall, AdGuard Home) and grey when it is off, amber for a warning or a pause, red when something failed or was found, blue (breathing) while it is busy. A reading that is simply fine (free memory, temperatures, a disk's health, a cable, the self-check) and a row whose buttons already show its state (services, schedules) stay plain and only turn amber or red when they need you. It is on virtual machines, LXC and containers (instead of the stripe down the left), the apps on Extensions, services, schedules, users, disks and storage checks, linked hosts, Update, mail and notifications, the Network & Firewall page, WiFi, the Overview and Monitor (a reading only past its limit), and the apps' own pages (AdGuard Home, VPN, Web Station, Surveillance, Antivirus and more). Pills that only said a fine state ("active", "running", "online", "connected") are gone; stopped, paused and failed keep theirs.
- The selected page in the sidebar is marked with the same corner in your accent colour instead of the bar down its left.
- **Right-click menus with the obvious actions** on many more pages: Extensions (open, update, restart, turn off, log, uninstall; install from a file on the page), Users, Schedules (run, edit, duplicate, turn off, delete; a new task or a template on the page), Services (log, restart, stop or start), Processes (details, end, copy the PID or command), Disks, Link, Host devices, and images and volumes under Containers (an image makes a new container with it filled in). A right-click on the empty part of a page opens that page's own menu.
- **Overview:** every number at the top opens its page, an app has a right-click menu, and the same alert repeated shows once with a count.
- More pages in one look instead of half-empty cards: **Name & access** (what the appliance is called beside how it is reached), **Time** (the time zone and how the clock is kept in one card, Sync now on the clock), **API**, **Info** (the host and QEMU checks side by side, the logs fill the window), **Benchmark**, **Monitor** (memory as tiles: in use, cache, free, for new machines, swap) and **Schedules** (two tasks to a row).
- Time and API save with the bar at the bottom of the page, like the network pages.
- Settings that sat in a page's header moved behind its gear: what **History** records and how often (with Clear history), and the **Analyzer**'s scan settings. The Analyzer's folder path looks like the file view's.
- A click opens what you expect: a process row opens its details, a summary tile on **Storage Health** jumps to its card, a user opens with a double-click.
- **Terminal** shows the shell's black frame from the start, with Open a shell in its middle.
- Long explanations under fields are one-line hints; the rest is behind the **?**.

### 🧹 Smaller fixes
- Some switches could not be clicked: the **IPv6** switch under Networks, **Turbo** under CPU & memory, a schedule's on/off switch, the app password switches, the switches of Driver Check and of the machine editor, and the WiFi switches. They all work with a click now. The WiFi switches also turn things off again: before, a click could only ever turn them on.
- A click on a virtual machine opens its preview again. It opened and closed in the same click.
- Time: with the clock set by hand, Save sends only a date you typed, not the one shown when the page opened.
- Analyzer: **Open location** opens the folder in Storage, and a file moved to the recycle bin leaves every list.
- Storage Health: **Put a new disk in** opens Disks. It did nothing.
- CPU & memory lists the cores in number order (0, 1, 2 … 10) instead of 0, 1, 10, 11 … 2.
- Deleting a disk image under Storage no longer fails with "internal error" once a virtual machine exists. The same applied to converting or moving an image with "delete the source". A Let's Encrypt request that fails now shows Let's Encrypt's reason instead of "internal error".

## 26.12.07.1

*2026-12-07*

### 🛡️ Firewall
- A blocked port scanner and an address banned after failed sign-ins have an "Always allow" button beside Unblock and Unban: it puts the address on the Always allowed list and lifts its block at once.
- The number of connections turned away keeps counting across restarts and system updates, like AdGuard Home's statistics, instead of starting again at 0.
- **Always allowed and Trusted devices are one list.** Choose devices of your network from the list (they are kept by their MAC address, so a new address does not matter) or type an address, a network, a range like 192.168.1.10-192.168.1.50 (or 192.168.1.10-50) or a wildcard like 192.168.1.* or 10.0.*. The list shows your network and the internet as two groups. Your trusted devices move onto Always allowed by themselves.
- Port-scan detection no longer blocks the servers your network talks to after the router restarts. Their replies, still arriving for connections the router had forgotten, were counted as a scan: Ignis blocked servers like Anthropic's and Meta's for the block time. A scan sent from such a server port is still caught.
- **Sign-in protection is now under Network & Firewall**, next to the Firewall. Links and bookmarks to its old place under System still lead there. Its settings use the card's full width, and two of them are switches now.

### 🌐 Network
- **One way to save.** Switches take effect at once. Everything else is saved with one bar at the bottom of the page (Discard and Save), which only shows while something is unsaved. Leaving a page with unsaved changes asks first.
- On the network map, a click on a network always opens its settings. A network the router serves has a **Devices** button with the number of devices.
- DNS servers are set in one place, behind the Networks gear. The other places show them with a **Change** button that goes there.
- **DNS for devices:** each local network with a DHCP server gives its devices the same DNS as this appliance, AdGuard Home (when installed) or servers of your own.
- New networks, VLANs and bonds are all made in the **New network** dialog. A VLAN asks whether it is for virtual machines or for the appliance itself.
- The router's switches say what they do: **Allow internet access** and **Allow access to** another network. AdGuard Home's block lists are switches too.

### 🎨 Interface
- On a phone a round menu button in the lower right corner opens and closes the navigation, within reach of your thumb. The three layout buttons in the top bar are left out there.
- When the Overview's numbers don't fit on one line (a phone, a narrow window), the line between the hardware and the appliance runs across the page instead of standing beside a tile.
- **Sliders:** the CPU frequency limits, the fan speed, the lowest notification level, the screen lock time, Surveillance's sensitivity, frame rate and threads, and the Local Desktop's scale are sliders now. A choice of fixed steps looks like a long switch with a dot for each step.
- Questions on extension pages (Mail Server, Web Station, VPN, Webmail, Speedtest) appear in Ignis' own dialog instead of the browser's. Removing a mailbox asks whether to delete its mail as well, with buttons that say what they do.
- Where a note only named another place, a button now takes you there: an extension that is off opens Extensions, an empty list offers its next step.
- The bell and the Overview's Recent list share what you have read: clearing a message in one clears it in the other.
- **Users:** editing an account and its profile is one dialog with three tabs (Account, Permissions, Profile) and one Save.
- **Virtual Machines:** Host devices is a view beside Machines instead of hiding behind the gear, in plain words (Device group, On its own, Moves with others).
- Plainer words in many places: Time, Update (Download, Ready to apply), Services and the Firewall page. Confirmations such as Saved appear as a short message at the bottom.

### 🧩 Apps
- **Web Station:** the web server and the PHP defaults are in the settings behind the gear, and the Mail tab is gone (a website still has Add mail). Web Station, Mail Server and Webmail share one list of certificates.
- **Surveillance:** adding a camera starts with how to find it (on the network, by brand, or by its stream address) and keeps the rest under Advanced. The camera dialog no longer fails when it opens before the settings have loaded.
- **TVs and players** have their settings in one place: Media Runtime, TV and players. Video Station, Photos and Audio Station keep only "Offer these folders to TVs", with a button that goes there. While no app offers a folder yet, the switch says "Waiting for a folder" instead of "Off".
- **Schedules:** Photos, Video Station and every website show their scheduled tasks. Game Servers' start, stop and console commands are scheduled in Schedules, with **Move to Schedules** for older daily tasks. Speedtest can run on a schedule.
- The Extensions page shows which NVIDIA extension fits your graphics card (NVIDIA GPU Legacy for Maxwell, Pascal and Volta, NVIDIA GPU for Turing and newer), and Media Runtime names it.

## 26.12.07

*2026-12-07*

### 🌐 Network
- Ignis sends its name with every DHCP request, also for a bridged network, so your router lists it by name ("ignis", or the name you gave it) instead of without one.

### 🧩 Extensions
- Arx DSM shows each machine the way Virtual Machines does: its address as soon as the loader has one (click it to copy), a button that opens the loader's setup or DSM on it, and its console.
- Updating or reinstalling an extension first stops the running extensions that build on it and starts them again afterwards. Reinstalling the Display Runtime or the Chromium runtime left the Local Desktop running on the old files: its browser crashed and was started again over and over until the Local Desktop was restarted by hand.

## 26.12.06

*2026-12-06*

### 🌐 Network
- **The router is set up in one place again.** Network & Firewall has its Router & DHCP pane back: the internet connection and every local network with its address, DHCP range and devices, on one page instead of spread over each network's card.
- **The internet side can have a fixed address.** Router & DHCP takes a fixed address for the adapter to the internet, with its gateway and DNS servers, for example when Ignis sits behind another router. Until now it always asked the provider by DHCP.
- **DNS servers beside a fixed address.** A network card set to a fixed address now shows the DNS servers right there, and fills in the gateway when the field is empty. A warning says so when no adapter gets a DNS server at all, because then Ignis cannot look up names.
- **Unusual traffic reviewed by AI on a timer.** Under Unusual traffic you can let the local AI look at new findings every 10, 15 or 30 minutes, hourly, every 6 hours or daily. The model only judges; what happens is your setting: only judge, block attackers from the internet, or also cut a device off from the internet for an hour when its own numbers are far out of the ordinary. At most five steps a run, and the bell tells you about each.
- Blocklists and countries update on their own at the interval you choose: every hour, 6 or 12 hours, day (as before) or week, or only by hand.
- "Turned away" counts since the firewall started and shows the same number on the Overview and on Blocked. It went back to 0 after every save, and the Overview kept the number from when the page opened.
- The Overview of Network & Firewall shows AdGuard Home beside the firewall while it runs: filtering on or off, its share of lookups blocked, the number of lookups and the networks it filters. Each card has a button that opens its settings.
- Unusual traffic: findings you allowed move to a list of their own below the open ones, and Block asks for how long: the block time you set (longer each time the address comes back), an hour, a day, a week or until you lift it.
- With the internet side and a local network in one address range (for example the provider's router at 10.0.10.1 and the local network 10.0.0.1/16), devices on the network reach the provider's router again.
- **Adapter names stay put across updates.** eth0, eth1 and so on stay tied to their network cards after a system update. Before, the names were given anew in the order the new kernel found the cards, and two could swap under the router, the firewall and AdGuard Home.
- The network map and the router list show the DHCP range with whole addresses (10.0.4.1 - 10.0.5.254), not only their last part.
- On the network map, "+ 22 more" under a network opens the list of all its devices, the online ones first; Show fewer folds it again.
- The network map shows a Gateway above Internet: your public IPv4 address and the address of the router in front of Ignis. Ignis asks a "what is my IP" service for it (the same as Dynamic DNS uses) every ten minutes while it has a default route.
- On the network map, a click on a network that hands out addresses opens its devices on Router & DHCP, the list filtered to that network; a network without DHCP opens its settings as before.
- Firewall: the addresses under Blocked, the blocked port scanners and the sign-in bans show the country they are used in, with its name on hover, or "your network" for your own devices. Ignis looks this up itself, in DB-IP's free country database (IP Geolocation by DB-IP), refreshed once a month; no address is sent anywhere. A big provider's server in Prague shows CZ, even when its network is registered in the US.
- Firewall: blocking a country now uses the same data as Blocked, so a country you block is where its addresses are used. The lists are made on Ignis itself from that data, without a download per country.
- Fixed: blocked countries were let through again after each daily update of the blocklists, until the firewall's rules were next saved or the computer restarted.
- **All DNS through AdGuard Home.** A new switch in AdGuard Home's settings answers every DNS lookup from the networks it filters itself, also from devices set to another DNS server such as 8.8.8.8. Beside it, DNS over TLS (port 853) can be blocked, so devices fall back to plain DNS. Both work on networks Ignis is the router of, are off by default, and stop when AdGuard Home stops.
- **AdGuard Home keeps its program up to date.** Once a week (or daily, or only when you press Check now) it looks for a new AdGuard Home release, checks the download against AdGuard's published checksums and switches over, keeping its settings. If the new version does not start within a minute, the one before comes back.
- AdGuard Home's Overview and query log are easier to read: each number has a coloured icon, and in Most asked for, Most blocked, Most active clients and the query log every site has a coloured letter (all entries of one site share a colour) and its name stands out from the rest of the address; clients have a coloured screen, the lists a bar for each count, and blocked lookups in the log are tinted red.
- Firewall: Blocked is easier to search. Pick **All**, **From the internet** or **From your network**, or type an address, a country, a port, a service such as NTP, an adapter or a reason, and all three lists follow. Each list sits in its own box with how many it shows; how often is a bar, ports carry their service's name, a port scan or blocklist hit stands out in colour, and times are in your language.
- Firewall, Protection: the Unusual traffic card is four boxes that look alike, two by two: Detection and Explain with AI on top, **Trusted devices** and **Always allowed** below (one under the other on a narrow screen). The two lists have a field and + at the top (for devices, a list where you tick several at once and search by name, address or MAC), the entries below with name and address. Always allowed was a card of its own further down.
- Unusual traffic follows those lists: findings about an address you always allow, or a trusted device, move to Allowed; take it off the list and its findings are open again, and it can be flagged anew.
- **Every time in the firewall in the unit you want.** The port scan window and block time, how long unusual traffic blocks an address, how often the AI review runs (now anything from 5 minutes to a day), how often the blocklists update (1 hour to 30 days) and the DHCP lease time (2 minutes to a year, or unlimited) are each a number with seconds, minutes, hours or days beside it. A time out of range is marked while you type and set to the nearest allowed one.
- AdGuard Home's card on the Overview shows the networks it filters as pills beside its switch.

### 🖥️ Interface
- Pages load much faster: the interface asks the box several things at once instead of one after another, and asks only once when several parts of a page want the same answer. The Overview is ready in about a second and a half instead of almost four.
- System Health answers in half the time: the driver check reads every app's details in one go.
- No thin edge around boxes in the light designs either: the current page in the sidebar, dialogs, menus, messages, widgets, windows and tab bars are set apart by their shadow alone, as in the dark ones.
- Confirmations show as a short message at the top middle, over the header, for five seconds, several below each other, on every page: also in AdGuard Home, AI, Sync and the two-factor settings, where they were a box inside the page. Errors stay beside what failed.
- Times follow the 12 or 24-hour clock of your profile everywhere: AdGuard Home's query log and lists, 21 more apps, the Firewall page, app tokens, deduplication and WiFi.
- Monitor: a single graphics card is named once, in its card's header, with its figures right in the card.
- Monitor: a long graphics card name shortens in the card's header instead of running past the card; the whole name shows on hover.
- Shortcuts where a card only said where to go: the blocked port scanners and sign-in bans, Explain without the AI running, the graphics card and UPS tiles on the Overview, each app under Sign-in protection, VPN's notes on access and networks, and the NVIDIA hints in Media and AI.
- When Ignis cannot be reached, one message at the top says so, instead of "Failed to fetch" beside every card on the page.
- Firewall: with the router on, its adapter to the internet counts as an Internet adapter, so Protection no longer warns that the blocklists match nothing.
- The browser's Back and Forward buttons now move between Ignis's pages and between the panes of Network & Firewall (not in the desktop layout).
- Overview: lines under Recent can be marked read, one by one or all at once. What you marked belongs to your account, so every browser you sign in from shows the same.
- **A clearer dialog for scheduled tasks.** New task and Edit are in three parts: what the task does (with its own settings right below), when (every day, on some days or once a month, then the time) and an optional name last. A line under the time says in words when the task runs and when it runs next.
- Schedules: the choices of an app's task, such as what Antivirus scans, are shown in your language, in the dialog and in the task's settings line (which showed the bare value, for example "all").
- Dialogs close with the Escape key, the top one first when one is open over another. A console or terminal inside a dialog keeps Escape for itself.

### 🧩 Apps
- AI: Providers, API and the engine moved behind the gear beside the ?, together with Acceleration and the engine log. The page's own tabs are Overview, Chat and Models.
- AI: the ROCm card said "Not ready" with ROCm installed, since Ollama names its ROCm part by version now (rocm_v7_2).
- AI: the hint about integrated graphics says plainly that they are often slower than the processor cores themselves.
- AI: Getting started can be hidden until the next sign-in, or for good for your account, as on the Overview.
- AI: the Discard and Save buttons under the engine settings have their usual size again.
- App Station: Stirling-PDF gets a folder for automatic processing, on a volume or in a share. Files put in it are processed by its pipeline and the results land beside them. An installed app's folders can now be changed under Options; Apply installs it again with the new folders and keeps everything else.
- **Timed scans on the Antivirus page.** The overview has a Timed scans card: add a scan with its days, time and what to scan, switch one off or on, change or delete it, in the same dialog as on the Schedules page. They are Schedules tasks and are listed there too.

### 💻 System
- The power button now works on laptops, mini PCs, tablets and handhelds that send it the newer way (Modern Standby: AMD Ryzen and Intel machines from about 2018 on, Lenovo Legion Go and similar): a press shuts Ignis down. Desktops, servers and virtual machines already worked.

## 26.12.05

*2026-12-05*

### 🖥️ Interface
- Appearance offers designs instead of a separate light/dark switch and wallpaper: each wallpaper comes with the mode it looks right in (Mist and Dunes light, Graphite, Northern lights and the other dark pictures dark), and Ignis comes as Ignis Light and Ignis Dark. A wallpaper chosen before brings its mode with it. Surface, layout and colour stay free.
- The Overview's "This appliance" names the Ignis version and its update state under its title. The board picture fills the left and grows with the space; on the right, tiles for processor, board, BIOS, memory, kernel, graphics card and UPS in two columns, and under them a Network and a Drives section: each network card with its driver (such as igc or atlantic), each drive with its type and size. On a narrow screen the picture moves under the tiles. What's running, System Health and Recent use the same lettering, and System Health no longer grows tall on smaller screens.
- In the light designs the cards' title bars, the boxes inside the cards (on app pages and the network map too) and the numbers under a page's title take on the picture's colour, as they do in the dark ones, instead of a cold grey or white. The numbers' names are no longer in capitals.
- Ignis Dark is the design a new browser starts with. A design you picked stays.
- The sign-in page starts with an empty account name instead of offering root every time. Your browser can still fill in a saved sign-in.
- Passthrough moved from the sidebar to a gear on Virtual Machines.
- Storage is in the Host section of the sidebar, beside Monitor: it holds the box's volumes, Storage Health and the Analyzer, not only what the machines use.
- **Local Desktop: the Ignis desktop on a monitor at the box.** The new Local Desktop app (Apps) shows the desktop you know from the browser on a monitor plugged into the box itself, with a keyboard and mouse there. It starts on its own when a monitor is plugged in. You sign in every time; after the idle time you set it locks itself back to the sign-in, and it switches the monitor off. Its page sets the graphics card, resolution, size, keyboard layout and both times. Ctrl+Alt+F1 shows the text console, Ctrl+Alt+F7 the desktop again. It needs the Display Runtime and the Web Runtime.
- **Your desktop follows you.** The desktop layout's icons, their names and places, pinned apps and wallpaper, your own picture included, are now kept with your account on Ignis instead of only in one browser, so every browser and the box's own screen show the same desktop. Which windows are open stays with each browser.
- Moving and resizing a window on the desktop costs less processor time: only the window moves, the pages in the other windows are no longer drawn again with every mouse movement.
- Desktop windows keep their size when the page loads again. A window taller than 720 or wider than 1280 pixels came back smaller each time.
- **Language and time format follow your region.** Both have a new choice, Automatic, which is now the default: the language of the country your device's time zone is in (English where Ignis does not speak it) and the 12- or 24-hour clock as that country writes it. In Germany that means German and 24 hours, even in an English browser. On the box's own screen it goes by the box's time zone. A language or time format you pick yourself stays. If your account was set to a language before, pick Automatic once under your name › Language.
- **The box's time zone is set for you.** As long as nobody has chosen one, the first sign-in of an administrator sets the box to the time zone of their browser, instead of leaving it on London's time (UTC). The bell says so, and System › Time shows where it came from; choosing one there keeps yours.
- **Settings sit where you look for them.** Many pages are simpler, and settings that belong together moved together: Storage has a Disks pane (spin-down included) and TRIM per volume beside compression and deduplication; System groups Name & access, Sign-in protection and CPU & memory; Schedules lists every timer of the box; fail2ban's bans moved out of Services; machine backups live in Backup & Sync; container routes in Web Station; app passwords of Calendar & Contacts and Audio Station in your profile.
- App pages have one save bar: switches and buttons act at once, a settings view keeps your changes until you press Save or Discard. Their questions and messages appear in the interface's own dialog, also above an open dialog of the page.
- App pages have no controls left in the browser's plain look: a file field's button, sliders and colour fields match the interface, and the remaining small buttons (the eye in a key field, Android's keys, the network map's ⋯) use its font.
- Extensions: the page has no Stop button any more; a gear holds the daily automatic update and what happens after a system update.
- **App Station is now the 1-Click tab of Containers.** The popular self-hosted apps (Jellyfin, Plex, Immich, Nextcloud and the rest) install from Containers › 1-Click instead of a sidebar entry of their own, beside the containers and compose projects they become. Links and bookmarks to App Station open that tab.

### 🌐 Network
- **One card per network.** Network & Firewall now has four tabs: Overview, Networks, Firewall and Network boot. Networks shows every network adapter, WiFi card and network for your machines as a card, with its address, zone, router role and who is attached (machines, LXC and Docker). Edit opens all its settings in one place: Address, Zone, Router & DHCP, Members and Links. You no longer have to look in Virtual Networks, Adapters, Zones and Router. A click on a network in the Overview's map opens it too. The DNS servers, IPv6, VLANs, bonds and the WiFi country are behind the gear on Networks.
- Virtual Networks left the sidebar: your networks for machines are cards under Network & Firewall › Networks. Old bookmarks and desktop icons open them there.
- The firewall's parts (Access, Protection, Outgoing, Port forwards and Blocked) are sub-tabs of Firewall, shown while the firewall is on. "From the internet" moved to Access, links between adapters moved into each network's Links.
- Every adapter has its own card, also one that carries a bridged network or VLANs for your machines: those networks are shown inside its card with their address, zone and who uses them, and a click on one opens it.
- **The firewall in plain words.** Firewall › Access now opens on a switch, who may reach the box (my networks, only my home network, or only the addresses you type) and each app or service by its name with Home network, Internet (only the adapters facing the internet), Everywhere or Off. Ports, adapter chips, rules, ping and trust are behind the gear as Advanced settings. With the firewall off, the page says so in one line.
- **Explain with AI, ready in one click.** With the AI app installed, Firewall › Protection › Unusual traffic shows which local model explains findings, and offers to download the one made for it (gemma3:4b, about 3 GB, no graphics card needed: a few seconds per answer on a desktop processor, about half a minute on a small one). Explanations now come in your language with the informal address and without advice to block. Explain only appears once a model is there, and never uses an embedding model that cannot write text.
- **Shares stay reachable and visible when the box's address changes.** SMB and the box's entry in the Windows and Mac Network now follow every address change, also when the network adapter's address moves to a bridged network for machines or back, when it comes late after the start, and when SMB is switched on later on Services. Before, SMB could stay reachable only from the box itself and the box was missing from the Network until a restart. A box already in that state repairs itself within five minutes of the update.
- **A bridged network keeps its address from the router.** When you build a bridged network for machines on an adapter that gets its address by DHCP, the bridge now renews that address with the router and follows the router if it hands out another one. Before, the address was never renewed after the bridge was made: once the router's lease ran out, it could give the address to another device.
- **An adapter in a bridged network keeps its settings.** Firewall rules and opened ports, the DHCP server, network boot, AdGuard Home, the DNS server, Live TV for other players and the media servers (DLNA, Play on) now apply to the bridged network an adapter is in. Before, they stopped working on that adapter as soon as a bridged network was built on it.
- More apps follow a new address of the box without a restart: calls in Chat & Calls, DLNA and Play on in Audio Station and Video Station, the IPv6 portals of SAN Manager, the fail2ban exception for your home IPv6 network, and app screens when IPv6 is switched on or off.
- High availability: a linked host whose address changed is reached at its new address. Before, it showed online but moving and copying machines to it failed.
- Backup for computers: the certificate names only the box's network addresses, not Docker's, a VPN's or changing IPv6 privacy addresses, and a new certificate no longer interrupts a backup that is running.

### 🔒 Security
- **Pick for each service which network adapters reach it.** Under Network & Firewall › Access, the list "Listening on this appliance" now shows every service with a chip for each network adapter: lit means the service can be reached through that adapter. Click a chip to switch it, for example SMB only on the adapter of your home network and not on the one for guests or cameras. The firewall closes the service on every other adapter, and SMB is then only offered and announced in the Windows and Mac Network where it can be reached. The adapter your browser comes through cannot be switched off for the web interface.
- **The bell only tells each user what they may see.** Disk and storage warnings go to users with the storage permission, the firewall's self-check to network, scheduled tasks to schedule, extensions to extension, updates, certificates and the rest of the hardware to system, and what an app reports to those who can open that app. Before, everything went to administrators only, and other users saw nothing.
- Remote Desktop sessions could reach any IPv6 address, the box's own services included, while IPv6 was on. They now reach only the computer they are for.
- AI: its background workers only take jobs the AI app itself created.
- FTP and SFTP: a user switched off in the FTP settings could still sign in. Fixed.
- **App passwords are stored encrypted.** The password an app password keeps for SMB and for music players (Subsonic) is now sealed with a key only the box can read, also the ones you made before. If that key is ever lost, the bell tells administrators and Users offers to reset it; SMB then needs the app password made again.
- Network & Firewall: one Always allowed list, also used by fail2ban as its never-ban list. "From the internet › Extensions" in Zones became the adapter chips of each service; your choice is taken over the next time you save. The firewall's switch is on the Overview, its log beside the port scans.

### 💾 Storage
- **Disks that come later are mounted.** A volume whose disks arrive after the start (a USB enclosure switched on later, a slow disk) is mounted when they arrive, instead of staying unmounted until the next restart.
- Backups of machines and containers, scheduled exports, Surveillance and Live TV recordings are no longer written onto the system disk when their volume is not mounted. They are skipped with a message, and recording starts by itself once the volume is back. Photos looks again within ten minutes when a library folder was missing.
- **SSD cache for a volume.** An SSD can speed up an ext4, XFS or Btrfs volume as a read cache, added and removed while the volume stays in use; on two or more SSDs in RAID 1 or 10 it can also cache writes. ZFS pools get the same through L2ARC and a mirrored log device. Only disks that are free can be picked; nothing on a disk in use is ever touched.
- Making a volume suggests the redundancy that fits the number of disks you picked.

### 💻 Machines
- **A physical disk can hand itself to the machine.** A disk you give a machine whole (Physical disks) now goes to it as itself on a SCSI bus, like a physical RDM on ESXi: the machine sees the disk's real model, serial number and firmware and reads its S.M.A.R.T. values and temperature, so a NAS system in the machine can watch its own disks. Switch it on per disk with "The disk itself"; the machine can then also update the disk's firmware, lock it with a password or erase it, so only do that for a machine you trust with the disk. Off, as before, the disk is emulated. NVMe disks are always emulated; to give one its own identity, pass its controller through as a PCI device.
- **New machines start from the guest system.** Pick the guest system first and the machine is filled in for it (Windows 11: TPM, Secure Boot, 4 cores, 8 GB, a 64 GB disk), with its system disk made right away. Creating a machine with the name of an existing one no longer overwrites its disk. Docker pulls the image when you create the container, compose projects are grouped with Up, Down and Logs, and LXC containers look like machine cards.
- **3D in machines works on Intel and AMD graphics.** The check before starting a machine with VirtIO 3D looked for the Vulkan driver under a wrong name and always said it was missing.

### 🧩 Apps
- NVIDIA GPU no longer says it works better with Docker. The driver lets containers use the graphics card when Docker is there, but it doesn't need Docker.
- **Web Runtime.** Chromium is now an extension of its own, the Web Runtime, shared by the Web Browser and the Local Desktop; the Local Desktop no longer needs the Web Browser app. An installed Web Browser brings the Web Runtime with its next update.
- Settings you switched off stayed on in several apps: online lyrics and the Subsonic server in Audio Station, DLNA and Play on in Audio and Video Station, sound and GPU motion detection in Surveillance, forced shutdown in UPS, PHP modules and proxy options of websites in Web Station, the app mode of Windows Apps and the block lists of AI. Fixed.
- When an extension update fails, the previous version is started again instead of staying stopped. Extensions installed by the automatic update after a system update start even when the update takes long.
- App Station opens the ports of its apps right at the start, not only once Docker is up; before, apps with host networking (Plex, Home Assistant) were unreachable after every restart.
- Remote Desktop reaches computers given by their name again.
- UPS: a UPS connected or switched on after the start is found within two minutes.
- Antivirus watches the uploads to shares that were added or chosen after it started.
- Webmail comes back by itself when it started before Web Station was ready.
- Live TV uses a Display Runtime installed or removed later without a restart, and other players reach it on adapters that came up after the start.
- Office Editor follows a new port of the interface.
- The Local Desktop starts again by itself when the box's certificate is renewed or the interface moves to another port, instead of showing a certificate error.
- SAN Manager starts targets whose disk or volume came up after it, within five minutes.
- NVIDIA GPU: after a system update, Docker lost its NVIDIA runtime and the open driver its firmware until the next reinstall. Fixed, and a second NVIDIA card now gets its device too.
- **One DLNA server for Video Station, Audio Station and Photos**, in the Media Runtime. It takes over the settings of the old servers of each app.
- The Graphics Runtime is now called **Display Runtime**: one package for everything graphics, the screen at the box included.
- Apps updated with this release need this system version or newer.
- The Web Browser and the Local Desktop show Chromium's own menus and error pages in your language; they were always in English. The Web Runtime is about 185 MB smaller: it keeps the languages Ignis speaks.
- Audio Station and Video Station are about 10 MB smaller each: their own DLNA server copies are gone, the one in the Media Runtime serves both.
- An app update no longer fails and goes back to the old version when one of the app's programs is still running at that moment (seen with the Display Runtime).
- Drive: on the Conversions tab, Convert a folder and Add folder ask which folder, instead of using the one open under Files; a whole share can be converted too. In the share list, New share and Add a server are a + beside their headings, and a share's pencil sits in its row.
- Antivirus can scan the system too: pick System beside the shares. What it finds there is reported and left in place, never moved to quarantine. The overview is tidier: the scan choices sit in one line, the virus definitions show their last and next update and their size, and their date appears in your language.
- Windows Apps calls its bottles environments now: each program, or a few that belong together, runs in an environment of its own. The page says what it does instead of naming the software underneath (Windows settings, Version). Only the words changed; nothing to do.
- Windows Apps no longer says "No program is open" over programs that are running. In programs-without-the-desktop mode the list of open windows stayed empty, so the page covered running programs and switching between them did nothing. The programs were never closed.
- App pages show their texts in your language right after an app update. Changed texts of an app updated while the interface was open stayed in English until the browser was reloaded.
- **Windows Apps: back to a running environment without restarting it.** A running environment now has Show programs or Show desktop, which opens it as it runs, with its programs still open, also after you left the page or closed the browser. Before, the only button was Open desktop, which restarted an environment running without its desktop and closed its programs. Switching that one to the desktop is now the button Restart with desktop, and it still asks first.
- Android Apps: with Android open in two tabs or windows, the two no longer take the screen from each other in turn. The other one says where Android is open and waits for Reconnect.

### 🎮 Graphics
- **NVIDIA GPU Legacy: older NVIDIA cards work again.** The new extension NVIDIA GPU Legacy brings NVIDIA's driver 580 for the cards the current driver no longer supports: GeForce GTX 750 to GTX 1080 Ti, GT 1030, TITAN X, Xp and V, Quadro M and P. It does everything NVIDIA GPU does, for Docker, AI, the Display Runtime and 3D in machines; you install one of the two, and Driver Check names the right one for your card. Before, NVIDIA GPU started on these cards without error but could not use them; now it says which extension the card needs.
- The Display Runtime draws on older Intel graphics too (Haswell, Broadwell and earlier, through Mesa's crocus), where it used the processor before.
- **One FFmpeg for everything.** Ignis now has a single FFmpeg, Jellyfin's 8.1.3 with its patches, in the Media Runtime 1.1.0. Video Station, Live TV, Surveillance, Drive, DLNA and the app screens all use it, with Quick Sync and VAAPI on Intel, NVENC on NVIDIA, Jellyfin's HDR tone mapping and AV1 encoding (SVT-AV1, libaom). The choice between two FFmpegs on the Display Runtime's page is gone. The Display Runtime 1.6.0 is about 227 MB smaller to download and about 550 MB smaller installed; it needs the Media Runtime 1.1.0.
- **One Mesa, in the Media Runtime.** The graphics drivers (Mesa for OpenGL and Vulkan, the VAAPI and Quick Sync drivers) and VirtIO GPU (3D) for machines moved from the Display Runtime into the Media Runtime 1.2.0, so there is one copy for everything. The Display Runtime 1.7.0 keeps only the screens of the Web Browser, Windows Apps, Android Apps, Remote Desktop and the Local Desktop, and is 20 MB to download instead of 104 MB. The Video Compute page is gone; the Media Runtime has its own page with FFmpeg's hardware paths, VirtIO GPU (3D) and every graphics card with what it does for video. Both together are about 40 MB smaller installed. Vulkan for machines (Venus) finds the host's Vulkan driver now; before, it found none. 3D for machines needs this system update together with the new Media Runtime.
- Subtitles burned into a video are visible; they had no font.
- FFmpeg finds the graphics card's Vulkan driver, on Intel and AMD; before, Vulkan filters and Vulkan decoding found no device.
- AMD graphics cards are shown with their product name.

### 🔧 Smaller fixes
- Choosing a time zone overwrote the system's UTC time zone with the chosen one, so programs that ask for UTC got your local time. Fixed, and repaired on boxes where it happened at the next start.
- **The Let's Encrypt certificate renews itself**, 30 days before it ends and with all of its names. Before, only the box's own certificate did, and a Let's Encrypt one ran out after 90 days unless you asked for it again. When a renewal fails, the bell says so and it is tried again every 12 hours.
- Your own time servers are used right after a system update, not only after the next restart.
- AI: the bar of a model download counts the whole model. It went back to zero for each of the model's small parts after the big one.

## 26.12.03.1

*2026-12-03*

### 🌐 Network
- **Blocking from the Blocked tab works.** Blocking an address there answered "switch the firewall and unusual-traffic detection on first" even with both on.
- **Unusual traffic works when you switch it on from the page.** Switched on in Network & Firewall, rather than already on when Ignis started, the detector could not see Ignis's own addresses, its gateway or its DNS servers until the next restart: connection floods against Ignis were not counted and nothing was blocked automatically. Neither it nor the firewall's watcher keeps your session's sign-in in its environment any more.

### 🧩 Smaller fixes
- Web Browser: Chromium 158.0.8127.107, the newest release.
- Calendar & Contacts: the password library libpass 1.9.6.

## 26.12.03

*2026-12-03*

### 💻 Machines
- **A virtual machine can no longer be given all of the host's memory.** The host keeps 2 GB for itself, so a machine gets at most the rest. Before, an 8 GB machine on a host with 8 GB started fine and was ended by the host as soon as the guest really used its memory, for example while DSM was installing a package. The editor shows the limit beside Memory, and a machine set higher than this host can give asks to be lowered before it starts. New DSM machines from Arx DSM start at what the host can give when that is under 8 GB.
- **The host's memory goes further.** When memory runs short, the pages used least are now compressed in memory, typically to a third, instead of the host ending a machine. It is on by default and can be turned off on System > Host > Memory.
- **Machines of one kind can share their memory.** On System > Host > Memory, "Merge identical memory of the machines" keeps one copy of pages that are the same in several machines, such as two DSM or two Windows machines. It is off by default, because it costs some processor time and lets machines learn a little about each other's memory.
- **Memory a Linux machine frees goes back to the host.** Before, a build or a large copy inside a machine kept that memory away from the host for as long as the machine ran. It is set per machine under Extended settings ("Return freed memory"); a Windows machine can use it with the virtio balloon driver. DSM machines from Arx DSM use it too.
- **The RAM ring on a machine's card shows what the guest really uses.** It showed how much of the host's memory the machine held, and a guest that had touched all its memory once read 100%: a DSM machine using 30%, a Windows machine, any machine after a large copy. The figure now comes from the guest itself, the same as its own task manager shows. A guest without the virtio balloon driver (Windows without it, DSM without the driver in its loader) shows no memory ring instead of a wrong one. System > History still shows what each machine holds on the host.

### 🌐 Network
- **The router works without the firewall.** Router mode (internet for your local networks, what each network may reach) and its DHCP now run whether the firewall is on or off. Switching the firewall on or off only changes the filtering, and the devices on your local networks stay online while you do it. With the firewall off, Ignis itself is open on the adapter to the internet; the Router and Firewall tabs say so. Port forwards stay part of the firewall.
- **The firewall has a tab of its own.** Network & Firewall > Firewall holds its on/off switch, its state, how much was turned away and its log setting. The "firewall is off" note now shows only on the firewall's own tabs, not on Overview, Router or Adapters.
- **Network boot no longer needs the firewall on.** The DHCP service it answers through starts with network boot.
- **The router and the firewall check themselves.** Every minute Ignis compares what you set with what runs: the firewall's rules, the router's internet sharing, each local network with its address, the DHCP server where it is on, DNS where Ignis hands itself out as the DNS server, and IPv6 staying off. What is wrong shows on the Overview and Router tabs, and as the new Network tile in System Health, each with a button to the place where you fix it. A problem also rings the bell.
- **The firewall can watch for unusual traffic.** Network & Firewall > Protection has a new card, Unusual traffic, off by default. It learns what is normal on your network (7 days to begin with) from connection data only, never from what a connection carries, and it runs on Ignis itself, without a GPU or an online service. "Watch only" lists what it finds on the Blocked tab and rings the bell: port scans and connection floods from the internet right away, and once it has learned, a device that suddenly sends far more to the internet than usual, contacts many new destinations, uses unusual ports, sweeps your local network or makes far more DNS lookups. "Block automatically" also blocks an address from the internet by itself when it floods a service with connections, for an hour to begin with and longer each time it comes back; every block is listed and can be lifted with one click. What a forged sender address could cause, such as a port scan, is reported for you to decide instead, so nobody can get someone else blocked. A device of your own network is cut off from the internet only when you confirm it: Ignis shows its name and MAC address first, and goes ahead only for a device with a fixed address or a DHCP lease it has held for an hour. The cut holds for all its addresses, IPv6 included, ends when you lift it or its time runs out, and the device can still reach your network and Ignis meanwhile. Ignis itself, its gateway and DNS servers, the management addresses, whoever signed in to Ignis, an allow list and the devices you mark as trusted are never blocked. With the AI extension running a local model, "Explain" says a finding in plain words.
- **One change, one reload.** Switching the firewall, saving a router change or extensions starting one after another at boot now load the firewall's rules once instead of several times in a row. A rule someone removes by hand is put back.

### 🖥️ Interface
- **System > Host lines up.** Hostname and Uploads sit one above the other beside the web interface ports, and Virtualisation and Memory share the row below, without empty space between the boxes.
- **The help texts describe Ignis as it is now.** Many still named things that have changed: the firewall as an extension, Network Shares as an app of its own, the old runtimes, Settings buttons where the gear is now, and the Schedules tab. Button names, the Users page, the roles and where to restart or shut down the host are now right everywhere, in every language.
- **"Last run" on Schedules** is a date and time instead of a raw timestamp, and removing a USB or test device in the machine editor looks like removing any other device.
- **The bell takes you there.** Clicking a notification opens the page it is about, on the right tab: an update on System > Update, a full disk on Storage, a drive warning on Storage > Health, a fan or temperature on the hardware page, a blocked address on Network & Firewall > Blocked, an extension's alert on its page.
- **"Update available" on the overview opens System > Update**, not whichever pane System was last left on.
- **Dialogs look like one piece** with the glass design: the box was a muddy grey with a lighter bar at its foot.

### 🛠️ Fixes
- **Virtual machines on NAT start.** NAT is the network a new machine gets by default, but the machine stopped at once with "network backend 'user' is not compiled into this binary". NAT now works: the guest gets its address from Ignis and reaches the internet and your network, and nothing from outside can reach it. A guest on NAT cannot reach Ignis itself; a machine that should use Ignis's shares or services belongs on a bridged network.
- **An imported OVA joins your network.** Importing an OVA or OVF (such as Home Assistant) gives the machine an adapter on your first virtual network bridged to the LAN, so it can find your devices and be opened from the LAN. Only without such a network does it start on NAT.
- **Share links work again in Drive, Photos and Video Station.** Since 26.11.22 making or showing a link could fail, so Shared by me stayed empty once a link existed, and converting a video from Drive could not reach the server.
- **A RAID 1 volume reads as mirrored on Storage.** It said "no protection against a drive failing", although it survives one drive failing.
- **A phpMyAdmin website has its icon** on Web Station again.
- **The network map shows the firewall as it is.** After switching the firewall off, the Ignis box on the Overview map could still say "Firewall on" with a count of what was turned away.
- **The browser no longer has to accept a new certificate after a restart.** When the network came up late at boot, Ignis issued its certificate again without the appliance's address, so the browser warned again and the restart page waited forever. The certificate now keeps every name and address it had.
- **Devices on your local networks get an address right after a restart with the firewall on.** The firewall loaded before the DHCP server and kept DHCP and DNS closed until it looked again, up to 15 seconds later.
- **The firewall's log records connections to Ignis again.** Since 26.11.20 the log of what was turned away (Blocked > Recent, Top addresses and Top ports) only had outgoing and forwarded traffic; what was dropped on its way to Ignis itself was never written down. Broadcasts stay out of the log, as before.
- **A renewed certificate no longer shows an error page.** When the certificate was renewed (for example because a second network card got an address), the web server restarted and the open page showed error 500. It now takes the new certificate without dropping anything.

## 26.12.01

*2026-12-01*

### 🖥️ Interface
- **App screens and consoles react faster.** Chrome and Edge now show each picture of the Web Browser, Windows Apps, Android Apps, Remote Desktop and virtual machine consoles as soon as it arrives, instead of holding it back to smooth the stream. On the home network that is about 10 to 20 ms less per picture, and more over WiFi. Firefox keeps its own delay.
- **App screens stay smooth on a slow connection**, such as from outside or over mobile data. A whole new page or a scroll no longer arrives as one big burst that stalls the picture: the picture keeps within what the connection carries and sharpens a moment after it stops changing. In a test at 2 Mbit/s the delay from arrival to picture fell from about 150 ms to between 4 and 50 ms, without dropped pictures. On the home network the picture stays as sharp as before.
- **An app screen that does not change shows its picture right away.** Opening the Web Browser on a still page, an idle desktop or a waiting console could leave the window empty until something on the screen moved.

## 26.11.29

*2026-11-29*

### 🖥️ Interface
- **Every button shows an icon beside its word**, across the interface, in dialogs and on every app's page, so actions are quicker to tell apart. The account menu's My profile, Change password, Two-factor sign-in and Sign out have their icons too.
- **Dialogs blur and dim the page behind them again.** An animation had switched that off, so the page showed sharp through every dialog.
- **The desktop's shortcuts lost their thin white ring**, like every other box.
- **A virtual machine's addresses are copy buttons** instead of text links.

### 🛠️ Fixes
- **Email from the appliance reaches more mail servers.** Ignis introduced itself to the mail server with a name that was no host name, and servers that check it turned the email away. Microsoft 365 and Outlook got no answer at all, because Ignis stopped waiting before their server replied. When sending fails, the test on System > Email now shows the mail server's own reason, such as a wrong password, instead of just "Error".

## 26.11.28.1

*2026-11-28*

### 🌐 Network
- **Two network cards on the same network answer through the right card.** Answers to the second card's address left through the first card, so a WireGuard phone or laptop set to that address never connected. Each address now answers through its own card, also after a new DHCP lease, a fixed address or a virtual network on the card.
- **Changing the card your browser uses** waits to be kept again with two cards on the same network: the 90-second undo looked at the wrong card.

### 🖥️ Interface
- **App screens** (Web Browser, Windows Apps, Android Apps, consoles) use the fast UDP connection on an address the appliance got after the screens' service started, instead of falling back to TCP until a restart.

### 📦 Apps
- **Calendar & Contacts:** phones, DAVx⁵ and Thunderbird find the calendars and address books with the appliance's address alone (`/.well-known/caldav` and `/.well-known/carddav`).
- **Download Station:** a magnet link without trackers finds its peers on a fresh install too; before, it could wait a long time for nothing.
- **App Station:** removing an app also removes the Docker images it brought, unless another app or container still uses them.
- **Game Servers:** a deleted server's container no longer stays behind and keeps its ports.
- **Video Station and Drive:** after the Graphics Runtime was installed or updated, conversions went back to the graphics card only an hour later; now within two minutes.

## 26.11.28

*2026-11-28*

### ⚠️ Changes you may need to act on
- **Web & Mail: the 26.11.27 package could not start its web server.** nginx and PHP were missing libraries, and BIND and memcached were not in the package at all. The new package has everything again; it updates itself after the system update, or update it under Extensions.

### 🌐 Network
- **Two network cards on the same network keep their addresses.** One card answered for the other's address, so the appliance gave up its address and took a new one, a different one on every start. Each card now answers only for its own addresses.
- **A network card without an address of its own** (some boards ship a second card with an empty one) keeps the same address and the same name on every start, also when another device is switched off in the BIOS. Before, it got a new random address each time, so the DHCP server handed it a new lease, and its name could change to something like eth126.
- **The interface address without https://** — typing the address with :8443 but without https:// opened an empty page. It now goes to the interface.
- **A WiFi card coming up** no longer takes the addresses of the wired cards away for a few seconds.
- **Intel WiFi cards** (such as the AX211) find their firmware and see networks.

### 🖥️ Interface
- **Overview:** the appliance's card now shows the whole machine across the full width — a picture of the board, the processor, board, BIOS, memory, kernel, graphics card, the network cards and the drives — with what runs, System Health and the latest messages below it. The tiles at the top show CPU, RAM and storage use as rings, the drives, the network cards with a link and the hottest temperature, then what runs, the apps and the uptime.
- **Info:** without the Ignis banner; this install and the credits are at the end of the page.
- **The terminal under System** shows the shell again; it stayed empty.
- **Containers** no longer shows up for a few seconds after a reload on an appliance without Docker.
- **Settings pages** no longer fail now and then with "the extension … is disabled".
- **Network boot** lists the ISOs on the data volume.

### 📦 Apps
- **Video Station:** MP4, MOV, AVI and WebM videos reach TVs and other DLNA players.
- **Audio Station:** DLNA players see the music, and Play on keeps working after the settings are saved.
- **Photos:** shared links keep their names; People counts who is left after removing someone.
- **Live TV:** switching channels on a single tuner works, and slow channels start faster.
- **Download Station:** a magnet link is one row, and removing it removes its files.
- **Backup & Sync:** files downloaded from a backup keep their names; Cloud Sync's folder picker shows the folders.
- **Game Servers:** backups and the Files tab list what is there.
- **Web & Mail:** the database dumps list shows the dumps.
- **LED Control:** the page sees the controller running.
- **NVIDIA:** on an appliance without an NVIDIA card, the driver says so.

## 26.11.27

*2026-11-27*

### ⚠️ Changes you may need to act on
- **Monitoring API: the key only in a header.** Home Assistant, Prometheus, ioBroker and other apps that read the monitoring API must send the key as `Authorization: Bearer <key>` (or `X-Api-Key: <key>`). A key in the address (`?key=`) is now refused, because addresses end up in logs. If you used `?key=`, make a new key under System › API — the old one may be in a log — and paste the updated configuration from **Connect an app** into your app.
- **WiFi, Live TV and the NVIDIA driver need their new packages** for this release's kernel. Extensions update themselves after the system update; until they have, those three do not start.

### 🔧 Hardware
- **Driver Check on Info:** every storage, network, WiFi, display and USB device with the driver it uses. A device without a driver says why and what to do: the system has a driver that did not load, or an extension carries one (WiFi, Live TV, NVIDIA GPU) that you can install, start, or get again for this release. A device whose driver could not load its firmware, or a WiFi card whose radio is switched off by a switch or in the BIOS, is shown too. Bluetooth devices are listed as not supported, without a warning. You can switch off the warning for hardware you don't use; System Health on the Overview counts the rest.
- **System Health on the Overview:** one tile each for storage, drivers, temperatures, fans and the UPS, green, yellow or red, each opening the page that explains it. **Clear** puts away a warning you know about until it gets worse or comes back. Home Assistant and Prometheus can read the same tiles through the monitoring API.
- **Hardware alerts:** Ignis now tells you under the bell, and by email, webhook or the app if you route them there, when a disk's SMART counters rise (replaced, unreadable or uncorrectable sectors, cable errors), when a fan stops, when the CPU or a disk stays too hot, and about file system and RAID errors. The limits are yours to set under System › Email & notifications. Disks that have spun down are not woken for it.
- **Processes in the Monitor:** every process on the host with its CPU, memory and disk use right now, its details, and ending one. Ignis refuses to end what it cannot live without, and asks twice for what belongs to it, an extension or a service.
- **System log on Info:** the kernel log and the system log with search, and how the machine booted: its kernel command line and the modules loaded.
- **This machine on Info:** the board, BIOS, processor and memory modules beside a picture of the board, which you can replace with a photo of your own machine.
- **Frequency statistics on the CPU page:** how much of the time the processor spent at each clock since the start, as the kernel counts it.
- **Download logs on Info:** the hardware and boot logs as one zip for a support request — kernel log, devices and drivers, extensions with drivers, network, disks, how the system booted — with passwords, keys, tokens, email addresses and serial numbers taken out. The page's help lists what is removed.

### 🛠️ Fixes
- **A physical disk passed through to a virtual machine stays the machine's after a restart.** A disk set up in DSM in an Arx machine (or any disk carrying another system's RAID) was taken by Ignis at startup: Storage showed it as "In use by something else", the machine would not start, and the disk could not be added back. Ignis now only brings up its own RAID arrays, lets go of anything it still holds on such a disk before machines start, and Storage says which machine the disk is passed through to. Nothing on the disk was changed, so DSM finds its volume as before. In the machine's settings, a passed-through disk that is missing or held by the host stays in place with the reason, and **Release** frees it.
- **The installer leaves other systems' disks alone:** installing or updating Ignis on a machine that also holds disks from a Synology or another NAS no longer starts that NAS's RAID arrays.
- **A machine whose passed-through disk is not connected** no longer starts without it; it says the disk is missing instead.
- **The machine card shows a passed-through disk's real size** instead of "9 B".

## 26.11.24.2

*2026-11-24*

### 🔒 Trusted HTTPS without a warning
- **Ignis has its own certificate authority:** install it once on a computer or phone, and the browser trusts your Ignis by its address and its name, with no warning. System › Host › Certificate has the download; the page's help says how to install it on Windows, macOS, iPhone, Android, Linux and in Firefox.
- **The certificate keeps itself current:** it is renewed on its own before it runs out, and when the appliance gets a new address or name. Devices that installed the authority keep trusting it.
- **It can only vouch for your own network:** the authority is limited to private addresses and local names, so even its key could never stand in for a website on the internet. For a public domain, Let's Encrypt stays the right choice.
- New installations start with it. On an existing Ignis, choose **Use this Ignis's own certificate** under System › Host when you want it.

### 🛠️ Fixes
- **Downloading a system update** no longer fails with "Failed with status: 504" when Ignis is reached through a reverse proxy. The download runs on the appliance, and the page follows it until the update is ready.
- **The sign-in page** no longer says only the installer's account can sign in: any Ignis account can, and admins add them under System › Users.

## 26.11.24.1

*2026-11-24*

### 🛠️ Fixes
- **Storage:** once a storage volume existed, the Storage page listed no drives at all, so a newly added disk could not be seen or used. All drives show again, and if the list cannot be read the page now says why.
- **Disks added while running (Ignis as a virtual machine):** a disk hot-added in Proxmox, QEMU or Hyper-V now appears without a restart.
- **Refresh on the Storage page looks for new drives:** a drive plugged in while running that the system was not told about (a SATA port with hot-plug off in the BIOS, older SCSI and RAID cards) shows up after Refresh instead of only after a restart.
- **Storage names the right drive after drives were added:** adding a drive or controller can change the drives' order, and Storage could then show the wrong drive as part of a volume and skip the warning before erasing the right one. Each volume's drives are now found by what is on them.

## 26.11.24

*2026-11-24*

### 🎨 Interface
- **No more thin light borders:** cards, fields, menus, dialogs, windows and the extension pages no longer have a light edge around them, in the solid and the glass look. In dark mode, fields stand out by their fill.

### 🛠️ Fixes
- **Antivirus:** "Update now" said an update was already running from the first timed update on, until a restart. Definitions now update by hand again, and clamd and the new-files watcher no longer keep the scan or update lock.
- **Live TV:** each live channel you stopped left a finished FFmpeg process behind until Live TV restarted. They are cleaned up now.
- **Web Station:** a scheduled task that leaves something running in the background no longer stops its later runs ("still running from before").
- **WiFi:** after a restart of the WiFi extension, the system kept using the old list of drivers until a reboot, so drivers changed by an update weren't found. A restart now loads the new list.

## 26.11.23.1

*2026-11-23*

### 🎞️ Media Runtime (new) and a Runtimes group
- **One copy of the media libraries for every app**: FFmpeg (with ffmpeg and ffprobe, graphics-card encoding by VAAPI and NVENC, x264 and x265), ICU, TagLib, libexif and Pillow with HEIC. Video Station, Audio Station, Photos, Documents, Live TV, Surveillance, Drive and Web & Mail use it instead of each carrying their own; it installs itself with the first app that needs it.
- **Much smaller apps:** Video Station and Audio Station shrink from about 80 MB to 13 MB, Photos from 26 MB to 1.5 MB, Documents and Web & Mail by 20 and 75 MB.
- **The media apps no longer need the Graphics Runtime.** It is recommended for converting on the graphics card and still used first when it is there; Video Station now converts on the processor without it.
- Web Browser and Windows Apps use the Graphics Runtime's own copies of the X11 libraries and fonts instead of carrying them twice.
- **Extensions has a Runtimes group:** Media Runtime, Graphics Runtime and NVIDIA GPU, shown and installable like any other extension.
- **An extension brings what it requires**, however it is installed: from the page, from a file or by an update. A runtime it needs in a newer version is updated first; one that can't be brought is named, and nothing is installed half.
- The system itself no longer carries FFmpeg, TagLib, libexif or Pillow: it stays a hypervisor, and the media parts come with the apps that use them.

### 🌐 Web Station: Python and Node.js apps, scheduled tasks
- **Python apps and Node.js apps** as website types, like other hosting panels. Both are **off until you switch them on** in Web Station's settings (the gear); while off, nothing changes for any website.
- Give an app its folder and how it starts (a file, a WSGI app, or a command like `gunicorn`, `uvicorn` or `npm start`), environment variables (secret ones are never shown again) and an optional folder nginx serves directly. **Install dependencies** runs `pip install -r requirements.txt` or `npm ci`/`npm install`.
- Each app runs as its website's own account on a private port behind nginx, with HTTPS and WebSockets, and is **restarted within a second if it crashes**. Start, Stop, Restart, its state and its log are on the website.
- Python uses the system's Python with its own environment per website. Node.js (the newest LTS) is downloaded only when you switch it on, kept up to date, and removed when you switch it off.
- **Scheduled tasks for every website:** run a command in the site's folder (as the site's account, with its Python, Node.js or PHP) or call a URL, every few minutes, hourly, daily, weekly, monthly or by a cron expression. Each has a switch, a time limit, **Run now** and its last runs with their output; a failing task rings the bell (and your email or webhook, if you route it there). The Schedules tab lists them too.
- The box has no compiler: Python and npm packages need their ready-built versions, which most have.

### 👥 Users from the command line
- `ignis-user add <name> <preset>` makes an account with that preset (admin, operator or viewer) at once. Without a preset it can do nothing yet, and the Users page marks it **Choose permissions** until an admin picks them and saves.
- Either way the account can now sign in to network shares and the other apps straight away; before, one made on the command line could not until the Users page saved it once.
- `ignis-user role` gives the preset's permissions too, so it really makes someone an admin again, and `ignis-user delete` removes the account's share access and app passwords as the Users page does.

### 🔒 Security
- **Chat's sign-in stops guessing:** ten wrong passwords from one address in ten minutes (a hundred overall) and it refuses to check more for a while; each failure is logged.
- **Backup & Sync:** listing what is in a backup now needs the storage permission, as restoring does; before, any account could see every backed-up file's name.
- **Live TV:** a playlist can only name network streams. A line pointing at a file on the box was played, and could show any file to a viewer.
- **Passwords and secrets never appear in the process list any more:** signing in, changing a password, 2FA codes, Drive's share links and linked hosts used to put them on a command line any program on the box could read.
- **Disabling an account signs it out everywhere at once:** Ignis itself (from the Users page and the command line), Chat within 20 seconds, and the Jellyfin and Infuse apps of Video Station. Removing someone's Video Station permission signs their apps out within half a minute.
- Live TV's internal service only answers its own page now, not any program on the box.

### 🧩 Extensions
- **Mail Server: changes from the page work again.** Its programs held a lock after they started, so adding a mailbox or a domain waited a minute and failed with an empty message. Web Station, AdGuard Home, SAN Manager, Shares and VPN had the same flaw and are fixed too. The system had it as well: after a system update, the extensions it started kept the update's lock, so no later update of the extensions could run until a restart.
- An update replaces an extension's files whole: a page, library or font a newer version leaves out no longer stays behind (the old Network Shares page next to Drive & Shares, for one).
- A system one release behind is only offered extensions it can run, so it can still install them instead of having each install refused.
- Drive converts audio and video with the Media Runtime.
- The Web Browser's self-test checks the way the page really reaches the browser today.

### ⚙️ System
- **The kernel stays on 6.18.65** and moves only on purpose, together with the extensions that carry kernel drivers (WiFi, NVIDIA GPU, Live TV's tuners). Following every new point release meant a new kernel about once a week, which left those extensions unable to start after each system update until they were rebuilt.
- Leftovers in the data volume's temporary folder are cleared at every start once they are a day old.
- The start-up messages no longer show "vmtoolsd: FAIL" on machines that aren't VMware guests, nor "ntpd: FAIL" (two time services were started).
- Installer: with a single disk, that disk is ticked already, and the last screen no longer breaks a word onto its own line.

## 26.11.23

*2026-11-23*

### 💬 Chat & Calls (new app)
- **Messages, pictures and files between the people who have an account on your Ignis**, in a conversation of two or in a group. Unread counts, who is writing, files up to 100 MB by the paper clip, by dragging them in or by pasting a picture.
- **Voice and video calls** in any conversation, with screen sharing. Everyone else in it sees a **Join** card while they have Chat open, and the conversation shows that a call is going on until the last one leaves.
- **No sign-up, nothing outside your Ignis.** Every Ignis user already has their chat account and is signed in with their Ignis sign-in. Nobody without an Ignis account can join, and your Ignis talks to no other chat server. Messages and files stay on the data volume.
- **In the Ignis app too:** a **Chat** tab with the same conversations and calls, on phones and computers.
- Calls go straight between the devices and your Ignis: on your network, over the VPN or wherever its ports TCP 7881 and UDP 7882 can be reached. The Firewall opens them while Chat runs.
- **End-to-end encrypted:** messages, pictures, files and calls are encrypted on your device; the appliance stores and forwards only what it cannot read, so a stolen disk, backups, other users and admins see nothing.
- **Each browser and device you trust keeps the key.** Once a browser, phone or the Ignis app reads your messages, signing in to Ignis there shows them straight away. A new one is trusted by approving it from a device that already reads them, or with your recovery key; the appliance itself never holds the key.
- **Add a device by its code:** a new device can also show a QR code with 16 numbers; scan or type it under **Add a device** on one you already use. And your **recovery key**, made the first time you open Chat, unlocks them anywhere if all else fails (after an admin reset your password, say).
- Times and dates in Chat follow the 12- or 24-hour clock of your profile, in the web page and the app.
- **The bell tells you** about a new message when Chat isn't open (one line per conversation, at most every two minutes; nothing for what you already read) and about a call at once. Only you see your own lines.
- **Element, FluffyChat and other Matrix apps** can show your conversations too: open Chat's settings (the gear) and make a password for them, and enter your recovery key there as their Security Key (they do not unlock by the Ignis sign-in). It is shown once, and a new one signs those apps out; your Ignis password is never used. Phone apps need a trusted certificate (System › Host). Calls stay in Ignis and the Ignis app.
- When an Ignis user is deleted, their chat account is closed a few minutes later.

### 🔑 App passwords
- **Sign-in for other apps**, in your profile: network shares (SMB), FTP/FTPS/SFTP, Calendar & Contacts, Chat apps like Element, and music apps (Subsonic) take your Ignis password as before, and **app passwords** alongside it.
- Make an app password for a device you don't fully trust, give it a name, and switch on only the services it may open. Let Ignis generate a secure one, or type your own (12 characters at least). It is shown once; **New password** replaces it and **Revoke** cuts that device off, without changing your Ignis password.
- Switch **Allow my Ignis password** off and these apps take only app passwords.
- Network shares hold one password per user: while an app password opens them, they take it instead of your Ignis password, and get it back when that app password is revoked.
- These apps cannot ask for a second factor; the profile says so when you have 2FA on.

### 📺 Video Station and Audio Station: who may use the media server
- **Devices seen** lists every TV, receiver and player that has asked the DLNA server, with its address, its hardware address and what it says it is.
- **Block** shuts a device out at once: it can neither browse nor play (the Firewall drops it too). **Allow** and **Forget** undo it.
- Switch on **Only devices I allow** and every device you have not allowed is refused, new ones included.
- In Video Station under **TV and players**, in Audio Station in its settings. Each server has its own list.

### 🎬 Video Station in player apps (Jellyfin, Infuse)
- **Watch your Video Station library in the Jellyfin apps** (Android, Android TV, iPhone and Apple TV with Swiftfin, Findroid, the web player) **and in Infuse.** Add a server with the address `https://<your Ignis>:8443/ext/ignis-video/jf.cgi` and sign in with your Ignis user name and password, or with an app password made in your profile for **Video apps (Jellyfin, Infuse)**.
- Movies, TV shows with seasons and episodes, home videos, search, continue watching and watched are all there; what you watch in an app counts in Video Station too. The apps play the files as they are.
- Revoking that app password signs the apps out. No Jellyfin software runs on your Ignis: Video Station answers the apps itself.

### 📂 Drive & Shares: one page
- **Drive and Network Shares are one page now.** Make a share with **New share** under the shares on the left, and change one with the pencil next to it. A share Drive cannot open (not offered on the network, say) is shown dimmed, still with its pencil.
- **Each share's editor shows both access lists side by side:** who may use it **on the network (SMB, FTP and SFTP)** and who may open it **in Drive**. They stay two lists, as before.
- **Behind the gear:** how to connect (with the addresses to copy), FTP and SFTP, showing the appliance in the network, who signs in to the shares, the storage, and Drive's links and recycle bin.

### 📂 Drive: your FTP, FTPS and SFTP servers
- **Open other servers in Drive:** under **Remote servers**, **Add a server** with its address, user name and password (or a private key for SFTP), and browse it next to your shares. FTPS works with explicit and implicit TLS; for a server with its own certificate there is **Accept any certificate**.
- Open, download and upload files, make folders, rename and delete on the server, and **move or copy** between a server and your shares.
- **Test** checks the connection before you save it. Each user sees only their own servers; the password is kept on the appliance, never in the page.

### 🗄️ Backup & Sync: one page
- **Cloud Sync has no page of its own any more:** its sync tasks are under **Tasks**, below the backup tasks, and its connections under **Destinations** as **Cloud connections**.
- rclone is now part of the system, shared by Cloud Sync and Drive, and updated with each system update.

### 🌍 Dynamic DNS
- **A host name that always points at your Ignis**, even when your internet provider changes its address: **System › Host › Dynamic DNS**.
- **ArcDNS.tech**, free for Ignis and Arc, and presets for DuckDNS, No-IP, Dynu, deSEC, dynv6, FreeDNS, IPv64, Cloudflare, Namecheap, Strato and Hurricane Electric, or any service that speaks dyndns2.
- Ignis checks the address every five minutes and tells the provider when it changed; **Update now** does it at once and shows the answer.

### 📺 Live TV: free channels by country
- **Pluto TV** and **iptv-org** as sources: under **Add a source › IPTV**, pick **Channels from** and your country.
- Pluto TV brings free channels with ads and a programme guide (14 countries); iptv-org collects channels that are freely available (about 250 countries), without a guide.
- Some channels only play in their own country. Like all Live TV channels, they also reach Kodi, Plex, Jellyfin and your TVs.

### 🪟 Tidier pages
- **Forms open as dialogs** instead of panels under the lists: in Backup & Sync (tasks, destinations, restore, VM hosts, system backups and more) and in Ignis Sync (folders, devices, Leave out). No half-empty wide page any more.
- **Settings behind the gear:** Ignis Sync's appliance ID and settings, and Calendar & Contacts' calendars and address books, devices and Google account. Their tab bars keep what you use every day.
- **The clock in the classic layout**, in the same place and with the same calendar as on the desktop: a click shows the month with your Calendar & Contacts events, adds one with **+**, and opens Calendar & Contacts or the date and time settings.

### 💽 Storage
- **Storage Health** and the **Storage Analyzer** moved from Monitor into **Storage**: one page with **Storage**, **Health** and **Analyzer** switched under its title. Monitor keeps Monitor, History and Benchmark. Accounts without the storage permission find Health there, as before under Monitor.

### ⚡ Faster
- **The interface loads with a quarter of the data**: the web server now compresses it (brotli or gzip), about 0.5 MB instead of 2 MB on first load, and much less per language.
- **Every page answers sooner:** each request did about 0.15 s of needless work checking old sign-ins; that is gone. The list of virtual machines builds about three times faster with several machines.
- Pages left open in a background tab stop asking the appliance every few seconds, and catch up the moment you look at them again.
- Logs of the apps are kept to a few MB each instead of growing without end.

### 🌍 Web Browser
- **No more minimize, maximize and close buttons** in Chromium's own controls. They did nothing useful in the browser window, and close ended the browser. The tab strip, address bar and menu stay.

### 🧩 Extensions
- **The list of apps loads faster** when it was asked for a moment ago (the sidebar, the bell and the Extensions tab all use it): about a quarter of the time. Installing, removing, switching on or off shows at once.

## 26.11.22

*2026-11-22*

### 💽 RAID installs: important fix
- **The data volume now mounts on machines installed with RAID.** On an install across several disks, the data volume was not mounted when Ignis started, so machines, settings and apps were stored on the much smaller system volume instead. After this update the data volume is used, and everything that ended up on the system volume is moved onto it automatically at the first start; nothing is lost. If something exists in both places, the copy from the system volume is kept in the hidden folder `.from-system-volume` on the data volume. The first start after the update can take a little longer while this happens.
- **A RAID keeps working with one disk missing.** If a disk fails or is unplugged, Ignis now starts the data volume with the remaining disks instead of without it, and says so on the console. Replace the disk soon: until then there is no spare copy.
- **A disk that comes back is taken in again.** A disk that was missing for a while (a loose cable, unplugged for one start) is added back to its RAID by itself and rebuilt in the background.
- If the data volume can't be started at all — a disk is missing *and* the machine was not shut down cleanly — the console and the **Storage** page now say so and what to do, instead of only "did not mount".
- **Replace a failed disk from Storage.** When a disk of the system or data RAID is missing, **Storage** shows a card with both arrays and the free disks that are big enough. Pick one and choose **Use this disk**: it gets the same partitions as the other disks, the boot loader, and is rebuilt into the RAID in the background (hours on large disks; the machine keeps running, and the card shows the progress). Afterwards the new disk can start the machine on its own. **Monitor › Storage Health** points there too.

### 🗜️ Compression and deduplication for volumes
- **Choose per volume, when you create it or later** (right-click the volume › **Settings…**). Only what the filesystem can do is offered.
- **Compression** for btrfs and ZFS: off, fast or strong. It applies to what is written from then on.
- **Deduplication** for btrfs and XFS: once a week or every day, **at a time you choose** (and a weekday for weekly). At that time identical blocks of files already written are shared, at the lowest priority; the run is also listed in **Schedules**, and **Deduplicate now** starts one at once. The dialog shows the last run and how much it freed.
- **Deduplication for ZFS** works as data is written. It needs about 5 GB of RAM per TB of data, which the page says before you switch it on.
- **ZFS volumes are back.** Pools now come back after a restart and after an update; we checked mirrors, reboots and updates before offering ZFS again.

### ⚙️ Settings behind a gear
- **Every page's settings now open from a gear button right beside the page's ?**, instead of a **Settings** tab among the page's views. This applies to Containers and to every app with settings: AdGuard Home, Android Apps, Antivirus, Audio Station, Documents, Drive, Download Station, Live TV, Photos, Remote Desktop, Video Station, Web & Mail and Windows Apps.
- The gear is highlighted while the settings are open; click it again to go back to the view you came from. People who may not change an app's settings don't see the gear, just as they didn't see the tab.
- A game server's own **Settings** tab stays where it is: it belongs to that server, not to Game Servers as a whole.

### 🌍 Web Browser
- **Chromium's own controls on a computer.** The browser now shows Chromium's own tab strip, address bar and menu, just as you know them, while downloads, full screen and **More** sit in the page header. On a phone or a narrow window the Ignis toolbar stays, which is easier to use by touch. Change it per device under **Settings › On this device › Controls**; the browser follows the device that opened it last.
- **Your tabs are visible with the Ignis toolbar too.** A tab strip under the toolbar shows every open tab with its title. Click one to switch to it, or its **×** to close it. Before, a second tab could stay open without you knowing.
- **The address bar shows the page's address again.** Since the last update it stayed empty.
- **One connection per person.** Opening the browser again — a reload, a second browser tab, or coming back after the network dropped — now takes over your earlier connection instead of counting you twice ("2 watching"). Two connections at once had split the bandwidth between them and turned the picture blurry. The older tab says the browser was opened elsewhere and stays closed, so the two don't take it from each other.
- **Your own mouse pointer** is used over the browser, instead of a picture of the browser's pointer.
- **Settings** open from the gear beside the page's **?**; the toolbar's menu is now **More** (⋮).
- The browser no longer runs into the bottom edge of the window.
- The same one-connection rule applies to Windows Apps, Android Apps, Remote Desktop and the machine consoles: opening one again in a second tab takes it over.

### 📏 Benchmark
- **Monitor › Benchmark is tidier:** all scores in one card as tiles — CPU single and multi core, storage with its IOPS, and the GPU's video encoding. While it runs you see each part as a step: done, running or waiting.
- The system details use Ignis's own words: the Ignis version instead of "Loader", and no more "DSM" line.

### 🏠 Overview (new first page)
- **Overview** is the first page in the sidebar and where admins land after signing in: what the box is (name, Ignis version and whether an update is out, uptime, processor, memory, graphics cards, network cards with speed and address, drives, the UPS), what runs on it (machines, LXC and containers running of all, CPU, memory and storage, the space used per volume), the newest bell messages, and every installed app as a tile in its sidebar section. Every line and tile opens its page; **Add apps** leads to Extensions.
- **Getting started** moved here from Virtual Machines, with **Hide** and **Don't show again** as before.
- In the desktop layout Overview is the first icon too.
- **The Host statistics** are now a small **Host** tab on the bottom edge, at the right. Click it and the statistics slide up; click again and they slide away. Pages keep only that tab's height free at the bottom, so a long page no longer ends with a big gap.

- **This appliance looks tidier:** the Ignis version with its update state as a badge, the processor, graphics cards, memory and UPS as tiles, and the network cards and drives as short lists with their link, address, size and kind.
- **The Overview shows its values at once:** it remembers the last ones in your browser and refreshes them in the background, instead of filling in row by row.

### 📝 Office Editor (new app) and editing in Drive
- **Edit Word, Excel and PowerPoint files right in Drive:** with the new **Office Editor** installed, Drive's preview has an **Edit** button for .docx, .xlsx, .pptx and the OpenDocument files (.odt, .ods, .odp) and their older kin. The file opens in a full office editor in the same window and is saved straight back into the share as you work. Several people can edit the same file at once and see each other's changes.
- **Edit** is also in the right-click menu and in the bar that appears when you select a file. Only people who may write to that share get it.
- The Office Editor is Collabora Online, the online edition of LibreOffice. It starts by itself when you open a document (a few seconds) and stops again after half an hour without one, so it only uses memory (about 500 MB) while someone edits. Switch on **Keep running** on its page if documents should open at once.
- **Without the Office Editor**, Drive still edits text files: plain text, Markdown, code and CSV open in a simple editor with **Save** (or Ctrl+S). If someone changed the file in the meantime, Drive tells you instead of overwriting it. For an Office file, **Edit** tells you to install the Office Editor and takes you there.
- **Documents open like pictures and videos:** a double-click on a document, PDF, spreadsheet, presentation or text file in Drive opens it over the whole window on a dark background, the same way pictures and videos open. The name and "2 of 5" are at the top left, **Edit**, **Share**, Properties, Download and Close at the top right, and arrows at the sides (or the arrow keys) go to the file before and after. While you edit, the editor uses the whole width and the arrows are hidden. On a phone the document takes the full width.

### 📊 Storage Analyzer (new)
- **Monitor › Storage Analyzer** shows what uses the space on your volumes: a map of the folders you can click into, the space by kind of file and by when files last changed, the biggest files and folders, files that are there more than once, empty folders, files nobody has changed for three years, and a line of how the used space grows day by day.
- It scans every night (02:30 unless you choose another time) or when you press **Scan now**, at the lowest priority so your machines don't notice. Duplicates are compared by their content; what was read once is remembered, so later scans are quick.
- A right-click opens a file or folder in **Storage**, copies its path, or moves a file in a share to that share's recycle bin, where Drive can restore it. Every list can be saved as CSV.
- **Storage** has a button that leads straight there.

### 📺 Live TV (new app)
- **Watch TV in the browser:** from a DVB-T/T2, cable or satellite tuner in your box (USB or PCIe), from HDHomeRun and SAT>IP tuners on your network, or from IPTV playlists (M3U) with their guides (XMLTV). A guided search finds the channels of a tuner for your region; number them, mark favourites and switch off the ones you never watch.
- **Programme guide** from the broadcast itself or from XMLTV, as a grid. Click a programme to watch it, record it, or record the whole series.
- **Recordings:** record now, from the guide, at a time you set, or by series rules (title, keyword, channel, weekdays, time of day), with extra minutes before and after. When there are more recordings at once than tuners, the page says which ones can't be recorded. Recordings are saved as MKV in a folder you choose — by default one Video Station shows — and can be kept to the last few of a series or deleted after a number of days. Started, finished and failed recordings and a lost tuner reach the bell, email and webhooks.
- **For Plex, Jellyfin, Kodi, VLC and TVs:** switch on **Other players** to get a playlist and guide address, and Ignis also shows up as an HDHomeRun tuner. The port opens in the firewall only while this is on.
- Tuners in the box need the next system update, which brings their drivers.
- **The picture fits the window:** the player takes the room under the tabs, so the whole stream shows without scrolling, on wide screens too; the channel list beside it scrolls on its own. On a phone the player comes first, the channels below.

### 👥 One account for everything
- **Network Shares use your Ignis users.** A user's password for the web interface now also opens the shares (SMB) — no second account to make. Who may use a share is still set per share; the **Users** tab in Drive & Shares lists the users and links to the **Users** page.
- **FTP, FTPS and SFTP** sign in with the Ignis users too, for users given the new permission **FTP, FTPS and SFTP** on the Users page. Admins have it.
- A user whose password was set before this shows **Shares: set the password once more** on the Users page: set it once and it works for the shares as well.
- The separate share accounts of earlier versions are removed.
- SMB and FTP can't ask for a second factor: users with two-factor sign-in open the shares with their password alone.

### 🔋 UPS (new app)
- **UPS** watches the UPS your box runs on: plugged in by USB (the right driver is suggested for your model), through its network card (SNMP), or followed from another NUT server such as a Synology. The page shows the battery, the runtime left, the load and the voltages, a day of history and every event; going on battery, coming back, a low battery and a shutdown also reach the bell, email and webhooks.
- **When the power fails**, it shuts down cleanly whichever comes first: after a number of minutes on battery, below a battery level, or below a runtime. Your machines, LXC containers, Docker containers and apps go down in the order you set, each with its own time, then Ignis. The UPS can switch itself off and back on with the mains, so the box starts again by itself, and whatever was running before starts again too.
- **Share the UPS**: switch on the NUT server and a Synology, another Ignis or a PC on the same UPS follows it through Ignis and shuts down with it (port 3493, opened only on the adapters you pick).

### 🌐 Network boot
- **UEFI computers start from the network too:** Network & Firewall › Network boot now also starts newer computers that boot with UEFI, both on networks where Ignis hands out the addresses and next to your router. They get a short menu with **Ignis Recovery**; the ISO images and netboot.xyz are one entry further. Secure Boot has to be off on that computer for network boot.
- **Network boot no longer stops answering** after a computer's second try, and it no longer keeps a processor core busy. Android Apps now starts while network boot is on.

### 📹 Surveillance
- **HTTP cameras:** when you add a camera, choose what its address is: an RTSP stream, an MJPEG stream, a snapshot picture fetched every few seconds, or an HLS stream. An example address is shown for each. **Test** now works for https cameras too, without the Video Compute Runtime, and says what the camera sends.
- **Streams for other apps:** in a camera's settings, switch on RTSP, MJPEG, HLS or a snapshot picture for Home Assistant, VLC or a TV. Each stream has its own private address with **Copy**; **New address** or switching the stream off shuts the old address out. RTSP opens only on the networks you pick (Cameras › Streams for other apps), with an entry per camera in the firewall. MJPEG, HLS and the snapshot need the next system update.
- **Before, one user and password let other apps watch every camera over RTSP.** If that was on, each camera now has its RTSP stream switched on instead, at a new address. Copy the new addresses from the cameras' settings into your other apps.
- **Live view fits the screen:** 1, 4, 9 or 16 cameras fill the page without scrolling, and full screen shows every camera whole, on wide monitors too.
- **One camera at a time:** click a camera in the Cameras list (or right-click it and choose **Watch live**) to watch it live in a window of its own, with full screen and a shortcut to its recordings.

### 📅 Calendar & Contacts 1.1.0
- **Calendars and contacts open on the page:** the new **Calendar** tab shows month, week and list views of all your calendars, each in its colour, with your tasks beside them; the **Contacts** tab lists your contacts by letter with a search and shows the one you pick. Under Calendars and address books, **Open** (or a click on the name) takes you there.
- Add, change and delete events: all day or with times in a time zone, repeating daily, weekly, monthly or yearly, with reminders. Changing or deleting one event of a series asks whether it is for this one or all of them. Drag events to another day or time, or their lower edge to make them longer.
- Add and change contacts in place: photo, phone numbers, email addresses, addresses, websites, birthday, notes and groups. Contacts' birthdays can be shown in the calendar. Your phones and Thunderbird see every change.

### 🪟 Windows Apps and app screens
- **Programs without the desktop:** a program opened from its tile in Apps now shows on its own, filling the screen, without the Windows desktop and taskbar; its dialogs open over it, and installers and other fixed-size windows keep their size in the middle of the screen. A list above the screen switches between the open programs, and another between bottles when several run at once. Right-click a tile to open it on the desktop instead; **Open desktop** still opens the whole Windows desktop.
- **Uploading into a bottle works again** ("could not write the file into the bottle"), and the Windows desktop shows instead of staying black.
- **Install and upload from the Desktop view:** **Install a program** and **Upload file** sit in the Desktop view's toolbar, and you can drop files onto the screen: installers (.exe, .msi) go to C:\Installers and start, other files land on the Windows desktop.
- **Internet and Home network per bottle:** switch each off under **Network** on a bottle, or with a right-click on it in Apps or Bottles. Both off, the programs have no network at all; the screen keeps working. New and existing bottles have both on.
- **Drives you share with a bottle as read and write**, and your shared folder, can be written to again from Windows programs.
- **Faster app screens:** the browser no longer holds every picture back for about 70 ms, so clicks, typing and the pointer answer sooner in the Web Browser, Windows Apps, Android Apps and machine consoles.
- **A port for each kind of app screen:** Web Browser 6172, Windows Apps 6173, Android Apps 6174, machine consoles 6175, Remote Desktop 6176 (UDP and TCP), each with its own named entry in the firewall. Change them under Graphics Runtime. Several people and sessions share an app's port.
- The Sessions and Screen settings of Windows Apps, Web Browser and Android Apps are tidied into one row, with what the screen is drawn on shown beside them.

### 📁 Drive & Shares
- **Shares & Drive is now called Drive & Shares**, and opens on Drive.
- **Previews for office files**: Word (.docx, .docm, .dotx, .dotm) and PowerPoint (.pptx, .pptm, .ppsx, .ppsm, .potx, .potm) as pages and slides; Excel (.xlsx, .xlsm, .xltx, .xltm, .xlsb, .xls, .xlt, .xlw) and Lotus sheets as a table with a tab per sheet; OpenDocument (.odt, .ods, .odp and their templates) and the old OpenOffice 1.x files.
- **The old Office formats too**: .doc, .dot, .ppt, .pot, .pps and Works .wps show their text (slide by slide for presentations, with their pictures); Download gives you the original.
- **More previews**: .rtf, .epub e-books, Markdown, code and settings files with line numbers and colours, .csv and .tsv as a table, what is inside .zip and .tar archives, HEIC and TIFF pictures. Share links show the same previews.
- Previews open in a closed-off frame that cannot reach your session; very large and password-protected files are not previewed, Download opens them.
- **Convert files** (Drive and Video Station): videos into H.264 in MP4, which plays almost everywhere (or H.265 / AV1), at their size or at most 1080p or 720p; music into AAC or MP3; HEIC, TIFF and WebP pictures into JPEG. Beside the original or into another folder, and the original into the recycle bin if you like. **Convert new files here…** on a folder converts everything that arrives there once its upload is finished. The **Conversions** tab shows the progress, and the bell tells you when it is done. Uses the graphics card when it can; needs the Graphics Runtime.

### 🎬 Video Station and Audio Station

- **Videos that have to be converted for the browser play again** in Video Station; before, the player stopped with "The stream stopped: manifestLoadError".
- **TVs and players find the media servers again:** the DLNA servers of Video Station and Audio Station stopped right after starting.
- **Convert new files…** on a library folder starts with videos only, so posters and fan art stay as they are.

### 🎨 A fresher look
- Boxes lift off the background with a soft shadow, and box titles carry a touch of your highlight colour.
- Each sidebar group has its own colour (Files, Media, Web & Mail, Network, Apps and the rest), on the desktop's app launcher and icons too.
- Pages show their key numbers under the title: running and stopped machines, vCPUs and memory in use out of the host's, free space, images and more.
- Machine, LXC and container cards show their state as a coloured edge, and running machines show small CPU and memory rings.
- The same state edge everywhere something runs: installed extensions, game servers, cameras, Windows Apps bottles, downloads, VPN servers, devices and tunnels, backup tasks, websites, iSCSI targets and LUNs, apps from App Station, DSM machines and the AI engine. Running containers, LXC containers and game servers show CPU and memory rings too, and the apps' boxes lift off the background like the rest.
- Pages and dialogs open with a short, gentle animation (off if your system asks for less motion).

### 🛡️ Antivirus (new)
- **Antivirus** scans your shares for viruses and other malware with ClamAV. **Scan everything** checks every share (and any folders you add), **Scan this folder** just one; a **Scan for viruses** task on the Schedules tab does it regularly. Disk images and ISOs are left out unless you say otherwise.
- Infected files go into a **quarantine** that only the appliance can read, or are only reported, as you choose. **Restore** puts a file back with its owner and permissions; **Not a threat** stops a signature from being reported again.
- **Scan new files as they arrive** (optional): files copied into the shares are checked within seconds. It needs the scanner kept loaded, which takes about 1 GB of memory; otherwise the scanner loads only while a scan runs.
- The virus definitions download at the first start and update by themselves every 24 hours, or as often as you set under **Settings › Virus definitions**; switch that off to update only by hand or on a schedule. **Update before each scan** fetches new ones before every full, folder and scheduled scan (unless they are under an hour old); if that fails, the scan still runs and History says so. Findings appear under the bell, and by email or webhook if your notifications send security messages there.
- **Leave out** folders you pick by name and kinds of files (`*.iso`, `*.log` …); every scan skips them, new files included. A finding's menu has **Exclude this folder**.

### 🖥️ Remote Desktop (new)
- **Remote Desktop** opens the PCs, servers and virtual machines on your network inside the page, over **RDP** (Windows), **VNC** and **SSH**. Add a connection with its name, address, user and password; the password is kept encrypted on Ignis, or asked each time you connect.
- **RDP** fits the remote screen to your browser window, passes copy and paste and sound, and can show a shared folder of yours in Windows as a drive; **Upload** puts files into it. Network Level Authentication and TLS are chosen by themselves, or set by hand.
- **On the screen:** Ctrl+Alt+Del, Clipboard, full screen and Disconnect. Several people can watch the same connection; one has control at a time and the others can take it.
- **Groups and sharing:** sort connections into groups, keep them for yourself or share them with all users or the ones you pick. The list shows which computers answer, the ones used last come first, and **Test** tries a connection before you save it. **Wake** starts a PC that sleeps (Wake-on-LAN). Your Ignis machines' consoles stay on the Virtual Machines page.
- It shows on its own port, **6176** (UDP and TCP), with an entry of its own in the firewall; change it under Graphics Runtime. Requires the Graphics Runtime.

### 📄 Documents (new app)
- **Documents** is a paperless archive. Scans, PDFs, photos of letters and office files are read with text recognition (German, English, French, Spanish and Russian) and kept as **searchable PDFs** beside the original, in a share you choose, sorted by year.
- **Getting documents in:** drop files on the page, let your scanner save to the inbox folder (scan to share), or have Documents collect the attachments from a mailbox (IMAP). A file it already has is set aside, not filed twice.
- **Filing:** correspondents, document types, tags and fields of your own (an amount, a contract number, a date …). Documents learns from what you file and suggests, or fills in by itself, the correspondent, type and tags of the next letter; **rules** file what always looks the same. The date of the letter is found in its text.
- **Finding:** search for any word in a document, also the start of one (`stadtw*`), with the place it was found; filter by correspondent, type, tag and date, and save a search as a view. Open a document to read it in the page, or download the original or the searchable PDF.
- **Each user has their own documents**, and can share single documents with other users or a role. Admins see everything and choose the archive and inbox under **Settings**.

### 🛠️ Smaller fixes
- **Dialogs** waste less space: slimmer title and button bars, less padding, forms use the window's height instead of scrolling inside a small box, logs and consoles fill nearly the whole window, and on a phone every dialog takes the whole screen. **Remote Desktop**'s file upload works.
- **Network Shares**: Ignis shows up by itself under Network in Windows Explorer, in the Finder on a Mac and in Linux file managers (a switch on the Connect tab turns it off).
- **Network Shares:** accounts made for shares can sign in again; before, only root got in. Each account now sees just the shares it may open.
- **Ignis Recovery** shows French, Spanish, German and Russian correctly on every screen; accents and Cyrillic letters were garbled before.
- The last user account with user rights can be deleted when root has a password, since root still signs in as an admin then.
- In every app, settings you turn on or off are now switches, the same everywhere; boxes you tick to pick things (shares, cameras, days, networks) stay checkboxes.
- **Android Apps** has Android's taskbar at the bottom of the full screen: your pinned apps, all apps and Back, Home and Recents, for switching between apps like on a tablet. Switch it off under Settings › Screen; it shows from the next start.
- **Android Apps** opens on the full Android screen with its home screen by default. With **One window per app**, the page now says that Android shows only the apps you open, with buttons to open an app or switch to the full screen, and **Home** opens the app list.
- **Calendar** and the desktop clock's calendar start the week on Monday.
- **Network Shares** follow a changed network address again: after Shares had restarted once, every later update of its addresses got stuck in the background, and the stuck updates piled up.
- No more false "data volume is not mounted" message on the console at every start.
- **Android Apps** start on Intel and AMD graphics cards again (faster than on the processor). If Android cannot start on the card, it switches to the processor by itself and tells you.
- The top bar looks the same in the classic and the desktop layout (the desktop's slim bar), with the bell, the layout switch and your account in the same places. The desktop's "Show desktop" button is gone: Alt+Shift+D or a right-click on the desktop or the taskbar still does it.
- The classic layout looks the same with solid and with glass boxes: the sidebar and each page's title sit on their own rounded box in both, apps' pages included. The sidebar's first entry sits higher, and longer names such as Calendar & Contacts fit.
- Short pages no longer scroll by the room kept for the Host button; that room is only added when a page is longer than the window.
- **Storage:** the drives in your box are shown as boxes, like Appliance data, Disk images and ISOs above them.

## 26.11.21

*2026-11-21*

### 🚑 Starting your computer
- **Ignis starts again on newer UEFI computers.** On computers whose firmware protects its memory (common on recent mainboards), an installed Ignis stopped right after the boot menu and the computer went back to its firmware setup. The boot loader is fixed, and an update now brings the fixed boot loader to your disks too, so an installed Ignis keeps starting.
- **If your Ignis does not start at all:** start the computer from the new installation USB stick and choose to update the existing installation. Your machines, data and settings stay; the boot loader on your disks is written new.
- **Boot menu entry:** Ignis now also adds itself to your computer's firmware boot menu as **Ignis HV**, so computers that only look there find it.
- **Smaller computers can install Ignis:** the installation USB stick and the live mode now start with 2 GB of memory; before, they needed about 6 GB.

### 🌐 Network & WiFi
- **WiFi:** a new **WiFi** app brings the drivers for WiFi cards from Intel, MediaTek, Realtek, Qualcomm Atheros and Broadcom, so only appliances with a WiFi card download them. With it, Network & Firewall › Adapters lets a WiFi card join a WiFi (even as the internet connection) or serve one of its own, with WPA2/WPA3, 2.4 or 5 GHz and an automatic channel. Ticked as a local network under Router, your WiFi gets its own addresses and rules, like a guest WiFi.
- **WiFi timer:** choose for each weekday when your WiFi is on, turn it off now until the next on-time, or keep it always on.
- **Dual band and more:** tick 2.4, 5 and 6 GHz for your WiFi -- each band needs a radio of its own, such as two WiFi cards or a card that is two radios. Keep one name and password on all bands, so devices move between them, or give every band its own WiFi and network, like a guest WiFi on 2.4 GHz beside a private one on 5 GHz. Wider channels and WiFi 6 and 7 are used where your card supports them.
- **WiFi tab:** WiFi now has a tab of its own in Network & Firewall, with a page per WiFi. Tick every band a WiFi should be on and Ignis picks the cards, or choose the card for a band yourself; **New WiFi** adds a second one, like a guest WiFi with its own name, password and network, which can share a card with your main WiFi where the card supports it. Every WiFi has its own timer, or uses another WiFi's; **Off until** pauses it to the next on-time. A card can also join a WiFi, for example as the internet connection.
- **Network overview:** the first tab of Network & Firewall is a map of your network: the internet, Ignis and each of your networks with its devices, which network may use the internet and which may reach another. Click a network, the internet or a device to see its details below the map -- every device with its name, address and whether it is online. Right-click it (or press and hold it, or use **⋯**) to switch its internet, AdGuard filter or reach, change its DHCP range, keep a device off the internet, give it a fixed address or wake it. Without router mode, devices show the names your own router gives them.
- **Always allow an address:** right-click an address on the Blocked tab to never block it again, by blocklists, port-scan detection or failed sign-ins.
- **Router devices:** give a device a name of your own and an address of your choice; it gets it the next time it connects, and answers to its name on your network.
- **Network boot:** Network & Firewall › Network boot lets computers on the networks you pick start from Ignis over the network: Ignis Recovery, ISOs from your storage, or netboot.xyz. Choose the default entry and how long the menu waits. It is off until you switch it on, its ports open only while it is on, and only accounts with the new **Network boot** permission can change it.

### 💾 Backups
- **Computer backups keep running when Ignis gets a new address.** Backup & Sync now has a certificate of its own that your computers trust, so a new network address on Ignis (Docker's, a new network card) no longer stops their backups. Computers set up before are marked on the page: the Ignis app takes the new certificate by itself; if you set up restic by hand, download the certificate once and replace the old file.
- **System backups:** Backup & Sync keeps a copy of a computer's whole disk, every partition with its layout. Open a partition of any system backup right on the page and restore single files from it into a share. Linux computers make system backups with a small script; Windows computers with the Ignis app (below).
- **Whole Windows computer:** the Ignis app for Windows backs up the whole system disk, block by block, while you keep working: Windows, programs, settings and files, with free space costing nothing. Back up now or every week or day, also when nobody is signed in. Windows asks once for administrator rights. Ignis Recovery puts it back onto an empty disk.
- **Ignis Recovery:** a small boot system to put a whole computer back from a system backup. Download it on the Backup & Sync page as an ISO or an image for a USB stick, or start it over the network. It finds your Ignis, signs you in, and lets you pick the computer, the date and the disk to write to, in English, German, French, Spanish or Russian. Over the network it starts on computers in BIOS (legacy) mode for now; for the others, use the USB stick.

### 🎨 Easier to use
- **Getting started:** a short checklist on the Virtual Machines page for new installations (your own admin account, email, two-factor sign-in, apps, backups). Every step opens the right page and ticks itself.
- **Email & notifications** are one page now, with one click for Gmail, Outlook, iCloud, GMX, web.de, Yahoo or this appliance's own Mail Server.
- **Schedules:** ready-made tasks such as nightly snapshots, start and shut-down times, weekly backups and a monthly data check.
- **Storage:** the Disk images and ISOs tiles show what they hold.
- **Virtual Networks** is the new name of the page for your machines' networks, so it is not confused with Network & Firewall.
- **Extensions** are grouped like the sidebar and can be searched.
- Hints that name a place in Ignis are links that take you there.
- **Right-click menus in the apps:** right-click a row, a tile or a box (or press and hold it on a touch screen) in AdGuard, VPN, Surveillance, Download Station, Game Servers, Photos, Video Station, Audio Station, Web & Mail, Network Shares and Backup & Sync for its actions, such as blocking a domain right from the query log, or pausing a backup task.
- **New actions in the apps:** record a camera right now (for a while or until you stop it), open a download's folder in Drive, back up a website with one click, delete photos into Drive's recycle bin, play a film on your TV or receiver with **Play on**, and switch a WireGuard device off and on without deleting it.

### 🛠️ Smaller fixes
- **SSD trim:** Ignis now tells your SSDs once a week which space is free, so they stay fast and wear evenly (Monitor › Storage Health, with Trim now). Virtual machines already free the space of files you delete inside them.
- **Manage in Drive:** the links from Photos, Video Station and Audio Station open Drive at that link again, instead of wherever Drive was last.
- Arx DSM shows the progress bar of a loader update again.

## 26.11.20

*2026-11-20*

Everything that changed since the first release (26.11.16).

### 🌐 Network & Firewall: Ignis can be your router
- **New page "Network & Firewall"** in the sidebar. Your network cards, the firewall and the new router are all in one place; the network settings left the System page.
- **Router:** connect one network card to the internet and use the others for your own networks. For each network you decide whether it may go online, whether it may reach your other networks, and whether Ignis hands out addresses there (DHCP, off unless you switch it on).
- **Device list:** see every device on your networks, give it a name and a fixed address.
- If you had the Firewall or DHCP Server app installed, your settings move over by themselves.

### 🧩 Apps
- **Tidier sidebar:** your apps sit right under your machines, grouped into Files, Media, Web & Mail, Network, Apps and Misc. Each group can be folded away.
- **Fewer, bigger packages:** **Shares & Drive** (Network Shares and Drive in one; share links keep working), **Backup & Sync** (Backup and Cloud Sync in one), **Web & Mail** (Web Station, Mail Server and Webmail), **Docker** with App Station, and the **Graphics Runtime** with video conversion on your GPU.
- **New apps:**
  - **App Station:** Jellyfin, Immich, Nextcloud, Home Assistant and more in one click.
  - **Calendar & Contacts:** works with your phone, Thunderbird and your Google account.
  - **Cloud Sync:** keep folders in step with Google Drive, OneDrive, Dropbox and more.
  - **Ignis Sync:** folders kept the same on your phones and computers.
  - **Backup:** now also backs up your VMware and Hyper-V machines.
  - **Speedtest**, and **LED Control** for UGREEN NAS cases.
- **App screens are smoother:** Web Browser, Windows Apps and Android Apps now stream with sound, adapt to your connection, and use your graphics card when one is free.
- **AdGuard Home 1.0:** a fresh look, faster and lighter. New installs use Cloudflare as their DNS server; yours keeps its settings.
- **Video Station:** pick H.264, H.265 or AV1 for converted videos, with HDR shown correctly.
- **Many fixes:** Mail Server sends and receives reliably, new game servers start, SAN logins with CHAP work, SMB is reachable from your network, and Android Apps also starts on processors that used to stop it.

### 🔔 Notifications
- Get notifications by **email** or **webhook** (for example Discord or Home Assistant), and choose for each kind of message where it goes.
- The notification bell is now for admins only.

### 🖥️ Machines & consoles
- **Machine consoles** stream over WebRTC when the Graphics Runtime is installed: smoother and with sound.
- **Console:** a keyboard-layout picker and clearer power buttons.
- **Folders:** each machine gets its own folder for its disks, like on ESXi.
- **DSM machines (Arx):** every model Arx supports, with its loader options.

### 🎨 Interface
- A cleaner look throughout: on/off switches, buttons on the right, short "Saved" messages at the bottom, and explanations moved behind the **?** on each page.
- **Monitor:** a new **Benchmark** tab, and an auto-refresh switch.
- **Storage and Drive:** a photo viewer and a music player.
- **Your account:** pick 12- or 24-hour time, new wallpapers, and **restart and shut down** from the account menu.
- **Shortlinks:** your own short addresses such as `http://<ip>/download` that open a page directly.
- **Uploads:** choose the upload limit (4 GB by default). Files that are too large are refused right away, with the reason.
- **Updates:** downloads show a progress bar, and so do uploaded files, with the percentage.

### 🔒 Security
- SSH is off on new installations until you switch it on.
- The web interface now uses ports **8080/8443** on new installations, so 80/443 stay free for your websites.
- Up-to-date security fixes for the system, PHP, mail and webmail.

### 🛠️ Smaller fixes
- Error pages now look like the rest of Ignis and use your language.
- Machines on a bridged network keep working when Docker is running.
- No more log spam on machines without a serial port.
- The Vision Runtime uses the system's Python now, like every other app, and is smaller.
- Arx DSM and App Station clean up their old downloads and leftover folders again.
- Old task files of the scheduler and old sign-in tokens of linked hosts are cleaned up again.
