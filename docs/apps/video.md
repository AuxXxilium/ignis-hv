# 🎞️ Video Station

Video Station is your own streaming service for the movies, TV shows and home videos you own. It lists them with posters and details, plays them in the browser, and offers them to TVs, consoles and players on your network. Jellyfin apps and Infuse play your library too, and everyone in the family keeps their own place to resume from.

<img alt="Video Station: Continue watching, Recently added and Home videos" src="../../assets/screenshots/apps/video.png" width="100%">

## Installing

Install Video Station from the [Extensions](../apps.md) page.

- **Requires:** the [Media Runtime](media-runtime.md), for details, artwork, subtitles, the player, converting (on the graphics card when there is one) and the DLNA server. It is installed with Video Station.
- **Works better with:** [Drive](drive-shares.md), for sharing videos by link and converting files.

Video Station never writes into your video folders; it only reads them.

## First steps

1. Open **Video Station** in the sidebar and click the gear button beside the **?** to open **Settings**.
2. Under **Library folders**, pick **A Network Share's folder…** or type a folder on a storage volume (for example `media › Movies`). Choose what it holds: **Movies**, **TV shows** or **Home videos**. You can also add **Music (DLNA only)** and **Photos (DLNA only)** folders, which are only offered to TVs. Press **Add**.
3. Optional: under **Details from TMDB**, paste an **API key or read access token** from themoviedb.org (Settings › API there) and choose the **Language** of the details. Without a key, titles come from file names and `.nfo` files.
4. Press **Save** at the top of the settings. Nothing applies until you do.
5. Press **Scan now** in the page header.

TV shows are recognised from file names such as `S01E02` or `1x02`, and from season folders such as `Season 1`. A `Specials` or `Season 0` folder holds the specials.

## What you find on its page

The list on the left:

- **Home**: **Continue watching**, **Recently added** and **Home videos**.
- **Movies**, **TV shows** and **Home videos**: everything of that kind. The bar above filters by genre, year, quality and watched, and sorts by title, date added, year or rating.
- **Collections**: films of a series.
- **Search**: by title, episode, actor or file name.
- **TV and players**: which library folders TVs and players see, the DLNA server and the devices that have used it.
- **Shared links**: the links you made for people without an account.

On a video's page, **Play** starts it, **Resume at …** carries on where you stopped and **From the start** ignores that. **Mark as watched** sets the mark by hand; a video also counts as watched once 92 % of it has been played. A show has **Play next episode** and **Mark season as watched**. **Other versions** lists other files of the same film, **Download** saves the original, and **Fix match** corrects a wrong title or poster by searching TMDB or by a title and year you type.

The player chooses **Sound**, **Subtitles** and **Quality**. A file the browser cannot play is converted on the fly.

**Convert…** on a film or episode makes a copy in a format almost every player opens (H.264 in MP4 by default). This uses Drive's converting, so it needs Drive and the Media Runtime.

Settings (behind the gear) also hold **Player** options: how many **Videos converted at once**, whether **Converting uses** the graphics card or the processor, and what **Converted videos are** (H.264, H.265, AV1, or the best each browser plays).

Right-click a tile or a row (or press and hold it on a touch screen) for its actions. The **?** button on the page explains every part in more detail.

## Connecting devices and apps

### TVs, consoles and players (DLNA)

Your videos reach TVs through the one DLNA server in the [Media Runtime](media-runtime.md), which Audio Station and Photos use too. Smart TVs, consoles, VLC, Kodi and BubbleUPnP on the same network find it by its name. On the **TV and players** view:

- **Offer to TV and players** lists your library folders: tick the ones TVs should see. The server runs while any app offers a folder.
- **Convert for TVs** converts what a device cannot play itself.
- **Server**, the same in all three apps: **Name shown on TVs**, **Announce on** (one network card or every network), the **Port** under **Advanced** (49494 unless you change it), and your **Devices**.
- **Devices seen**: each device with **Allow**, **Block** or **Forget**. Switch on **Only devices I allow** to refuse every device you have not allowed.

Press **Save** in the bar at the bottom when you are done.

**Play on** (beside **Play**) sends a film or episode to a TV, receiver or console that takes DLNA/UPnP, and gives you Pause, Resume and Stop.

### Jellyfin apps and Infuse

The Jellyfin apps for Android, Android TV, iPhone and the web, Swiftfin, Findroid and Infuse play your library. In the app, add a server with this address (with your box's address):

```
https://192.168.1.10:8443/ext/ignis-video/jf.cgi
```

Sign in with your Ignis user name, for example `alex`. Better than your password is an app password made in your profile with **Video apps (Jellyfin, Infuse)** switched on (see [Users](../users.md)). What you watch in an app counts in Video Station too.

The apps play the files as they are, so a device plays what its own player can.

### Sharing a video

With [Drive](drive-shares.md) installed, **Share** on a video's page makes a link for people without an account, with Drive's options (expiry, password, download limits). **Shared links** lists them.

## Good to know

- Everyone who can open the page can watch. **Settings**, **Scan now**, **Fix match**, **Share** and setting up devices need the **Storage** permission.
- H.264 and H.265 always play in the browser. Other formats, a quality other than **Original quality** and burned-in subtitles are converted by the Media Runtime, on the graphics card when there is one.
- A TV does not list the server? At least one folder must be offered under **TV and players**, the TV must be on the same network, and **Announce on** must include that network card.
- Ten wrong passwords from one address within ten minutes lock that address out of the apps for a while.
- After a reinstall, TVs and players see Video Station as a new media server.
- **Rescan the library** can be put on the **Schedules** page. **Scan every (hours, 0: only when asked)** in Settings sets the automatic scan.
- Back up the video folders themselves with [Backup & Sync](backup-sync.md).
- Updates keep everything. **Uninstall** removes the index, the artwork, everyone's resume points and watched marks, and the settings, including the TMDB key. Your videos are not touched. The DLNA server's settings belong to the Media Runtime.

[All apps](README.md) · [Extensions page](../apps.md)
