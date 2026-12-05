# 🎨 Display Runtime

The screen the Web Browser, Windows Apps, Android Apps, Remote Desktop and the [Local Desktop](local-desktop.md) run on. It draws their sessions on a graphics card of your box (or on the processor when no card is free) and streams the app screens and the machine consoles to your browser. Until Ignis 26.12.05 it was called the **Graphics Runtime**.

<p><img alt="Display Runtime: where new sessions draw, the ports of the app screens and the running sessions" src="../../assets/screenshots/apps/display.png" width="100%"></p>

## Installing

You rarely add it yourself: it is installed with the apps that need it, from the [Extensions](../apps.md) page, where it is listed in the **Runtimes** group.

- It requires the [Media Runtime](media-runtime.md), which is installed with it. The graphics drivers it draws with (Mesa for OpenGL and Vulkan) live there, once for every app.
- With an NVIDIA graphics card, also install [NVIDIA GPU](nvidia.md) (or [NVIDIA GPU Legacy](nvidia.md#nvidia-gpu-legacy) for an older card): without it, NVIDIA cards are not used for drawing.
- Without a graphics card everything still works, drawn on the processor, just more slowly.

FFmpeg, video conversion on the graphics card and the 3D display for Linux machines are no longer part of this package: they are in the [Media Runtime](media-runtime.md). The old **Video Compute** page is gone.

## First steps

Usually none: the apps that use it start their own sessions. Look at its page once to check which graphics card new sessions draw on, and set the keyboard layout if typing in the app screens gives wrong characters.

## What you find on its page

The **?** on the page has the full help.

- **App screens**: the defaults of every app screen. Each app can set its own under **Advanced** in its settings.
  - **Draw the sessions on**: **Automatic: a free graphics card, else the processor** (Intel or AMD first, then NVIDIA), **Off: always the processor**, or one card by name. A card that cannot be used is listed but greyed out, with the reason, for example that it is passed through to a machine or belongs to one that starts with the box.
  - **Keyboard layout of new sessions**: **As the appliance**, or a layout of your own.
  - **Stop unused sessions after**: a session nobody has open for this many minutes is stopped; 0 keeps it running. 30 minutes unless you change it.
  - **Ports for the app screens (UDP and TCP)**: Web Browser 6172, Windows Apps 6173, Android Apps 6174, machine consoles 6175 and Remote Desktop 6176 unless you change them. The firewall opens them while the runtime runs, each under the app's name.
  - **Address from outside (optional)**: only for using the app screens from outside your home network (see below).
  - **Save** applies to the next session that starts; a running one keeps what it started with.
- **Sessions**: every session running now, by app, with what it draws on (a card, or the processor) and its keyboard layout.

Every graphics card of your box, and what it does for video, is on the [Media Runtime](media-runtime.md)'s page.

## Using the app screens from outside

On your home network you need to do nothing. For use from outside, forward the ports above (UDP and TCP) on your router to your Ignis box (`192.168.1.10`), and enter the public address your box is reached at under **Address from outside (optional)**. With Dynamic DNS on, an empty field takes its public address by itself. See [Network](../network.md) for the firewall.

## Good to know

- The runtime is built for each Ignis release. After an Ignis update, the Extensions page brings the one for the new release.
- While the Display Runtime is off or removed, the Web Browser, Windows Apps, Android Apps, Remote Desktop and the Local Desktop cannot start a session.
- A session drawn on the processor works, but uses processor time and is slower with video and 3D.
- With Intel SR-IOV, the host keeps the physical card while its virtual parts go to machines, so that card stays usable here.
- Each app screen can be shown only in the page of the app that started it, to a signed-in user. The picture is encrypted on its way to your browser.
- It stores nothing of yours, so removing it removes only programs.

[All apps](README.md) · [Extensions page](../apps.md)
