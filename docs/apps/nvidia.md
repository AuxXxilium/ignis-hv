# 🟩 NVIDIA GPU

The NVIDIA driver for your Ignis box, so containers and apps can use an NVIDIA graphics card. Use it for Jellyfin or Plex transcoding, AI, the app screens and 3D in machines on an NVIDIA card. It has no page of its own.

There are two NVIDIA packages. **NVIDIA GPU** is for GeForce GTX 16, RTX 20 and newer cards. Older cards take [NVIDIA GPU Legacy](#nvidia-gpu-legacy). You install one of the two.

## Installing

Install **NVIDIA GPU** from the [Extensions](../apps.md) page, in the **Runtimes** group. It is only useful with an NVIDIA graphics card in the box. It needs no other app.

Other apps use it when it is installed and turned on:

- [Docker](docker.md): containers can use the card (the driver brings NVIDIA's container toolkit for that);
- the [Media Runtime](media-runtime.md): video conversion on the card (NVENC and NVDEC) and 3D for Linux machines;
- the [Display Runtime](display-runtime.md): app screens drawn on the card;
- [AI](ai.md): language models on the card.

The **Driver Check** on the **Info** page also offers it when it finds an NVIDIA card without a driver, and names the package your card needs.

## First steps

Install it and turn it on. Nothing else to set up. To check that it started, open its **Log** on the Extensions page: it lists the cards it found.

## NVIDIA GPU Legacy

NVIDIA's current driver no longer supports older cards. **NVIDIA GPU Legacy** brings NVIDIA's driver 580 for them: GeForce GTX 750 to GTX 1080 Ti, GT 1030, TITAN X, Xp and V, Quadro M and P.

- It does everything NVIDIA GPU does: Docker, AI, the Media Runtime, the Display Runtime and 3D in machines. Apps that need NVIDIA GPU take it as well.
- Install it from the [Extensions](../apps.md) page, in the **Runtimes** group, instead of NVIDIA GPU. Install one of the two, not both.
- Not sure which one your card needs? The **Driver Check** on the **Info** page names the right one. NVIDIA GPU also says so in its log when it finds a card it cannot use.

## Good to know

- The driver is built for the kernel of each Ignis release. After an Ignis update it updates itself to the build for the new release; until then it does not start.
- A card passed through to a virtual machine belongs to that machine and is not used by the host. If every NVIDIA card is passed through, or there is no NVIDIA card at all, the driver does not start and says why in its log.
- When Ignis starts, the driver starts before Docker. If Docker is already running when you turn the driver on, Docker is told about the card by itself. A second NVIDIA card is given to containers too.
- Android Apps cannot draw on NVIDIA cards; it uses the processor instead.
- It holds no data of yours, only the driver.

[All apps](README.md) · [Extensions page](../apps.md)
