# 🟩 NVIDIA GPU

The NVIDIA driver for your Ignis box, so containers and apps can use an NVIDIA graphics card. Use it for Jellyfin or Plex transcoding, AI and other containers on an NVIDIA card. It has no page of its own.

## Installing

Install **NVIDIA GPU** from the [Extensions](../apps.md) page, in the **Runtimes** group. It is only useful with an NVIDIA graphics card in the box. It works best with [Docker](docker.md): containers can then use the card.

Other apps use it too when it is installed and turned on:

- the [Graphics Runtime](graphics-runtime.md): app screens drawn on the NVIDIA card, video conversion on it (NVENC and NVDEC), and 3D for Linux machines;
- [AI](ai.md): language models on the card.

The **Info** page's driver check also offers it when it finds an NVIDIA card without a driver.

## First steps

Install it and turn it on. Nothing else to set up. To check that it started, open its **Log** on the Extensions page: it lists the cards it found.

## Good to know

- The driver is built for the kernel of each Ignis release. After an Ignis update it updates itself to the build for the new release; until then it does not start.
- A card passed through to a virtual machine belongs to that machine and is not used by the host. If every NVIDIA card is passed through, or there is no NVIDIA card at all, the driver does not start and says why in its log.
- When Ignis starts, the driver starts before Docker. If Docker is already running when you turn the driver on, Docker is told about the card by itself.
- Android Apps cannot draw on NVIDIA cards; it uses the processor instead.
- It holds no data of yours, only the driver.

[All apps](README.md) · [Extensions page](../apps.md)
