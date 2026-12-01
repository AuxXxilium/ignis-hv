# 🎨 Graphics Runtime

Everything graphics, in one package. The **Display Runtime** is the screen the Web Browser, Windows Apps, Android Apps and Remote Desktop run on, and it streams their screens and the machine consoles to your browser. The **Video Compute Runtime** converts video on your graphics card and gives Linux virtual machines 3D graphics on the host's GPU.

<p><img alt="Display Runtime: the graphics cards and the running sessions" src="../../assets/screenshots/apps/display.png" width="49%"> <img alt="Video Compute Runtime: the two FFmpeg builds" src="../../assets/screenshots/apps/vcrt.png" width="49%"></p>

## Installing

You rarely add it yourself: it is installed with the apps that need it, from the [Extensions](../apps.md) page, where it is listed in the **Runtimes** group. It is one package with two parts, the **Display Runtime** and the **Video Compute Runtime**. One switch turns both on or off, updates and removes them.

- It requires the [Media Runtime](media-runtime.md), which is installed with it.
- With an NVIDIA graphics card, also install [NVIDIA GPU](nvidia.md): without it, NVIDIA cards are not used for drawing, video or 3D.
- Without a graphics card everything still works, drawn on the processor, just more slowly.

## First steps

Usually none: the apps that use it start their own sessions. Look at its page once to check that your graphics card shows as **Usable**, and set the keyboard layout if typing in the app screens gives wrong characters.

## What you find on its page

The page has two tabs, one per part. The **?** on the page has the full help for each.

### Display Runtime

- **Graphics card**:
  - **Draw the sessions on**: **Automatic: a free graphics card, else the processor** (Intel or AMD first, then NVIDIA), **Off: always the processor**, or one card by name.
  - **Keyboard layout of new sessions**: **As the appliance**, or a layout of your own.
  - **Ports for the app screens (UDP and TCP)**: Web Browser 6172, Windows Apps 6173, Android Apps 6174, machine consoles 6175 and Remote Desktop 6176 unless you change them. The firewall opens them while the runtime runs, each under the app's name.
  - **Address from outside (optional)**: only for using the app screens from outside your home network (see below).
  - **Save** applies to the next session that starts; a running one keeps what it started with. Each app can choose otherwise in its own settings.
- **Sessions**: every session running now, by app, with what it draws on (a card, or the processor) and its keyboard layout.
- **Graphics cards in this appliance**: every card with its driver. **Usable** means a session may draw on it; otherwise the reason is shown, for example that the card is passed through to a machine or belongs to one that starts with the appliance.

### Video Compute Runtime

The **FFmpeg** card. Two FFmpeg builds come in the package; pick one and press **Save**:

- **FFmpeg (BtbN)**: plain FFmpeg, the newest release. Used when you choose nothing else.
- **Jellyfin FFmpeg**: FFmpeg with Jellyfin's changes, including HDR to SDR tone mapping on the graphics card. Better for converting on a graphics card, HDR films above all, and the one with Quick Sync on Intel graphics older than Tiger Lake.

Each build shows its version and, as badges, the hardware it can use on your box (`vaapi`, `vulkan`, `cuda`, `qsv` and so on). The one in use is marked **On the path**. A change applies to the next conversion that starts.

The media apps (Video Station, Photos, Surveillance, Drive and others) use this FFmpeg first when the runtime is on, so they convert on your graphics card.

## 3D for Linux machines

With the Graphics Runtime installed and on, the machine editor offers **VirtIO GPU (3D)** under **Display adapter** when your box can run it. A Linux machine then draws its OpenGL and Vulkan graphics on the host's GPU. You still see it in the console as before.

- It needs an Intel, AMD or NVIDIA GPU that the host uses itself. A card passed through to a machine cannot also draw 3D.
- An NVIDIA card also needs [NVIDIA GPU](nvidia.md).
- Windows has no driver for it; a Windows machine stays on its usual display adapter.
- The Linux machine needs a current Linux with its graphics drivers, which every recent distribution has.
- If something is missing, the editor says what, and a machine set to 3D does not start until it is there.

See [Virtual Machines](../machines.md) for the machine editor.

## Using the app screens from outside

On your home network you need to do nothing. For use from outside, forward the ports above (UDP and TCP) on your router to your Ignis box (`192.168.1.10`), and enter the public address your box is reached at under **Address from outside (optional)**. See [Network](../network.md) for the firewall.

## Good to know

- The runtime is built for each Ignis release. After an Ignis update, the Extensions page brings the one for the new release. Until it is installed, **VirtIO GPU (3D)** is off; FFmpeg keeps working.
- While the Graphics Runtime is off or removed, the Web Browser, Windows Apps, Android Apps and Remote Desktop cannot start a session, the media apps convert on the processor, and machines lose the **VirtIO GPU (3D)** display.
- A session drawn on the processor works, but uses processor time and is slower with video and 3D.
- With Intel SR-IOV, the host keeps the physical card while its virtual parts go to machines, so that card stays usable here.
- Each app screen can be shown only in the page of the app that started it, to a signed-in user. The picture is encrypted on its way to your browser.
- The Video Compute Runtime stores nothing of yours, so removing it removes only programs and drivers.

[All apps](README.md) · [Extensions page](../apps.md)
