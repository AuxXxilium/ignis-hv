# 🎵 Audio Station

Audio Station plays your music collection: by album, artist, genre and folder, with playlists, favourites, lyrics and internet radio. It plays in the browser, in Subsonic apps on your phone and computer, and on receivers, speakers and TVs on your network.

<img alt="Audio Station: recently added albums, recently played songs and most played albums" src="../../assets/screenshots/apps/audio.png" width="100%">

## Installing

Install Audio Station from the [Extensions](../apps.md) page.

- **Requires:** the [Media Runtime](media-runtime.md), for reading and converting music and for the one DLNA server that Video Station, Audio Station and Photos share. It is installed with Audio Station.
- **Works better with:** [Drive](drive-shares.md), for sharing albums and playlists by link.

Audio Station reads your music folders and never changes them. The one exception: if you switch it on, it can save lyrics it found online as `.lrc` files beside your songs.

## First steps

1. Open **Audio Station** in the sidebar and click the gear button beside the **?** to open its settings.
2. Under **Music folders**, add a network share's folder from the list, or type a folder on a storage volume. You can add up to 32 folders.
3. Press **Save**. Audio Station scans the folders, and new songs appear as the scan reaches them.

After that, the library is scanned every 6 hours by itself. **Scan now** in the header starts a scan at once.

## What you find on its page

The tabs along the top:

- **Home**: **Recently added**, **Recently played** (with **Play all**), **Played most** and **Something else**, a few albums picked at random.
- **Albums**: searchable and sortable, with **Favourites only**. An album has **Play**, **Shuffle**, **Play next**, **Add to queue**, **Add to playlist** and the heart.
- **Artists**: **Album artists** or **Every artist**, with a letter bar to jump. An artist's page shows the most played songs and the albums.
- **Songs**, **Genres** and **Folders**: every song in a table, or grouped by genre or by where the files lie.
- **Playlists**: **New playlist**, or **Add to playlist** from a song, an album or the queue. Drag songs to reorder them.
- **Favourites**: the artists, albums and songs you marked with the heart.
- **Radio**: **Add a station** with the address of the stream itself.
- **Search**: songs, albums and artists.
- **Apps**: the server addresses for Subsonic apps (see below).
- **TV and players**: which music folders receivers, speakers and TVs see (see below).
- **Shared links**: the links made with **Share** on an album or playlist.

Each song's **More** button opens its menu, with **Lyrics**, **Details** and **Download** among others. Right-click a row or a tile (or press and hold it on a touch screen) for the same actions.

### The player

The bar at the bottom appears with the first song: shuffle, previous, play, next and repeat, the volume, the heart, **Lyrics** and **Queue**. Keep a queue with **Save as playlist**. Lyrics in `.lrc` form scroll along with the song.

MP3, AAC, FLAC, Ogg, Opus and WAV play as they are. Formats the browser cannot play (ALAC, APE, WavPack, WMA, DSD) are converted first and kept for next time.

Keyboard: Space plays and pauses, the left and right arrows jump 10 seconds, up and down set the volume. Media keys and the lock screen work too.

### Settings

Behind the gear you find **Music folders**, **Playing and converting** (bit rate and how much converted music is kept), **Apps (Subsonic API)**, **Lyrics** and **Play on**. Your changes wait in the bar at the bottom until you press **Save** or **Discard**.

The **?** button on the page explains every part in more detail.

## Connecting devices and apps

### Subsonic apps on your phone and computer

Apps that speak Subsonic play your library: DSub, Symfonium, Substreamer and play:Sub on phones, Feishin on computers.

1. Make an app password in your profile (your name at the top right › **My profile**, or **Open your profile** on the **Apps** tab) with its switch for **Audio Station** on. See [Users](../users.md) for app passwords.
2. In the app, sign in with the server address the **Apps** tab shows (for example `https://192.168.1.10:8443`), your Ignis user name (for example `alex`) and that app password.

The password is shown only once. If an app cannot sign in with the plain address, use the second address on the tab, the one ending in `/ext/ignis-audio/sub.cgi`. An app password opens your music and playlists and only what else you switch on for it. Revoking it in your profile signs that app out. Never type your own Ignis password into an app. App passwords you made on the Audio Station page before moved to your profile and keep working.

### Receivers, speakers and TVs (DLNA)

Your music reaches receivers, speakers and TVs through the one DLNA server in the [Media Runtime](media-runtime.md), which Video Station and Photos use too. On the **TV and players** tab, tick the music folders players should see under **Offer to TV and players** and press **Save**. **Convert for TVs** converts what a device cannot play. Players on the same network find the server by its name.

**Server** is the same in all three apps: **Name shown on TVs**, **Announce on** (one network adapter or every network) and the devices you know. Under **Devices seen**, each player has **Allow**, **Block** or **Forget**, and **Only devices I allow** refuses every player you have not allowed.

### Play on

The output button in the player bar reads **This browser** until you choose another player. Its menu lists the DLNA players found on your network; pick one and your queue plays there, while the bar follows it. The same menu sets **Volume levelling (ReplayGain)**.

### Sharing

With [Drive](drive-shares.md) installed, **Share** on an album or playlist makes a link for people without an account. Drive sets what the link allows, its password and expiry.

## Good to know

- Playlists, favourites, play counts, radio stations and app passwords belong to each user.
- Settings, **Scan now**, sharing by link and removing lyrics need the **Storage** permission.
- A radio station needs the address of the stream itself; a `.pls` or `.m3u` file does not play. Prefer the `https://` address, because browsers may refuse a plain `http://` stream.
- **Look up lyrics online (LRCLIB)** sends the artist, title, album and length of songs without lyrics to lrclib.net, a free lyrics database.
- Ten wrong passwords from one address within ten minutes lock that address out of the apps for a while.
- **Rescan the music library** can be put on the **Schedules** page. Back up the music folders themselves with [Backup & Sync](backup-sync.md).
- Updates keep everything. **Uninstall** keeps everyone's playlists, favourites, play counts, radio stations and lyrics, and the settings; installing Audio Station again uses them.

[All apps](README.md) · [Extensions page](../apps.md)
