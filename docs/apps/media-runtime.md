# 🎛️ Media Runtime

The base of everything media and graphics, installed once instead of in every app: the one FFmpeg (with `ffmpeg` and `ffprobe`), the graphics card's drivers for video and 3D, the libraries that read music tags and photo details, support for HEIC pictures, and the one DLNA server for TVs and players.

<p><img alt="Media Runtime: FFmpeg with its hardware paths, VirtIO GPU (3D) and the graphics cards" src="../../assets/screenshots/apps/media.png" width="100%"></p>

## Installing

You do not need to add it yourself. It is installed by itself with the first app that needs it, from the [Extensions](../apps.md) page. It is listed there in the **Runtimes** group.

These apps use it: [Video Station](video.md), [Audio Station](audio.md), [Photos](photos.md), [Documents](documents.md), [Live TV](live-tv.md), [Surveillance](surveillance.md), [Drive](drive-shares.md), [Web & Mail](web-mail.md) and the [Display Runtime](display-runtime.md).

With an NVIDIA graphics card, also install [NVIDIA GPU](nvidia.md) (or [NVIDIA GPU Legacy](nvidia.md#nvidia-gpu-legacy) for an older card), so FFmpeg can use NVENC and NVDEC.

## What it does for you

- **One FFmpeg for everything**: Jellyfin's FFmpeg with its patches, used by Video Station, Live TV, Surveillance, Drive, DLNA and the app screens. It converts on your graphics card where it can: Quick Sync and VAAPI on Intel, VAAPI and Vulkan on AMD, NVENC on NVIDIA. It also brings Jellyfin's HDR tone mapping and AV1 encoding.
- **The graphics drivers**: Mesa for OpenGL and Vulkan, and the VAAPI and Quick Sync drivers, once for every app. The [Display Runtime](display-runtime.md) draws the app screens with them.
- **3D for Linux machines**: the **VirtIO GPU (3D)** display adapter (see below).
- **One DLNA server** for Video Station, Audio Station and Photos, so your TV and players find your media in one place. Each app still decides what it shares in its own settings.

## What you find on its page

The **?** on the page has the full help. **Refresh** in the header asks FFmpeg again what it finds.

- **FFmpeg**: the FFmpeg in use (**Jellyfin FFmpeg**) and, as badges, the hardware paths it finds on your box (`vaapi`, `qsv`, `cuda`, `vulkan` and so on). No badge means FFmpeg converts on the processor.
- **VirtIO GPU (3D)**: whether the machine editor offers the 3D display for Linux machines, which card it draws on, and if not, why.
- **Graphics cards in this appliance**: every graphics card of the host, its driver, and what the apps can use it for. A card passed through to a machine belongs to that machine and is not used here.

## 3D for Linux machines

With the Media Runtime installed and on, the machine editor offers **VirtIO GPU (3D)** under **Display adapter** when your box can run it. A Linux machine then draws its OpenGL and Vulkan graphics on the host's GPU. You still see it in the console as before.

- It needs an Intel, AMD or NVIDIA GPU that the host uses itself. A card passed through to a machine cannot also draw 3D.
- An NVIDIA card also needs [NVIDIA GPU](nvidia.md).
- Windows has no driver for it; a Windows machine stays on its usual display adapter.
- The Linux machine needs a current Linux with its graphics drivers, which every recent distribution has.
- If something is missing, the editor says what, and a machine set to 3D does not start until it is there.

See [Virtual Machines](../machines.md) for the machine editor.

## Good to know

- The apps above require it, so keep it installed while you use any of them. While it is off, recording in Surveillance and converting in Video Station, Photos and the others stop, the app screens draw on the processor, and machines lose the **VirtIO GPU (3D)** display.
- The 3D part fits only the Ignis release it was built for. After an Ignis update, **VirtIO GPU (3D)** is off until the Media Runtime for the new release is installed from the Extensions page; FFmpeg keeps working meanwhile.
- An update applies to the next conversion that starts; one already running, such as a camera recording, carries on.
- It holds no data of yours, only the programs and libraries the apps use, and the DLNA server's settings.

[All apps](README.md) · [Extensions page](../apps.md)
