# ⚡ Speedtest

Speedtest measures how fast your Ignis box's internet connection is: download, upload, latency (ping), jitter and packet loss. It uses Speedtest by Ookla against Ookla's servers and keeps your last 20 results, so you can check that your provider delivers what you pay for and see when the line gets slow.

<img alt="Speedtest: the latest result and a history of tests" src="../../assets/screenshots/apps/speedtest.png" width="100%">

## Installing

Install **Speedtest** from the [Extensions](../apps.md) page. It needs no other app. Its page is for accounts with the System permission.

Ookla's program is not part of the app. It is downloaded from Ookla when it is first needed (about 1.1 MB) and checked before every run.

## First steps

1. Open **Speedtest**.
2. Press **Get the Speedtest program**. Ignis downloads it and checks it.
3. Read Ookla's conditions on the **Speed test** card. The buttons **Licence agreement**, **Terms of use** and **Privacy policy** open them. Ookla receives your public address and the results, and allows its program for personal, non-commercial use only.
4. Press **Accept and run**. This agrees to Ookla's terms for this Ignis and starts the first test.

## What you find on its page

The **?** on the page opens its help.

* **Speed test**: choose the **Server**: **Nearest server (automatic)** lets Ookla choose, or pick one from the servers near you. **Run speed test** starts a test; it takes about 30 seconds, and the figures fill in while it measures. **Stop** ends it early. At the foot of the card: who accepted Ookla's terms and when, with **Withdraw**.
* **Latest result**: **Download** and **Upload** in Mbit/s with the amount transferred, **Ping** with its jitter, then **Server**, **Provider**, **Packet loss**, **Latency while loaded** (the latency during the download and the upload) and the **Network adapter** the test went out through. **Result at Ookla** opens the same result on Ookla's website.
* **History**: the last 20 tests, newest first, with the median download and upload under the title. Tests from a timetable are marked **scheduled**, the others with the account that ran them. The bin button clears the list.

To test regularly, add the task **Run a speed test** on the **Schedules** page. Leave its **Server** empty to use the nearest one. The result goes into the history.

## Good to know

* The test runs on Ignis, not in your browser. It shows what your machines, containers and apps get, not what the computer you sit at gets.
* Other traffic counts against the result: a machine downloading, a backup, a camera uploading. Run a second test before you trust a low one.
* **Latency while loaded** much higher than **Ping** means the line's buffers fill up under load.
* A scheduled test never accepts Ookla's terms itself. It fails until someone has run the first test on the page.
* Only one test or download runs at a time. A test that has not finished after four minutes is stopped.
* **The download failed**: Ignis could not reach Ookla. Check its internet access under **Network & Firewall › Networks**, and the DNS servers behind the gear there.
* A firewall that blocks outgoing connections to Ookla's servers makes every test fail.
* Updates keep Ookla's program, the acceptance of its terms, the chosen server and the history. Uninstalling deletes them, so the next installation starts with the download and the terms again.
* **Withdraw** takes back the acceptance. The program stays downloaded, but no test runs, scheduled or not, until someone accepts the terms again.

[All apps](README.md) · [Extensions page](../apps.md)
