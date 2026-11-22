# Features

Everything in this list is in the **stable** build (v1.6.4). Order follows the app's own navigation, so it doubles as a shot list.

The app is written for people without a networking background. It says "Check a website" rather than "Ping", and "Find security gaps" rather than "Port scan". Keep that plain voice in the edit — do not re-label a screen with the technical term, and do not add a caption that translates the app back into jargon.

---

## Navigation

The shell changes at **600 px width**, which decides how most of the app looks on camera:

- **Phone (up to 600 px)** — a top app bar with a hamburger that opens the navigation as a drawer. Pages do not draw their own heading; the app bar carries it. There is **no bottom navigation bar** at any size.
- **Desktop (above 600 px)** — a persistent left rail with no app bar. The rail collapses from 272 px (labels visible) to 72 px (icons only) via a toggle button, so you can film both a wide and a narrow desktop framing of the same screen.

The rail, top to bottom. A divider sits after **Check a website**, after **Find website addresses** and after **Find switch**, breaking it into groups of three, three, three and two:

| # | Menu row | Screen it opens |
| --- | --- | --- |
| 1 | **Home** | the dashboard |
| 2 | **Scan your network** | **Find devices** |
| 3 | **Check a website** | **Check connection** |
| — | *divider* | |
| 4 | **Monitor server** | **Server checker** |
| 5 | **Find security gaps** | **Find security gaps** |
| 6 | **Find website addresses** | **Find website addresses** |
| — | *divider* | |
| 7 | **Find a device name** | **Find device name** |
| 8 | **Subnet calculator** | **IP subnet calculator** |
| 9 | **Find switch** | **Switch neighbors** |
| — | *divider* | |
| 10 | **Wake on LAN** | **Wake a device** |
| 11 | **Support Vernet** | **Donate** |
| Footer | **Settings** | **Settings** |

Two quirks worth knowing before you caption anything:

- On a phone, row **Home** shows the app-bar title **"Your network"** — never "Home".
- **Speed Test has no navigation row.** It is reached from the dashboard only.

## Home dashboard

A scrollable page, content capped at 1180 px, pull-to-refresh anywhere. On a wide window the Wi-Fi and Speed Test panels sit side by side; on a phone they stack.

Top to bottom:

1. **Header** (desktop only, not rendered on phones): label **"NETWORK OVERVIEW"**, title **"Your network"**, subtitle **"A live view of your Wi-Fi and internet connection."**, with a support icon and a **Refresh dashboard** icon button.
2. **Network Score card** (see below).
3. **CONNECTION PATH** — three nodes, **THIS DEVICE** → **WI-FI ROUTER** → **INTERNET**, showing the device IP, the gateway address, and **Connected** / **Disconnected** / **Checking…**. Drawn horizontally above 480 px, stacked as vertical segments below it. Lays out cleanly for a "trace the packet" beat.
4. **WI-FI CONNECTION** — a status pill reading **CHECKING…**, **CONNECTED** or **NOT CONNECTED**, then **Signal strength** with a quality word (**Excellent** and down through the scale) and a **dBm** number, plus fields **DEVICE IP**, **GATEWAY** (which can carry a **CUSTOM** badge) and **ACCESS POINT** (shown only when the access point is actually known).
5. **SPEED TEST** — an **M-Lab** pill and rows **Download**, **Upload**, **Latency**.

**Buttons.** The primary action is a filled **"Scan your network"** button with a radar icon; while a scan runs it reads **"Scanning your network…"**. Once finished it reports the yield: **"1 device found"** or **"4 devices found"**. Next to it is a history icon button, **Previous scans**. The speed panel's button reads **"Start Speed Test"**, becoming **"Run New Test"** after a run, with a **View last result** icon.

**Before any data**, the speed rows show blurred placeholders — `00.0 Mbps`, `0.0 Mbps`, `00 ms` — so an untouched dashboard still looks populated rather than blank. Wi-Fi values read **Checking…** and signal reads **"Measuring signal…"**. If the interface is down, addresses read **"Unavailable"** and scanning is blocked.

