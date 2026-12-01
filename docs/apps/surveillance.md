# 📹 Surveillance

Surveillance records your IP cameras on your Ignis box, without a cloud subscription. You get a live grid in the browser, recording all the time or on motion, motion events on a timeline, and clips to download. With the Vision Runtime it also recognises people, vehicles, animals, faces and number plates, and alerts you.

<img alt="Surveillance: four cameras live in a grid, two recording, one with motion" src="../../assets/screenshots/apps/surveillance.png" width="100%">

## Installing

Install Surveillance from the [Extensions](../apps.md) page.

- **Requires:** the [Media Runtime](media-runtime.md), for recording, motion detection, stills and exports. It is installed with Surveillance.
- **Works better with:**
  - the [Vision Runtime](vision.md), for recognising people, vehicles, faces and number plates;
  - the [Graphics Runtime](graphics-runtime.md), which decodes and converts video on the graphics card instead of the processor.

You need IP cameras that send RTSP (most do), MJPEG, HLS or snapshot pictures over HTTP. ONVIF cameras are found on the network by themselves. Plan disk space for the recordings: the **Recordings folder** can put them on a share or volume of your choice.

## First steps

1. Open **Surveillance** in the sidebar and go to the **Cameras** tab.
2. Press **Search the network** to find ONVIF cameras, and pick one. Or press **Add camera** to add one by hand.
3. Under **Address**, pick the **Brand**, enter the camera's IP address, user and password, and press **Fill in the addresses** (or **Find streams** for ONVIF). For other cameras, choose **Enter the addresses myself**.
4. Press **Test** to see whether the stream answers and what it carries.
5. Under **Recording**, choose **Off**, **All the time** or **On motion only**, and how long to keep recordings: **Keep for (days, 0 = no limit)** and **At most (GB, 0 = no limit)**.
6. Save, and go to **Live**.

Most cameras need RTSP switched on in their own settings first. The user and password are the camera's own account (for Tapo cameras, the camera account made in the Tapo app, not the TP-Link ID).

## What you find on its page

- **Live**: **1**, **4**, **9** or **16** cameras on the screen. Click a picture to show only that camera; double-click for full screen. **REC** means it is being recorded, **MOTION** that there is motion right now.
- **Recordings**: pick a camera and a day. The bar under the player is the day from midnight to midnight, shaded where there is a recording and red where there was motion. Click it to play from that time. To keep a part, press **Mark start** and **Mark end**, then **Export clip** downloads it as an MP4 file (up to two hours). Below the player are the day's **Motion events**, which you can narrow to **People**, **Vehicles**, **Animals**, **Faces** or **Plates**.
- **People**: **Add person** with a name and a few photos of the face, so the cameras can name them. **Faces not recognised** lists faces that match nobody; **Who is this?** teaches one.
- **Plates**: **Known plates**, your number plates with a name. A plate marked **Watched** can raise an alert. **Plates seen** lists what the cameras read.
- **Cameras**: your cameras, plus cards for the **Recordings folder**, **Recognition**, **Alerts** and **Streams for other apps**.

**Record now** (the round button on a camera) records it for 5, 15 or 30 minutes, an hour or until you stop it, whatever its mode says.

Right-click a camera or a row (or press and hold it on a touch screen) for its actions. The **?** button on the page explains every part in more detail.

### Recognition and alerts

In a camera's settings, switch on **Look at what moves: people, vehicles and animals, faces and number plates**. Recognition looks only while there is motion. **On motion only: keep only motion with a person, vehicle or animal in it (not wind or headlights)** drops the other motion events.

On the **Cameras** tab, **Add alert** in the **Alerts** card chooses what to watch for (**When the cameras see**), on which cameras, and how you are told: **In the interface (the bell)**, **To the webhook**, or **By email to** (this needs the box's email settings under [System](../system.md)). **The same alert again no sooner than** keeps one person at the door from raising an alert every second.

## Connecting devices and apps

- **Cameras:** RTSP, MJPEG, HLS or snapshot pictures over HTTP; ONVIF cameras are found with **Search the network**. A camera on another network, or with ONVIF off, must be added by its address.
- **Home Assistant, VLC, a TV or another recorder:** in a camera's settings under **Streams for other apps**, switch on **RTSP**, **MJPEG**, **HLS** or **Snapshot**. Each gets its own address with a long random token, shown there with **Copy**. RTSP uses port 8554 unless you choose another, and the firewall opens it only on the networks you tick. In Home Assistant, add the RTSP address with the **Generic Camera** integration.
- **The Ignis app** shows your cameras live, their recordings and alerts on your phone.

## Good to know

- The **Cameras**, **People** and **Plates** tabs only show for users who may start and stop services (set under [Users](../users.md)). Everyone else who may open the page sees **Live** and **Recordings**.
- Live pictures are muted.
- Add a second, smaller stream to a camera: it is used for motion detection and the grid, which is much lighter on the processor.
- **On motion only** keeps 30 seconds either side of each event, so you see what happened just before.
- Faces and plates are matched on the box; faces and crops never leave it.
- A stream address for other apps works like a password: anyone who has it sees the camera. **New address** shuts the old one out.
- Recordings are one-minute MP4 files, so a power cut loses at most one minute. Each camera can have its own **Recordings folder**.
- When the recordings disk has less free space than **Keep free on the recordings disk**, the oldest recordings of all cameras are deleted first.
- Updates keep the cameras' settings, the **People** and **Plates** lists and the alert history; **Uninstall** removes them. Recordings and saved pictures stay after an uninstall; delete them yourself if you no longer want them.
- On the **Schedules** page, Surveillance adds **Set recording**, **Recognition on or off** and **Alerts on or off**, for example to record only at night.

[All apps](README.md) · [Extensions page](../apps.md)
