# Features

Everything here is in the **stable** build (v1.6.4). Order follows the app's own navigation, so this doubles as a shot list.

Two labels matter per tool: the **menu** row you tap and the **page** title the screen then shows. They are often different — quote whichever one is actually on screen in the frame you are cutting.

The app is written for people without a networking background. It says "Check a website" rather than "Ping" and "Find security gaps" rather than "Port scan". Keep that plain voice in the edit; do not re-label screens with the technical term.

## Navigation

| # | Menu says | Page title says |
| --- | --- | --- |
| 0 | Your network | — (the home screen) |
| 1 | Scan your network | **Find devices** |
| 2 | Check a website | **Check connection** |
| 3 | Monitor server | **Server checker** |
| 4 | Find security gaps | **Find security gaps** |
| 5 | Find switch | **Switch neighbors** |
| 6 | Wake on LAN | **Wake a device** |
| 7 | Find website addresses | **Find website addresses** |
| 8 | Find a device name | **Find device name** |
| 9 | Subnet calculator | **IP subnet calculator** |
| 10 | Support Vernet | **Donate** |

A **Settings** entry sits alongside these, and **Speed Test** is reached from the home screen.

## 0. Your network

The opening screen. Two panels, **WI-FI CONNECTION** and **WI-FI ROUTER**, plus **Network Score** — one weighted health reading with an **Improve Your Score** list of next steps such as **Run Network Scan** and **Check Wi-Fi Connection**.

The natural establishing shot: it shows the whole network before the edit dives into a tool.

## 1. Find devices

Scans the local network and lists everything connected. Each row carries **Device**, **Vendor**, **IP address** and **MAC address**. From here: **Scan report** for one completed scan, and **Previous scans** / **Scan activity** for history. Finishing a search raises a **Device search complete** notification.

The strongest sequence in the app — run a scan, watch devices arrive, tap one.

## 2. Check connection

Tests whether a website or device is responding. The one control is **Number of connection checks**. Results read **Checks sent**, **Replies received**, **Packet loss**, **Total time**, **Min**, **Avg**.

## 3. Server checker

Watches a host. Pick a **Host or URL** and a **Check type**. If a monitored server stops answering, a **Server is unreachable** notification is raised — the beat to use if the story is "get told before your site is down".

## 4. Find security gaps

Scans a device for open ports to show which services are reachable. This is the "is my network exposed?" material.

## 5. Switch neighbors

Discovers the switch and port a device is hanging off. Also has a **Paste switch CLI output** mode for reading a switch's own output instead of querying it.

Aimed at people with real network gear. Only include it if the video is for that audience — it will confuse a home-network edit.

## 6. Wake a device

Sends a wake packet to a sleeping machine by **MAC address**, and saves computers you use often. With nothing saved the screen reads *"No saved devices yet."*

## 7–8. Find website addresses / Find device name

Forward and reverse lookup: the addresses behind a domain, and the name behind an address.

## 9. IP subnet calculator

Works out a subnet from an **IP address / prefix**, for IPv4 and IPv6.

## Speed Test

Measures real download and upload speed in the app, running against **Measurement Lab (M-Lab)** with a **Test Server** named on screen. It asks for agreement to the data policy (**I agree to the data policy**) before it starts.

Film the consent step or cut around it — decide before recording, because it gates the result.

## Device details

Reached by tapping a device in **Find devices**. Shows that device's addresses, vendor and the services found on it.

## Support Vernet and Settings

**Support Vernet** covers donations, stars and ratings, and opens on **Donate**. **Settings** holds **Theme** (**Choose app appearance**), **About**, **Source Code**, **Report Issues**, **Rate Vernet**, and **Updates & beta** for the beta channel and **What's new**.

---

## Not in the stable build

Do not present these as shipped:

- **Language** — both the first-run chooser (*"Which language should Vernet use?"*) and the Settings row are v1.7.x beta only. There is no language control in stable.
- The full **German translation** — v1.7.x beta only.
- Any reworked **Network Score** display seen in a beta build.

## Build variants

The Google Play build carries a sponsored banner row in its lists and an in-app update check. The F-Droid build has neither. If a clip is meant to stand in for the F-Droid or Linux version, make sure no ad row appears on screen.