> The Wi-Fi **name** (SSID) is deliberately not shown on this screen. Do not expect it in a shot, and do not add it as a caption.

## Network Score

One number out of 100, built from **five weighted factors**, not one:

| Factor | Weight | On-card chip |
| --- | --- | --- |
| Security | 25% | **SEC** |
| Health | 25% | **HLT** |
| Reliability | 25% | **REL** |
| Speed | 15% | **SPD** |
| Vulnerabilities | 10% | **VUL** |

The card shows the integer, a **/100** badge, the label **NETWORK SCORE**, a plain-language line — **"Your network is in good shape"** (70+), **"Some areas need attention"** (40+), **"Network issues detected"** (below that), **"Score not yet computed"** — and the five mini bars. Colour follows the reading: good, then **amber**, then **red**. Before it has run the card invites **"Tap to assess your network"**; while computing it reads **"Computing your network score..."**; on failure **"Unable to compute score. Tap to retry."**

The detail page adds a circular gauge reading **"out of 100"**, a headline of **Good** / **Moderate** / **Needs Attention** / **Unknown**, a **Score Breakdown** of expandable tiles, factor lists grouped as **What's good** / **What needs improvement** / **Info**, and a decay notice **"Score reduced due to age"** when the inputs are stale.

**Improve Your Score** lists only the factors that are below 100, each as a tile that jumps straight to the fix: **Run Network Scan** ("Discover devices and assess security", or **"Critical: Identify unknown devices on your network"** when security is badly off), **Check Wi-Fi Connection** (opens **Wi-Fi Health Tips**), **Monitor Servers**, **Test Internet Speed**, **Review Security**. This is the strongest "the app tells you what to do next" material in the product.

## Find devices

Opens from **Scan your network**. The scan **starts automatically** when the page opens — there is no start button here. The only manual control is a replay icon in the results header.

Progress, in the order it appears:

- A spinner with **"Looking for devices connected through 192.168.1.1"** when the gateway is known, otherwise **"Looking for devices connected to your local network"**, plus **"{percent}% scanned"**.
- Then the list streams in under a bar reading **"Scanning 42%"** (or **"Starting scan..."** before the first tick). Rows arrive **incrementally**, batched about ten times a second, always sorted by IP. Header count reads **"Found 3 connected devices so far"**.
- Finish: **"Scan complete - 3 devices found"**, shown as both the header and a snack bar.

**Row anatomy:** a device-type icon, then the make/model label or **"Unknown device"**, a **"This device"** chip on your own machine, and a subtitle of `IP, MAC · Vendor` followed by coloured service names when open ports were found. Each row can carry a power icon (**Wake a device**) and a radar icon (**"Look for reachable services on this device"**).

**Gestures:** tap opens **Device details**. Long-press copies the address and confirms **"Device address copied"**.

**Errors:** **"We could not finish looking for devices"** and **"Something went wrong while looking for devices"**.

**Notification:** finishing raises a device-search notification titled **"Device search complete"**, body **"Scan complete - found 3 on your network"**. No notification is raised on Windows.

Under the hood this is a ping sweep of the address range, overlapped with mDNS, then vendor and name resolution, then a port pass per device. On Android the sweep reports no per-host progress, so expect the **indeterminate spinner** there rather than a moving percentage.

## Device details

Reached by tapping a device. Five sections:

1. **Header** — avatar, name or **"Unknown device"**, the selectable IP, and a **Copy IP address** icon.
2. **Network information** — **IP address**, **MAC address**, **Vendor**, **Hostname**, **Device type**, **mDNS name**, **Gateway**. Only the fields actually known are shown, so a sparse row here is normal, not a bug.
3. **Open ports (n)** — appears only if ports were found.
4. **Actions** — **Full port scan**, **Quick scan** (**"Scanning..."** while running), **Ping**, **Wake on LAN**.
5. **Open ports** results — prompted by *"Tap "Quick scan" to check for common open ports on this device."*, empty as **"No open ports found on common services."**, rows carrying port number, service description, `TCP`/`UDP` and status, footer **"Found 2 open ports"**.

