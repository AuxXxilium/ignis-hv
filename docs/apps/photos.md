# 🖼️ Photos

Photos shows the pictures and videos in the folders you choose: as a timeline, by folder, in albums and favourites, by place, and by the people and things in them. You can edit a photo and share an album with a link. Everything is indexed and recognised on your Ignis box; nothing is sent to a cloud service.

<img alt="Photos: a timeline of pictures grouped by day, with the months and years beside it" src="../../assets/screenshots/apps/photos.png" width="100%">

## Installing

Install Photos from the [Extensions](../apps.md) page.

- **Requires:** the [Media Runtime](media-runtime.md), for pictures, HEIC photos, video details and posters. It is installed with Photos.
- **Works better with:**
  - the [Vision Runtime](vision.md), which finds faces and groups them into people, and recognises things such as dogs, cars or food;
  - [Drive](drive-shares.md), which shares albums and pictures by link.

Photos reads JPEG, PNG, WebP, GIF, HEIC, AVIF, TIFF, BMP, the common camera RAW formats and the usual video formats.

## First steps

1. Open **Photos** in the sidebar and click the gear button beside the **?** to open **Settings**.
2. Under **Library folders**, pick a folder from the list (your network shares and storage volumes) or choose **Another folder…** to type one, then press **Add**. Add as many folders as you like, but none may lie inside another.
3. Choose how often to **Look for new photos**: **Every hour**, **Every 6 hours**, **Once a day** or **Only when I ask**.
4. If the Vision Runtime is installed, switch on **Find faces and group them into people** and **Recognise things in photos (dogs, cars, food…)**.
5. Press **Save** in the bar at the bottom. Photos starts looking through the folders at once. The **Scan now** button in the header looks again whenever you want.

The badge in the header shows **Running**, **Scanning** or **Stopped**.

## What you find on its page

The list on the left:

- **Timeline**: everything by day, newest first. The strip of months and years beside it jumps to one.
- **Folders**: your library folders as they are on disk.
- **Albums**, **Favourites** and **Videos**: what the names say.
- **People**: everyone with a name, and the others once a face has been seen at least twice. **Show hidden** lists the people you hid as well.
- **Places**: by country and town, from the position the camera saved. Places are looked up on the box itself; no map service is asked.
- **Things**: pictures grouped by what was recognised in them.
- **Search**: by name, folder or place, date range, camera, person, place, thing and kind, combined.
- **Shared links**: the links you made from Photos, with **Copy link**, **Manage in Drive** and **Stop sharing**.
- **TV and players**: which library folders TVs and players see (see below).

Right-click a photo, a tile or a row (or press and hold it on a touch screen) for its actions.

### Selecting and albums

Press **Select** (or click with Shift or Ctrl held) and click pictures to tick them. The bar at the bottom offers **Favourite**, **Add to album**, **Share**, **Select all shown** and **Done**. **Add to album** adds them to an album you pick, or **Create with these** makes a new one. An album has **Share**, **Rename** and **Delete album**; deleting an album leaves its photos where they are.

### Viewing and editing

Click a picture to open it. Its bar has **Favourite**, **Faces**, **Info** (date, camera, lens, place, people, albums and more), **Edit**, **Download** and **Close**. The arrow keys step through the list.

**Edit** has **Turn and crop** (rotate, flip, straighten, crop) and **Light and colour** (exposure, brightness, contrast, saturation). Then:

- **Save as a copy** writes "name (edited)" beside the original.
- **Save over the original** replaces the file. This works only for JPEG, PNG and WebP; other formats such as HEIC and RAW are saved as a JPEG copy.

### People

A person's page has **Add a name** (or **Rename**), **Same person as…** to merge two groups, **Faces** to move faces that belong to someone else, **Hide**, and **Forget**, which deletes what was learnt about that face. The photos stay.

The **?** button on the page explains every part in more detail.

## Connecting devices and apps

- **Your phone:** the Ignis app's **Photo backup** sends new photos and videos from a phone or tablet to a folder in a share, on WiFi only if you want. Add that folder to the **Library folders** and Photos shows them.
- **TVs and players (DLNA):** Photos offers your pictures through the one DLNA server in the [Media Runtime](media-runtime.md), which Video Station and Audio Station use too. On the **TV and players** view, tick the folders TVs should see under **Offer to TV and players** and press **Save**. Photos offers none until you tick one. The **Server** settings (name, network, devices) are the same in all three apps.
- **Sharing with people without an account:** with [Drive](drive-shares.md) installed, **Share** on an album or a selection opens Drive's link form (password, expiry and limits), and **Create link** makes the link. Anyone with the link can open it without signing in. **Stop sharing** ends a link at once.

## Good to know

- Settings, **Scan now**, albums, favourites, people, edits and sharing need the **Storage** permission. Users with only view rights can browse, view and download.
- A photo does not appear? Check that its folder is in the library and press **Scan now**. Folders such as `#recycle` and `@eaDir` are skipped.
- Saving over the original cannot be undone.
- People and things need the Vision Runtime. Without it, faces and things are simply not looked for.
- Photos only reads your library folders. The only thing it ever writes into them is an edit you save.
- **Delete** on a photo moves it into Drive's recycle bin of its share, where Drive can restore it. Photos outside a share are not deleted.
- **Rescan the library** can be put on the **Schedules** page, at a time you choose.
- Back up your photo folders with [Backup & Sync](backup-sync.md). Albums, people and favourites are not in those folders.
- Updates keep everything. **Uninstall** leaves your photos untouched and removes only the thumbnails. Albums, favourites, people and shared links come back if you install Photos again.

[All apps](README.md) · [Extensions page](../apps.md)
