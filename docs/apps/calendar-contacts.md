# 📅 Calendar & Contacts

Calendar & Contacts keeps your calendars, tasks and contacts on your Ignis box and brings them to every phone and computer, over CalDAV and CardDAV. In the browser you get month, week and list views, a task list and an address book. If you like, it keeps everything in step with a Google account.

<img alt="Calendar & Contacts: a month of family events, with the calendars and a task list beside it" src="../../assets/screenshots/apps/calendar.png" width="100%">

## Installing

Install Calendar & Contacts from the [Extensions](../apps.md) page. It needs no other app.

It works better with the Mail Server from [Web & Mail](web-mail.md): mailboxes can then sign in with their mail address and mail password, and Webmail shows their contacts.

## First steps

1. Make an app password for the device in your profile: your name at the top right › **My profile**, a name such as `Phone`, and its switch for **Calendar & Contacts** on. The password is shown only once: type it into the device straight away. See [Users](../users.md) for app passwords.
2. Open **Calendar & Contacts** in the sidebar and click the gear button beside the **?**.
3. Set up the device with the **Server** address and **User name** shown under **Connect your devices** (see below).

Your first calendar and address book (**Calendar** and **Contacts**) are made when you first sign in from a device. Under **Your calendars and address books** you can add more with **New calendar** and **New address book**.

Every Ignis user has their own calendars and address books. The page always shows the signed-in user's.

## What you find on its page

### Calendar

All your calendars together, each in its colour. Tick or untick a calendar on the left to show or hide it; right-click it to show only that one or to change its colour. **Month**, **Week** and **List** show the same events; **Today** and the arrows move in time.

- Click an empty day (or an hour in the week) to add an event there, or press **New event**.
- Drag an event to another day or time; in the week, drag its lower edge to make it longer or shorter.
- An event has a title, a calendar, a start and end (a whole day, or times in a time zone you choose), a place, a description and reminders, which your devices show.
- **Repeat** makes a series: daily, weekly, monthly or yearly, ending never, on a date or after a number of times. Changing one event of a series asks whether it is for **this event only** or for **all events of the series**.
- **Birthdays from the contacts** adds your contacts' birthdays, with their age where the year is known.

### Tasks

Beside the calendar, your tasks, the ones due soonest first; overdue ones are red. Type a task and press Enter to add it, and tick it when it is done. Click a task to give it a due date, a priority or notes. Phones and Thunderbird show the same tasks.

### Contacts

The contacts of all your address books, with a letter index and a search for names, companies, email addresses, phone numbers and groups. Click a contact to see it, and **Edit** to change it. **New contact** adds one.

### Settings (behind the gear)

- **Connect your devices**: the **Server** address and your **User name**, each with **Copy**, and steps for iPhone, iPad and Mac, Android, Thunderbird and Outlook on Windows.
- **Open your profile**: your app passwords, one per device, live in your profile. Revoking one there stops only that device.
- **Google account**: keeping in step with Google (see below).
- **Your calendars and address books**: **Rename**, **Delete**, **Import** and **Export** for each.

The **?** button on the page explains every part in more detail.

## Connecting devices and apps

The server address is your box's address with `/dav/`, for example `https://192.168.1.10:8443/dav/`. Most apps also find the calendars from the box's address alone. Sign in with your Ignis user name (for example `alex`) and an app password. Your profile says whether calendar apps may also use your own Ignis password.

- **iPhone, iPad and Mac:** Settings › Calendar › Accounts › Add Account › Other › **Add CalDAV Account**, with the server address, your user name and an app password. Do the same with **Add CardDAV Account** for the contacts.
- **Android:** install DAVx⁵ (from F-Droid or Google Play), add an account with **Log in with URL and user name**, and choose the calendars and address books to sync.
- **Thunderbird:** Calendar › New Calendar › On the Network, and Address Book › New CardDAV Address Book. Thunderbird finds the calendars and address books from the address.
- **Outlook on Windows:** Outlook does not speak CalDAV itself; add the free CalDav Synchronizer add-in.
- **Mailboxes of the Mail Server** sign in with their full mail address (for example `alex@example.com`) and their mail password.
- **The clock in the Ignis desktop's taskbar** shows your events, and you can add one there.

### Google account

To keep your calendars and contacts in step with Google, you make your own OAuth client in the Google Cloud console once; the **Google account** card lists the steps. Enter the **Client ID** and **Client secret**, press **Save**, then **Sign in with Google**. Google then sends the browser to an address on `127.0.0.1` that does not open; that is expected. Copy that tab's whole address into the field and press **Finish**.

After that it syncs every 15 minutes. **Sync now** runs at once, and **Disconnect** stops syncing and keeps what is already on Ignis. In the Google console, press **Publish app**: an app left in testing is signed out after seven days.

## Good to know

- No extra port is opened: devices reach Calendar & Contacts on the same ports as the Ignis interface, with its certificate.
- Calendar apps cannot answer a second sign-in step, which is why they use an app password. An app password made for Calendar & Contacts opens your calendars and contacts and only what else you switch on for it. App passwords made on this page before moved to your profile and keep working.
- When the same entry changed on both Ignis and Google, the later change is kept.
- Times are shown in your browser's time zone.
- Updates and uninstalling keep calendars, contacts, app passwords and Google sign-ins.
- **Export** gives a **Calendar file (.ics)**, a **Contacts file (.vcf)** or a **Spreadsheet (CSV)**: an easy copy to keep elsewhere. **Import** takes `.ics`, `.vcf` and CSV exports from Google, Outlook and other apps (up to 32 MB).
- **Delete** on a calendar or address book removes it with every entry, here and on every device that syncs it.

[All apps](README.md) · [Extensions page](../apps.md)