Copied fields confirm as **"{label} copied"**.

## Scan report and Previous scans

The history icon (**Previous scans**) sits in the app bar on desktop and in the results header on a phone.

**Previous scans** opens on a **SCAN ACTIVITY** summary — **Scans**, **Devices found**, **Latest scan**, and a "Recent devices per scan" sparkline — above a **Scan history** list. On a wide window it is a table with columns **NETWORK | STARTED | DURATION | DEVICES | STATUS**; on a phone each entry becomes meta chips instead. Empty state: **"No scans yet"** / *"No previous scans yet. Run a scan to see its report here."*

**Scan report** is one completed scan: a summary of **"Network 192.168.1.1"**, status **In progress** or **Completed**, a device count under **DEVICE/DEVICES**, and a **SCAN WINDOW** timeline of **Started**, **Ended** (or **"Still running"**) and **Duration**. Below, **Discovered devices** as **DEVICE | VENDOR | IP ADDRESS | MAC ADDRESS** on desktop.

## Check connection

Reached from **Check a website**. One field, *"Enter a website or device address"*, with a **Try a website** chip row below it — `google.com`, `youtube.com`, `apple.com`, `amazon.com`, `cloudflare.com`. Button **"Start check"**, flipping to **"Stop"** while running.

There is **no packet-count control on this screen** — **"Number of connection checks"** lives in Settings and defaults to 5. Budget a few seconds per run.

Results: **Checks sent:**, **Replies received:**, **Packet loss:**, **Total time:**, **Min:**, **Avg:**, **Max:**, **Std dev:**, with times as `12 ms` and unavailable values as `--`. Per-reply rows show sequence number, address and time. Empty reads **"Connection results will appear here"**.

This screen shells out to the system `ping`, which makes it the least predictable thing to film — see Recording gotchas.

## Find website addresses and Find device name

**Find website addresses**: field *"Enter a website name"*, button **"Find addresses"**. One row per result — the address itself, then **Address type:**, **Local network address: Yes/No**, **This device:** and **Group address:**. Tap copies, confirming **"Website address copied"**. Empty: *"No results yet. The addresses for this website will appear here."*

**Find device name**: field *"Enter a device address"*, button **"Find name"**, no suggestion chips. The answer is one large hostname line; tap copies as **"Device name copied"**. Empty: *"No name found yet. The device name will appear here."* Failures surface as **"We could not find a name for that address"** or **"That does not look like a valid device address"**.

Both are pure Dart lookups, so they are instant and need no permissions — the safest pair to film live. Type a **valid** hostname though: an unresolvable name on the forward lookup has no friendly error state.

## Find security gaps

Field *"Enter a website or device address"* and three radio modes:

- **Common services** (the default) — checks the well-known service set.
- **Choose a range** — two fields, *"First service number"* and *"Last service number"*, with presets **0-1024 (known)**, **0-100 (short)**, **0-10 (very short)**, **0-65535 (Full)**.
- **One service** — *"Enter a service number"*, with presets like **20 (FTP Data)** through **443 (HTTPS)**.

Button **"Check"**, disabled label **"Checking"**. Suggestion chips offer `192.168.1.1`, `google.com`, `youtube.com`, `apple.com`, `amazon.com`, `cloudflare.com`.

Result rows read **Finding: {description}**, protocol `TCP`/`UDP`, status, with the port number right-aligned. Footer: **"Security check complete: found 2 reachable services. Review anything you do not recognize."** — and when nothing is open, **"Security check complete: no reachable services found"**. Empty: *"Security check results will appear here. Reachable services may be worth reviewing."* Loading: **"Getting things ready..."**

