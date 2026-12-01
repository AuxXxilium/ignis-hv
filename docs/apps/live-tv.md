# 📺 Live TV

Live TV brings your TV channels to Ignis. Watch them in the browser, record programmes from the programme guide or by series rules, and pass the channels on to Plex, Jellyfin, Kodi and TVs on your network. One tuner serves the whole home: a channel that several people watch or record at the same time is read only once.

<img alt="Live TV: the programme guide with twelve channels and a recording" src="../../assets/screenshots/apps/tv.png" width="100%">

## Installing

Install Live TV from the [Extensions](../apps.md) page.

- **Requires:** the [Media Runtime](media-runtime.md), for watching in the browser and for DVB channels. It is installed with Live TV.
- **Works better with:**
  - the [Graphics Runtime](graphics-runtime.md), which converts channels that are not sent as H.264 (for example MPEG-2 from DVB), on the graphics card when there is one;
  - [Video Station](video.md), whose library then shows your recordings.

You need at least one source of channels:

- **IPTV**: a playlist (M3U) from your provider, or free channels (see below). No hardware needed.
- **HDHomeRun**: a network tuner.
- **SAT>IP**: satellite or cable servers on your network, also FRITZ!Box cable routers.
- **DVB tuner**: a USB stick or card in the box, for antenna (DVB-T/T2), cable (DVB-C) or satellite (DVB-S/S2). Its driver loads by itself when Live TV has one for it.

Recordings need space in a folder you choose.

## First steps

1. Open **Live TV** in the sidebar and go to the **Sources** tab.
2. Press **Add a source** and pick its kind:
   - **IPTV**: enter the playlist's address, or a file in a share, and its programme guide (XMLTV) if it has one. Set **Streams at once** to what your provider allows. Under **Channels from** you can also pick **Pluto TV** (free channels with ads, with a programme guide) or **iptv-org** (freely available channels, without a guide) and a country.
   - **HDHomeRun**: its address is enough; Ignis reads its tuners and channels.
   - **SAT>IP**: **Search the network** finds the servers.
   - **DVB tuner**: **Search for channels** goes through the frequencies of your region, cable network or satellite.
3. On the **Channels** tab, switch off what you never watch. The numbers set the order everywhere, also for other players.
4. Open the gear button beside the **?** and choose the **Folder** for recordings.
5. Go to **Live** and pick a channel.

## What you find on its page

- **Live**: pick a channel to watch it. The star marks a favourite; **Favourites** shows only those.
- **Guide**: the programme guide, with **Now** and arrows to move in time. Pick a programme to watch it, record it (**Record this programme**) or record the whole series (**Record the series**).
- **Recordings**: what was recorded, and **Coming up**, what will be recorded. **Record at a time** records a channel without the guide.
- **Series**: rules that record everything in the guide whose title matches, on one channel or any, on the days and at the times you choose. **Only episodes not recorded yet** skips episodes you already have, and **Keep the newest** deletes older recordings of the rule beyond that number.
- **Channels** and **Sources**: your channels and where they come from.

The settings behind the gear hold the recordings **Folder**, **Start early (minutes)** and **End late (minutes)** as a margin, **Delete recordings after (days)**, how often to **Read the guide every (hours)**, how channels are converted for **Watching in the browser**, and **Other players**.

The **?** button on the page explains every part in more detail.

## Connecting devices and apps

In the settings under **Other players**, you can give Plex, Jellyfin, Emby, Kodi, VLC and TVs on your network your channels:

- as a **Playlist (M3U)** with its guide (XMLTV). The addresses carry a key; **New address** replaces it, and the old addresses stop working;
- with **Show up as an HDHomeRun (Plex, Jellyfin, Emby)** switched on, as a network tuner at the address shown. Add it in Plex or Jellyfin as an HDHomeRun tuner.

The **Port** is 5004 unless you change it. Under **On these networks**, tick the networks that may reach it; the firewall opens the port only there.

## Good to know

- **no tuner free** means more recordings overlap than your source has tuners (or streams your provider allows).
- The guide comes from the IPTV source's XMLTV, and on DVB tuners from the broadcast itself, read every few hours while a tuner is free.
- iptv-org channels come without a guide, and some only play in their own country. Pluto TV plays the channels of the country you are in.
- On satellite, a universal LNB is assumed; DiSEqC switches are not supported yet.
- The **Channels** and **Sources** tabs and the settings need the **System** permission. Everyone who can open the page can watch, record and make series rules.
- Each programme is recorded into a folder of its own and saved as MKV when it ends, copied without losing quality. Back up the recordings folder with [Backup & Sync](backup-sync.md) like any other.
- **Uninstall** keeps the channels, the guide, your rules and your recordings, for a later install.

[All apps](README.md) · [Extensions page](../apps.md)
