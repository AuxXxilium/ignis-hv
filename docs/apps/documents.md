# 🗂️ Documents

Documents is a paperless archive. Scans, PDFs and photos of letters are read with text recognition and kept as searchable PDFs, filed by correspondent, type and tags. You find any letter again by a word in it, and everything stays on your Ignis: no text and no picture leaves it.

<img alt="Documents: twelve filed letters as tiles, each with its date, correspondent and tags, and the search and filters above them" src="../../assets/screenshots/apps/documents.png" width="100%">

## Installing

Install **Documents** from the [Extensions](../apps.md) page. It brings the [Media Runtime](media-runtime.md) with it, which it uses to read pictures and scans.

It works better with [Drive & Shares](drive-shares.md): the archive lives in a share, and Drive's viewer shows office files and Markdown inside Documents. You need at least one share before you can start.

## First steps

1. Open **Documents** and press the gear. An admin chooses **The archive folder**: a folder in a share where the documents are kept.
2. If you like, choose **The inbox folder** too: whatever a scanner, a computer or Drive puts there is taken in after a few seconds and removed from the inbox.
3. Pick the **Languages of your documents**. English, German, French, Spanish and Russian are included; two or three are best, since each one more makes reading slower.
4. Press **Upload**, or drop files on the page. Documents reads them and files them on the **Documents** tab.

## What you find on its page

The page has three tabs. Its settings sit behind the gear, and the **?** next to it opens the full help.

* **Documents**: your archive as tiles or a list. The search box finds documents with every word you type, also words that begin with them (`strom` finds "Stromrechnung"), and accents do not matter. Narrow it down by correspondent, type, tags and date. **Save view** keeps a search and its filters under a name. **Select** lets you tag, file or delete many documents at once.
* **Inbox**: what is being read now, and files that could not be read, with **Try again**.
* **Filing**: your **Correspondents** (who a document is from or to), **Document types** (invoice, contract, letter…), **Tags**, **Custom fields** (an amount, a contract number, a due date) and **Rules**.

### Filing by itself

* **Suggestions** are learned from what you file: after two documents of the same kind, the next one like them gets suggestions. With **File new documents by themselves** on, a very likely suggestion is applied at once.
* **Rules** file every new document whose text matches: **Any of these words**, **All of these words**, **This exact text** or **A regular expression**. A rule then sets a tag, a correspondent or a type.
* The date of a document is found in its text (21.11.2026, 2026-11-21, 21 November 2026 and the like). The title is the file name, or the first line of the text when the name says nothing (such as `scan_0001`).

### Settings (the gear)

* **The archive folder** and **The inbox folder**.
* **Fetch documents from email**: Documents looks into a mailbox every few minutes and takes in the attachments of new messages (PDFs, pictures and office files). You enter the server, port, security (**SSL/TLS** or **STARTTLS**), user and password, and choose whether the message is marked as read or moved to a folder afterwards.
* **Documents from the inbox and by email belong to**: the user who owns them.
* **Text recognition**: the languages, and whether PDFs that already have their own text are read again.
* **File new documents by themselves**.

## Getting documents in

* **Upload** on the page, or drop files on it.
* **Scan to a share**: set your scanner to save into the inbox folder.
* **By email**: forward letters to the mailbox you set up.

Documents takes PDFs, pictures (JPEG, PNG, TIFF with several pages, WebP, GIF, BMP), Word, Excel and PowerPoint files, OpenDocument files, text, Markdown, CSV and saved emails (.eml). A file that is already in the archive, byte for byte, is not taken twice: from the inbox it is moved to a **Duplicates** folder there.

## Who sees what

A document belongs to the user who added it. Its owner can share it with other users, or with everyone who has a role (see [Users](../users.md)). Accounts that may manage storage see and change every document, and set up the folders and the email account.

## Good to know

* A PDF that already has text of its own (made by a program, not scanned) is not read again unless you choose so in the settings.
* Deleting a document also deletes its files in the archive. This cannot be undone.
* Suggestions are learned on your Ignis; nothing is sent anywhere to learn them.
* The archive folder holds each document twice: the file as it came (**Originals**) and the searchable PDF (**Searchable**), by year, named with the document's number and title. As it is a share, [Backup & Sync](backup-sync.md) backs it up and Drive shows it.
* Removing the app keeps the index (the text, the filing, who sees what).

[All apps](README.md) · [Extensions page](../apps.md)