Use **Common services** or the **0-10** range on camera. The full 65535 range is slow enough to stall a take.

## Server checker

Reach the screen with **Monitor server**. Adding is a floating **"Add server"** button opening a dialog with **Name**, **Host or URL** (*"example.com or 192.168.1.1"*), **Check type** (**ICMP**, **TCP**, **HTTP**, **HTTPS**), a **TCP port** for TCP, an optional **Expected page text (optional)** for HTTP, and a check interval of **Every 15 seconds**, **30**, **60** or **300**. Buttons **Cancel** / **Save and start** (or **Save changes**).

Each monitor card shows a status icon, name, `TYPE · host`, then **Reachable** or **Unreachable**, a service message and a latency in `ms` — or `—`. A stats line gives **Checks:**, **Outages:**, **Uptime:** (percentage, or `Uptime: —`), **Downtime:** and the interval, over an availability bar graph of recent points. Row tools: **Edit server**, **Stop monitoring**, **Start monitoring**, **Delete server**.

Service messages are plain: **"No ICMP reply"**, **"ICMP reply received"**, **"TCP port 443 is open"**, **"Expected page text was not found"**, **"HTTP 200"**.

With nothing configured it offers a **Quick Add** list — **Local Router**, Google, Cloudflare, GitHub — under *"Add these monitors to track network reliability:"*, confirming as **"{name} added"**. Prefer that empty-with-suggestions screen for a first look: it explains the feature by itself.

Monitors keep running in the background and raise a **"Server is unreachable"** notification when one goes down — the natural payoff shot for this tool.

## IP subnet calculator

Label **IP address / prefix** with hint *"192.168.1.10/24 or 2001:db8::1/64"*, subtitle *"Calculate IPv4 or IPv6 subnet details from an address and prefix."*, button **Calculate**. Nothing renders until you press it.

The result card is headed `{network}/{cidr}` and lists **IP version**, **Network address**, **Subnet mask**, **Broadcast address** (IPv4 only), **First address**, **Last address**, **Addresses in subnet**, each copyable with **"{label} copied"**.

Errors are inline and specific: *"Enter an IP address followed by a prefix, such as 192.168.1.10/24."*, **"The prefix must be a number."**, **"Enter a valid IPv4 or IPv6 address."**, **"IPv4 prefixes must be between 0 and 32."**, **"IPv6 prefixes must be between 0 and 128."**

**Pure Dart, offline, instant, no permissions — this is the single most reliable screen to film live.** If a take needs zero risk, use this one.

## Switch neighbors

Reached from **Find switch**. Fields **Switch address** (*192.168.1.1*) and **SNMP community** (pre-filled and masked), with filter chips literally labelled **CDP** and **LLDP**. Button **"Find neighbors"**, reading **"Asking the switch…"** while working and disabled if neither chip is selected. The explainer says it plainly: *"Queries the switch with SNMP for CDP and LLDP neighbor tables. This is the same data as show cdp/lldp neighbors."*

Results: a switch card (name, address, description line), then one row per neighbor showing hostname, protocol, **Management IP:**, **Switch port:**, **Remote interface:**, **VLAN**, platform and speed/duplex. Radar icon opens port scanning prefilled; long-press copies as **"Neighbor details copied"**.

Warnings are honest and worth showing: **"CDP table did not respond (common on non-Cisco gear)."**, **"Some LLDP details (VLAN or management IP) were missing."**, **"Interface names or speeds were not available."** Failure reads **"No CDP/LLDP neighbors were reported. SNMP may be denied, or discovery is disabled on this device."** or **"No SNMP reply from {host}. Check the address, community, and that SNMP is allowed."**

**Filming:** live SNMP needs a real managed switch, answers within four seconds, and a raw UDP socket a firewall or antivirus can block. Use the **Paste switch CLI output** mode instead — *"show cdp neighbors detail or show lldp neighbors detail"*, button **Read CLI output**, described as *"Use this when SNMP is not available"*. It parses pasted text with no network at all, so it demos anywhere.

