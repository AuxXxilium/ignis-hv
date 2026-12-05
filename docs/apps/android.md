# 📱 Android Apps

Run Android apps on your Ignis box and use them in your browser: as a whole Android screen, like a tablet, or each app in a window of its own. Useful for the app of a device that has no web page (a heating system, a camera, a robot vacuum), or for Android apps on a PC. Android runs as LineageOS 20 (Android 13) in Waydroid.

<img alt="Android Apps: the installed apps" src="../../assets/screenshots/apps/android.png" width="100%">

## Installing

Install **Android Apps** from the [Extensions](../apps.md) page. It requires the [Display Runtime](display-runtime.md), the screen Android runs on; the Extensions page installs it with Android Apps.

Android draws on an Intel or AMD graphics card when one is free. With an NVIDIA card or none, it draws on the processor: it works, just more slowly.

Android itself is not part of Ignis. It is downloaded the first time you set it up (see below).

Using Android needs the **Graphical console** permission. Setting Android up, switching and updating it need the permission to start and stop host services (see [Users](../users.md)).

## First steps

1. Open **Android Apps** in the sidebar, under **Apps**. Until Android is set up, the page shows only **Set up Android**.
2. Pick one:
   - **With Google apps**: LineageOS with minimal Google apps, that is Google Play and Google's services.
   - **Without Google**: no Google account and no Play Store. Apps come as .apk files or from an app store you install yourself.
3. Press **Download Android**. Your box downloads the system from Waydroid's own servers and checks it: about 1.3 GB to download, 3 GB of disk space.
4. On the **Android** tab, press **Start Android**. The first start takes a while.
5. With Google apps: register the box with Google before you use the Play Store (see **Google Play** below).

## What you find on its page

### Android

The screen. Above it are Android's own keys, **Back**, **Home** and **Recent apps**, and **Rotate**, which turns the view between landscape and portrait.

- **Install app** installs an .apk: **Upload** one from your computer (up to 4 GB) or pick one **From a share**.
- **Clipboard**: **Send to Android** puts your text on Android's clipboard (long-press a text field in Android and paste). What Android copies shows in the box, and **Copy here** copies it to your computer.
- **Full screen** shows Android alone.
- **Stop Android** closes its apps as at shutdown. Anything not saved is lost, and everyone who has it open is disconnected.
- **Take control** shows when the same Android is open in another tab or window: only one of them types and clicks at a time.

If you open Android in a second tab or window of your own, the first one steps aside: it says **Android is open in another tab or window** and waits until you press **Reconnect** there.

### Apps

A tile for every app installed in Android, with its icon, once Android has started. A click opens the app, in its own window or on the full Android screen, depending on the setting below.

### Settings (the gear)

- **Android system**: the version and build date. **Switch** changes between **With Google apps** and **Without Google**, downloading the other first if needed; each keeps its own apps and data. **Update Android** downloads the newest system Waydroid offers; apps and data stay. Both need Android stopped.
- **Google Play** (with Google apps): Google lets a device that is not certified use the Play Store only once it is registered. Press **Copy Android ID**, then **Register with Google**, sign in there with the account you use in Android and register the ID. Wait a few minutes and start Android again. The ID shows after Android has started once.
- **Network**: **Internet** and **Local network** say what Android may reach. Both are on unless you change them. Changing them needs the network permission.
- **Screen**: **Apps** sets **Full Android screen** (the default: Android with its home screen) or **One window per app** (only the apps you open, no home screen; **Home** then opens the app list). Also the **Graphics card**, the **Keyboard layout**, **Stop unused sessions after** (30 minutes; 0 keeps it running), the largest screen size, and the **Taskbar** at the bottom of the full screen with your pinned apps, all apps and Back, Home and Recents. Changes take effect the next time Android starts.
- **Shared storage**: the [shares](drive-shares.md) you tick appear in Android's **Shares** folder, for apps to open and save files. A share you may only read stays read-only. Takes effect the next time Android starts.
- **Android data**: **One Android per user** (every Ignis user has apps, accounts and files of their own, and registers with Google on their own) or **One Android for everybody**. Can only be changed while Android is stopped.
- **Isolation**: **Test the isolation** checks from inside that Android sees nothing it should not.
- **Log**: **Show the log**.

**Screen**, **Android data**, **Isolation**, **Log** and the system buttons show only to accounts that may start and stop host services.

The **?** on the page has the full help.

## Sharing Android

Only one Android runs on the box at a time. If someone else has it open, the screen says whose it is and offers **Take over**:

- With **One Android per user**, their Android stops (anything they had not saved is lost) and yours starts.
- With **One Android for everybody**, you get the same Android and they are disconnected.

## Good to know

- Android has a network of its own behind your box, IPv4 only. Nothing on your network can open a connection into it. If the firewall limits outgoing traffic, those rules apply to Android too.
- If an app cannot reach the internet or a device at home, check the switches under **Network**.
- If Android does not start on the graphics card, it is started on the processor by itself, and the page tells you.
- If the Play Store says the device is not certified, register the Android ID under **Google Play**, wait a few minutes, then stop and start Android.
- As Waydroid is designed, Android runs with wide rights on the box. Install only apps you trust.
- A system update and uninstalling Android Apps keep the Android systems, every user's apps and Android data, and the settings: installing it again brings them back.
- Files Android apps save to a share belong to that share; back them up with it (see [Backup & Sync](backup-sync.md)).

[All apps](README.md) · [Extensions page](../apps.md)
