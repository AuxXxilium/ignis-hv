# 💬 Chat & Calls

Chat & Calls brings messages, pictures and files, in twos or in groups, and voice and video calls with screen sharing, to the people who have an account on your Ignis. There is no sign-up, it is end-to-end encrypted, and it talks to no outside server. Use it for a private family chat, video calls with relatives, or a team chat for a small office, in the browser and in the Ignis app.

## Installing

Install **Chat & Calls** from the [Extensions](../apps.md) page. It needs no other app.

Every Ignis user already has a chat account: it is made the first time they open Chat, or someone writes to them. They sign in with their Ignis sign-in. To add people, create Ignis users on the **Users** page (see [Users](../users.md)). Nobody without an Ignis account can join.

## First steps

1. Open **Chat & Calls**.
2. The first time, Chat shows **Your recovery key**. Save it now, for example in a password manager or printed (**Copy** or **Save as file**), then tick **I have saved my recovery key**. It unlocks your encrypted messages on new devices and browsers, it is shown only this once, and nobody can get it back for you.
3. Press **New conversation**. Pick one person for a conversation of you two, or several for a group (with a **Group name** if you like).
4. Write your first message.

## What you find on its page

The **?** on the page opens its help. The settings sit behind the gear beside it.

* **Conversations**: your chats, in twos and in groups. Send a file with the paper clip, by dragging it onto the conversation, or by pasting a picture, up to 100 MB each. Pictures and videos show in the conversation; click a picture to see it large.
* **Calls**: the phone and camera buttons start a **Voice call** or **Video call** in the open conversation, for everyone in it. The others see a **Join** card while they have Chat open, and the conversation shows **Call going on** until the last one leaves. In a call you can switch your microphone and camera off and on, or share your screen. Your browser asks once whether Chat may use the microphone and camera.
* **The bell**: when Chat is not open, a new message reaches you under the bell at the top of Ignis after a few seconds, and a call at once.
* **Settings** (the gear):
  * **Recovery key**: **Add a device** approves a new browser or device; **Make a new recovery key**; **Lost it? Start over**.
  * **Other chat apps**: the **Homeserver**, your **User name** and how other Matrix apps sign in.

## Connecting devices and apps

* **The Ignis app**: its **Chat** tab has the same conversations and calls, on phones and computers.
* **A new browser or device**: your messages are locked there until you trust it. On the new one choose **Approve from another device**: it shows a QR code and 16 numbers. On a device you already use, open the gear, choose **Add a device**, and scan the code or type the numbers. Or enter your recovery key on the new one. After that it keeps the key, and signing in to Ignis there shows your messages without asking.
* **Element, FluffyChat and other Matrix apps** can show your conversations too. Open the gear: under **Other chat apps** you find the **Homeserver** address and your **User name**. Depending on your Ignis, they sign in with a password you make there with **Make a password** (shown only once; a new one signs the other apps out), or with what you chose in your profile under **Sign-in for other apps**. Enter your recovery key in those apps as their Security Key to read older messages.
* Phone apps accept only a trusted certificate: give Ignis one under **System › Name & access**, or they cannot connect.
* **Calls** go straight between your device and Ignis: on your network, over the [VPN](vpn.md), or anywhere Ignis's ports TCP 7881 and UDP 7882 can be reached. The firewall opens them while Chat runs. Calls work in the browser and the Ignis app only, not in other Matrix apps.

## Good to know

* Keep your recovery key safe. If you lose it and have no device left that reads your messages (for example after an admin reset your password), **Start over** makes new keys, and older messages can then no longer be read on devices that do not have them already.
* When an Ignis user is deleted, their chat account is closed a few minutes later. Its name cannot be used for chat again.
* Encrypted calls need a current Chrome, Edge, Firefox or Safari, or the Ignis app.
* Conversations from before encryption are switched to it the first time they are opened.
* Messages, pictures, files and calls are end-to-end encrypted on your devices. Ignis forwards only what it cannot read: a stolen disk, a backup, other users and admins see nothing. Ignis never holds your key.
* Uninstalling Chat & Calls keeps the conversations.

[All apps](README.md) · [Extensions page](../apps.md)