This tool is for people with real network gear. Only include it if the video targets that audience; it will confuse a home-network edit.

## Wake a device

Reached from **Wake on LAN**. Five fields: **Name (optional)** (*"Office PC"*), **MAC address** (hint is the literal `AA:BB:CC:DD:EE:FF`), **Broadcast address** (hint `255.255.255.255`), **UDP port** (pre-filled `9`), **SecureON password (optional)**. Buttons **Send wake packet** (**"Sending…"** while busy) and **Save device**. Validation is friendly: *"Enter a MAC address like AA:BB:CC:DD:EE:FF"*.

The explainer sets expectations you should not oversell on camera: *"Sends a Wake-on-LAN magic packet on your local network. The computer must have WoL enabled in firmware and in the OS."* Success reads **"Wake packet sent to {mac} via {ip}:{port}"**; saving confirms **"Saved {label}"**. Saved devices list below with **Wake this device** and **Remove saved device** tools. Empty: *"No saved devices yet. Enter a MAC address and send a wake packet, or save a computer you use often."*

The broadcast address auto-fills from the Wi-Fi gateway, falling back to `255.255.255.255` — and that lookup returns nothing on desktop, so on a laptop expect to type it yourself. Nothing wakes unless the target machine is actually WoL-configured.

## Speed Test

Reached from the dashboard only — there is no navigation row.

**Start sequence.** Nothing runs automatically. A consent card sits above the buttons with a checkbox, **"I agree to the data policy"** and the subtitle **"Includes retention and publication of IP addresses"**. The **Start Test** button stays disabled until it is ticked and servers are found. The consent is not remembered, so re-entering the screen shows it unticked again.

**During.** A **Speed Over Time** graph (which reads *"Start the test to see speed graph"* before data), a live `12.4 Mbps` pill in the corner, and metric cards **Download** and **Upload** showing `--` until each phase completes, with **"Warming up..."** during the upload ramp. Only one line is drawn at a time — green for download, gold for upload. Always visible at the foot: **"Powered by Measurement Lab (M-Lab)"** and *"Tap for terms & privacy info"*.

**Result.** A hero card with a rating badge, the animated download figure, the caption **Mbps Download** and a gauge arc. Ratings: **Excellent** (200+), **Great** (100+), **Good** (50+), **Fair** (25+), **Slow** (10+), **Very Slow**. Then **Upload**, **Latency** (ms) and **Retrans** (%) — retransmission is a percentage, coloured under 1% and under 5%, shown as `--` when unavailable. A **"What you can do"** band lights up as capabilities are met: **Music** (5), **Video calls** (10), **HD streaming** (25), **Gaming** (50), **4K streaming** (100), **Fast uploads** (200). The button becomes **Test Again**.

**Server card.** **Test Server** shows the city or site; expanding it gives **"Server: {server}"**.

**Failure copy is apologetic, never technical**: **"Sorry, it looks like the Internet speed test is experiencing high demand. Please try again later."**, **"Network connection failed. Please check your internet connection and try again."**, **"No test servers available. Please check your connection."** If server discovery fails outright the screen becomes **"Speed Test Unavailable"** with a **Go Back** button.

**Timing.** Ten seconds down, ten seconds up, plus a warm-up and server discovery — **budget roughly 20 seconds minimum, and longer if a server fails over.** It needs real internet. Do not attempt this one offline. Tapping the chart reveals tooltips, so keep the cursor off it during a take.

## Onboarding, settings and support

**First run** shows three screens in order, then the dashboard:

1. *"Which language should Vernet use?"* — beta only, see below.
2. **Walkthrough** — four swipeable steps, **Discover Devices**, **Find Security Gaps**, **Test Internet Speed**, **DNS & Diagnostics**, each with its own line of copy. **Skip** is always visible; **Next** advances; **Get Started** ends it.
3. **Why location access?** — bullets **"Shows your Wi-Fi network name"**, **"Enables accurate network scanning on Android"**, **"Your location never leaves your device"**; buttons **Allow location access** and **Continue without it**. On platforms with no location step it reads **Ready to go** with **Get started**.

