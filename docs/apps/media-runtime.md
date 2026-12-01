# 🎛️ Media Runtime

The building blocks the media apps share, installed once instead of in every app: FFmpeg (with `ffmpeg` and `ffprobe`) for audio and video, the libraries that read music tags and photo details, and support for HEIC pictures. It has no page of its own.

## Installing

You do not need to add it yourself. It is installed by itself with the first app that needs it, from the [Extensions](../apps.md) page. It is listed there in the **Runtimes** group, beside the Graphics Runtime and NVIDIA GPU.

These apps use it: [Video Station](video.md), [Audio Station](audio.md), [Photos](photos.md), [Documents](documents.md), [Live TV](live-tv.md), [Surveillance](surveillance.md), [Drive](drive-shares.md), [Web & Mail](web-mail.md) and the [Graphics Runtime](graphics-runtime.md).

## What it does for you

- The media apps convert, read and play your files with it, on the processor.
- When the [Graphics Runtime](graphics-runtime.md) is installed and turned on, the apps use its FFmpeg first, so conversions can run on your graphics card.

## Good to know

- The apps above require it, so keep it installed while you use any of them.
- Like every app, it is updated on the Extensions page.
- It holds no data of yours: only the programs and libraries the apps use.

[All apps](README.md) · [Extensions page](../apps.md)
