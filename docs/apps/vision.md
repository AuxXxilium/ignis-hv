# 👁️ Vision Runtime

The Vision Runtime is the image recognition that [Photos](photos.md) and [Surveillance](surveillance.md) use: it finds objects, faces and number plates in pictures. It has no page of its own. Everything is recognised on your Ignis box; no picture is sent anywhere.

## Installing

You do not need to add it yourself. Photos and Surveillance recommend it: after you install one of them, the [All apps](../apps.md) page offers the Vision Runtime too. You can also install it on its own from the **All apps** page.

It does not require any other app, and it needs no graphics card: the recognition runs on the processor.

## What it adds

With the Vision Runtime installed and switched on:

- **Photos** finds faces and groups them into people, and recognises things in your photos such as dogs, cars or food. Switch both on in Photos' settings.
- **Surveillance** recognises people, vehicles, animals, faces and number plates while there is motion, fills its **People** and **Plates** tabs, and can alert you. Switch recognition on in each camera's settings.

## First steps

1. Install the Vision Runtime from the **All apps** page and make sure it is switched on.
2. In Photos, open the settings and switch on **Find faces and group them into people** and **Recognise things in photos (dogs, cars, food…)**. Photos then looks through your library by itself.
3. In Surveillance, open a camera's settings and switch on **Look at what moves: people, vehicles and animals, faces and number plates**.

## Good to know

- It recognises 80 kinds of everyday objects, faces, and number plates with Latin letters and digits.
- Recognition uses processor time. Surveillance only looks while there is motion; Photos looks through new photos as they are found.
- Its models come with it, under permissive licences; nothing is downloaded when it runs.
- If the **All apps** page reports that it was built for another Python, install the Vision Runtime made for your Ignis release.
- It keeps no data of its own. The people, faces and plates it helps to find belong to Photos and Surveillance; switching the Vision Runtime off or removing it leaves them as they are.

[All apps](README.md) · [Installing apps](../apps.md)