After the dashboard appears, a **What's New** dialog opens automatically once per version — a version chip, animated check-marked bullets, a link to **"This release on GitHub"**, closed by **Got it**.

**The Wi-Fi prompt is a modal bottom sheet, not a page.** It appears on Android and iOS only, when no Wi-Fi address is detected, reading **"Not connected to Wi-Fi"** / *"Network scanning works best on Wi-Fi. Connect to your local network to discover devices."* with **Open Wi-Fi Settings** and **Continue anyway**. It is never dismissed permanently, so it reappears on every cold start — plan around it or record past it.

**Settings**, in order: **Theme**, **Language** (beta only), **In-App Internet**, **Start of device search**, **End of device search**, **Wait time for a check**, **Number of connection checks**, **Search a different network**, **What's new**, **Support Vernet**, **Updates & beta**, **Rate Vernet**, **About**.

**Theme** offers exactly three: **Follow system**, **Dark**, **Light**, under the dialog title **"Choose app appearance"**. The app ships light and dark; the accent is the Material default, with red reserved for errors.

**Updates & beta** shows the version, a **Check for updates** button, a **Release channel** choice between Stable (*"Only versions that were promoted by hand"*) and Beta (*"Include the newest pre-release"*), per-platform instructions on **"How updates reach you"** — including a copyable `sudo snap refresh vernet --channel=beta` on Linux — and states honestly that **"Vernet cannot change any of that from inside the app."**

**Support Vernet** lists **Donate on Liberapay**, **Buy me a coffee on Ko-fi**, **Star Vernet on GitHub**, plus a store rating row.

---

## Recording gotchas

Things that will bite a live capture, all verified in the app:

- **Android can raise a system permission dialog in the middle of opening Find devices.** Network scanning asks for local-network access when the scan begins, and first-run onboarding asks for location. Both are OS dialogs, not app UI — decide deliberately whether they are in the story.
- **Ping and ICMP are the least reliable screens.** **Check connection** and ICMP-type monitors call the operating system's own `ping`, which behaves differently per platform and can need elevated privileges on some Linux setups. For a guaranteed result, use an **HTTP** or **TCP** server monitor instead of ICMP, and rehearse the ping screen before filming it.
- **SNMP needs real hardware.** Record **Switch neighbors** through **Paste switch CLI output**.
- **Ad banners appear on exactly four screens**: device scan, port scan, DNS and ping — and only in the Google Play build. Everything else, including Speed Test, is clean.
- **Layout differs by width, not only by device.** The dashboard header block is desktop-only; panels reflow side-by-side above roughly 700 px; the connection path goes horizontal at 480 px; the scan tables need 900 px to show as columns and become chips below it. Phone and desktop captures are genuinely different shots — do not assume one crops into the other.
- **The scan percentage will not move on Android.** The sweep reports no per-host progress there, so that platform shows an indeterminate spinner.
- **Speed Test is the slowest screen in the app** — around 20 seconds minimum, and it will not run offline.
- **Subnet calculator and both DNS screens are the safe ones.** Pure Dart, offline, instant, no permissions.

## Not in the stable build

Do not present these as shipped:

- The first-run **language chooser** (*"Which language should Vernet use?"*) and the **Settings > Language** row. Neither exists in stable — there is **no language control at all** in v1.6.4.
- The full **German translation**, and the translated navigation. In stable the menu row and the page it opens could disagree on five of the eleven entries — an old title-mapping bug that is fixed in 1.7.x. **Film and caption against the 1.7.x labels in this document**, which are the ones being shipped forward.
- **Rate Vernet** and in-app review prompts appear only in the Google Play build; **Updates & beta** is absent from the F-Droid build entirely.
