Release notes for **Linksys Now on FL-WRT 2.0** — the USP / TR-181 line of the web UI, versioned
`2.x`. Every build on this page requires FL-WRT 2.0 firmware; **none of them run on a 1.5-line
image.** Each version lists the specific paths it depends on, and which of those degrade gracefully.

> **This is not the 1.x page.** Notes for the 1.x UI, which runs on the 1.5-line firmware, are at
> [Linksys Now Release Notes](Linksys-Now-Release-Notes). The two lines are different apps against
> different firmware and are released independently. Do not read a version number from one page as if
> it applied to the other.

Notes start at **2.7.1**. For 2.0.0 – 2.7.0 the notes live in each version's release ticket
(search the repo for `📦 Release 2.x` with the `release-summary` label).

## Versions

Newest first. **Firmware** is the minimum the build runs on — each version's *What this version
requires from the firmware* table says which individual parts are hard and which degrade.

| Version | Date | UI Build | Firmware | Full notes |
|---|---|---|---|---|
| **[2.7.5](#v2.7.5)** | 2026/12/14 | [584](http://fw-qa-internal.lswf.net/private-gui-olympus/584/linksysnow.tgz) | FL-WRT 2.0 (`2.0.4.26112201`+; FLWRT 2.0.6 bundles it) | [#2106](https://github.com/linksys/PrivacyGUI/issues/2106) |
| **[2.7.4](#v2.7.4)** | 2026/11/24 | [582](http://fw-qa-internal.lswf.net/private-gui-olympus/582/linksysnow.tgz) | FL-WRT 2.0 (`2.0.4.26112201`+) | [#1917](https://github.com/linksys/PrivacyGUI/issues/1917) |
| **[2.7.3](#v2.7.3)** | 2026/10/30 | [572](http://fw-qa-internal.lswf.net/private-gui-olympus/572/linksysnow.tgz) | FL-WRT 2.0 (`2.0.3.x`) | [#1746](https://github.com/linksys/PrivacyGUI/issues/1746) |
| **[2.7.2](#v2.7.2)** | 2026/10/06 | [565](http://fw-qa-internal.lswf.net/private-gui-olympus/565/linksysnow.tgz) · [566](http://fw-qa-internal.lswf.net/private-gui-olympus/566/linksysnow.tgz) | FL-WRT 2.0 (`2.0.2.x`) | [#1657](https://github.com/linksys/PrivacyGUI/issues/1657) |
| **[2.7.1](#v2.7.1)** | 2026/09/18 | [561](http://fw-qa-internal.lswf.net/private-gui-olympus/561/linksysnow.tgz) · [562](http://fw-qa-internal.lswf.net/private-gui-olympus/562/linksysnow.tgz) | FL-WRT 2.0 (`2.0.1.x`) | [#1591](https://github.com/linksys/PrivacyGUI/issues/1591) |

<!-- ===========================================================================
     HOW TO ADD A VERSION — the page only stays readable if you do both steps.

     1. Add a row to the table above (newest first) with the version's
        `release-2.x` tag date, UI build links and firmware requirement. Link the
        version cell to its anchor: `| **[2.7.2](#v2.7.2)** | ... |`.

     1b. Give the new version an explicit anchor and KEEP IT OUTSIDE <details>:

            <a id="v2.7.2"></a>

            ## 2.7.2

         Outside is the whole point. An anchor inside a collapsed <details> scrolls
         the browser to hidden content -- some browsers auto-expand, Safari does not.
         Outside, the jump lands on the visible <summary>, which the reader clicks.
         Do not rely on GitHub's own heading anchor either: `## 2.7.1` becomes `#271`
         (dots stripped), which both collides across version schemes and changes if
         anyone edits the heading text.

     2. WRAP THE PREVIOUS VERSION'S SECTION IN <details>, like this:

            <details>
            <summary><b>2.7.1</b> — 2026/09/18 · builds 561 · 562</summary>

            ...the whole section, unchanged...

            </details>

        Only the newest version stays expanded. Skipping this is how the page
        turns into 2,000 lines: a 2.x release carries 40–112 issues, which is
        ~126–250 lines each, against ~16 for a 1.x release.

     Note the trade-off this format was chosen with (Austin, 2026-09-18): text
     inside a collapsed <details> is not found by Ctrl-F in every browser. If you
     are looking for an issue number across versions, search the milestone or the
     release tickets instead of this page.
     =========================================================================== -->

---

<a id="v2.7.5"></a>

## 2.7.5

### 2026/12/14

**Build Number:** [584](http://fw-qa-internal.lswf.net/private-gui-olympus/584/linksysnow.tgz) (`2.7.5.700584`; brotli pre-compressed only)
**Tag:** `release-2.7.5` (`3ced5eb1`)
**Testing FW Image:** FLWRT 2.0.6 bundles build 584 (linksys/feed_premium#99). The release bench ran on `2.0.5.26120404`.
**Release ticket:** [#2106](https://github.com/linksys/PrivacyGUI/issues/2106): full statistics, test report, bench results, firmware-support list and USP definition changes
**Milestone:** [2.7.5](https://github.com/linksys/PrivacyGUI/milestone/27): 42 issues. Those with 2.7.5 code are listed below; #2049 is QA's to verify, and #2011 was measured and fixed on the firmware side.

### What this version requires from the firmware

Everything 2.7.4 required still applies. New in 2.7.5:

| Feature | Requires | If the firmware does not serve it |
|---|---|---|
| Node lights: blink, Night Mode, the PnP Night Mode step | `Device.LEDs.LED.{i}` (first in 2.0.5-RC2, `2.0.5.26112922`) | **Graceful.** No light controls, no PnP step, no error. On images before `2.0.5.26121018` a router that has just been set up has no `Device.LEDs` until its first reboot. |
| Channel Finder | DataElements `Radio.*.ScanResult.*` and the channel scan Operate | Not gated. Under MLO a scan returns no new results before the fix of LinksysWRT#715. |
| Router temperature on the Device Information card | `Device.DeviceInfo.TemperatureStatus.TemperatureSensor.*` (the `cpu-top-thermal` row) | **Graceful.** No temperature shown. |
| Data used per device | `Device.Hosts.Host.*.WANStats.*` | Not gated. |
| An offline extender on Topology | `Device.Hosts.Host.*.X_LINKSYS_IsMeshNode` | Not gated. |
| Add nodes: scan, then pick | `Device.X_LINKSYS_BLEOnboarding.` (Scan, Start with `MACAddresses`, Stop) | Not gated. |
| Clearing a DHCP reservation name | linksys/feed_usp#101 | The router keeps the old name. |
| The router's own guest-SSID refusal | linksys/feed_usp#104 | The app's check before Save still refuses a clash it can see. |

<details>
<summary><b>All 2.7.5 issues</b>: features, fixes and internals</summary>

### New Features

[#1899](https://github.com/linksys/PrivacyGUI/issues/1899) - feat: Node lights: blink a node's light from its detail page

[#1900](https://github.com/linksys/PrivacyGUI/issues/1900) - feat: Node lights: Night Mode on the router, with custom hours

[#1901](https://github.com/linksys/PrivacyGUI/issues/1901) - feat: PnP: a Night Mode step, written before the Wi-Fi

[#2012](https://github.com/linksys/PrivacyGUI/issues/2012) - feat: Add nodes: Topology scans first, then adds only the nodes the user picks

[#2017](https://github.com/linksys/PrivacyGUI/issues/2017) - feat: Add nodes: entries on the Menu page and for a router-only network, none while the router updates

[#2022](https://github.com/linksys/PrivacyGUI/issues/2022) - feat: Add nodes: the 2.0 light guide, readable without colour

[#2067](https://github.com/linksys/PrivacyGUI/issues/2067) - feat: Add nodes: centred phases, a card per node to pick, and waiting motion

[#2077](https://github.com/linksys/PrivacyGUI/issues/2077) - feat: Add nodes: one word per stage, and no firmware state names on the screen

[#2075](https://github.com/linksys/PrivacyGUI/issues/2075) - feat: Add nodes: which node is being added, and which one is waiting to come online

[#1778](https://github.com/linksys/PrivacyGUI/issues/1778) - feat: Channel Finder: how busy each Wi-Fi channel is, from a page, a dashboard card, diagnostics and WiFi Advanced

[#1926](https://github.com/linksys/PrivacyGUI/issues/1926) - feat: Dashboard: the router's CPU temperature on the Device Information card, in °C or °F

[#1927](https://github.com/linksys/PrivacyGUI/issues/1927) - feat: Device Details: data used per device since the router started

[#1443](https://github.com/linksys/PrivacyGUI/issues/1443) - feat: Topology: an offline extender on FL-WRT 2.0

[#2058](https://github.com/linksys/PrivacyGUI/issues/2058) - feat: Wi-Fi Settings: a guest SSID equal to a main SSID is refused, as on LinksysWRT 1.0

[#1577](https://github.com/linksys/PrivacyGUI/issues/1577) - feat: Remote Assistance: the SSE heartbeat watchdog is on

### Bug Fixes

[#2096](https://github.com/linksys/PrivacyGUI/issues/2096) - fix: Instant Safety uses OpenDNS FamilyShield, not the standard OpenDNS servers

[#2060](https://github.com/linksys/PrivacyGUI/issues/2060) - fix: DHCP reservations: clearing a reservation name clears it on the router

[#1973](https://github.com/linksys/PrivacyGUI/issues/1973) - fix: Wi-Fi Advanced: the DFS switch reads and writes the 5 GHz radios only

[#1840](https://github.com/linksys/PrivacyGUI/issues/1840) - fix: Devices: a rename finds the device's Hosts rows by MAC

[#1839](https://github.com/linksys/PrivacyGUI/issues/1839) - fix: Devices: an extender's backhaul station is not listed as a client

[#1989](https://github.com/linksys/PrivacyGUI/issues/1989) - fix: Firmware: the OTA page no longer offers the version already running

[#1991](https://github.com/linksys/PrivacyGUI/issues/1991) - fix: Firewall: a save the router applied only in part reads the router back

[#2007](https://github.com/linksys/PrivacyGUI/issues/2007) - fix: Administration: a Factory Reset the router does not answer shows the reset screen

[#2009](https://github.com/linksys/PrivacyGUI/issues/2009) - fix: Internet Settings: after a WAN save the page shows the MTU written

[#1895](https://github.com/linksys/PrivacyGUI/issues/1895) - fix: Package widgets: every `cgi_call` is sent, and the local-URL check refuses `..` and other hosts

[#2071](https://github.com/linksys/PrivacyGUI/issues/2071) - fix: Add nodes: every way out of a running session asks the same question

[#2072](https://github.com/linksys/PrivacyGUI/issues/2072) - fix: Add nodes: the app knows its own session after a reload

[#2103](https://github.com/linksys/PrivacyGUI/issues/2103) - fix: MAC Filtering: the Add device dialog says the device will be blocked

[#2104](https://github.com/linksys/PrivacyGUI/issues/2104) - fix: Statistics and Network Diagnostics name a device the way Devices does

[#2049](https://github.com/linksys/PrivacyGUI/issues/2049) - fix: Remote Assistance: the USP v2 defects found in Guardian QA

[#1666](https://github.com/linksys/PrivacyGUI/issues/1666) - fix: Session: one gate decides what a 401 does, so the two checks that never fired now do

[#1887](https://github.com/linksys/PrivacyGUI/issues/1887) - fix: SSE: one holder's cleanup no longer cancels another's subscription

### Under the Hood

[#1898](https://github.com/linksys/PrivacyGUI/issues/1898) - feat: `Device.LEDs` definition and the shared LED read layer

[#1995](https://github.com/linksys/PrivacyGUI/issues/1995) / [#1996](https://github.com/linksys/PrivacyGUI/issues/1996) / [#1997](https://github.com/linksys/PrivacyGUI/issues/1997) - refactor: Firmware: one install module and one notifier run for OTA and a local file

[#1831](https://github.com/linksys/PrivacyGUI/issues/1831) - refactor: Timeouts reach providers as `ServiceError`

[#1832](https://github.com/linksys/PrivacyGUI/issues/1832) - docs: Every citation in the rule docs is checked by a test, and the constitution says what enforces each Article

[#1870](https://github.com/linksys/PrivacyGUI/issues/1870) - test: Goldens type into dialog fields by identifier

[#2033](https://github.com/linksys/PrivacyGUI/issues/2033) - chore: CI runs the layout gate and unit tests as matrices behind the required names

</details>

### Dependencies

| Package | Version | Previous |
|---|---|---|
| Flutter SDK | 3.47.2 | 3.47.2 |
| ui_kit_library / generative_ui | v3.6.10 | v3.6.10 |
| sliver_dashboard | ^2.7.0 | ^2.7.0 |
| usp-codegen | 0.19.0 | 0.19.0 |
| usp-client (WASM) | 0.17.0 | 0.16.0 |

---

<a id="v2.7.4"></a>

<details>
<summary><b>2.7.4</b> — 2026/11/24 · build 582</summary>

## 2.7.4

### 2026/11/24

**Build Number:** [582](http://fw-qa-internal.lswf.net/private-gui-olympus/582/linksysnow.tgz) (brotli pre-compressed only)
**Tag:** `release-2.7.4` (`0ecfb1c1`)
**Testing FW Image:** `2.0.4.26112201` or newer
**Release ticket:** [#1917](https://github.com/linksys/PrivacyGUI/issues/1917): full statistics, test report, firmware-support list and USP definition changes
**Milestone:** [2.7.4](https://github.com/linksys/PrivacyGUI/milestone/25): 49 issues. Those with 2.7.4 code are listed below; #1036, #1608, #1727 and #1856 were fixed or not reproduced on the firmware side, #1104 and #1432 were fixed in earlier releases and are re-verified by QA, and #1425 is a firmware issue (LinksysWRT#639).

### What this version requires from the firmware

Everything 2.7.3 required still applies. **The testing image must be `2.0.4.26112201` or newer.** 2.7.4 adds no capability gate: the new features read their paths directly, and all of them are present on `2.0.4.26111304` and `2.0.4.26112201`.

| Feature | Requires | If the firmware does not serve it |
|---|---|---|
| Manual firmware upload (192 KiB HTTP chunks, no WebSocket) | feed_uspapi#44 (`2.0.4.26111804` or newer) | **Chunks can fail with partial writes.** There is no WebSocket fallback any more. |
| Renaming the main Wi-Fi network while MLO is active | `2.0.4.26112201` (prplMesh 0444 / 0467) | On `2.0.4.26111304` the rename is answered with success and never applied; Wi-Fi Settings still says "saved", PnP reports the failure. |
| DDNS page | `Device.DynamicDNS.Client.*` / `Server.*` | Not gated. |
| Whole-network reboot / factory reset | `Device.WiFi.DataElements.Network.X_LINKSYS_RebootAll()` / `X_LINKSYS_FactoryResetAll()` | Not gated. |
| WAN VLAN tagging on every WAN type | `Device.Ethernet.VLANTermination.*` | Not gated. |
| Channel in use | `Device.WiFi.Radio.{i}.ChannelsInUse` | Not gated. |
| Channel utilization | DataElements `Radio.*.Utilization`, `Radio.*.BSS.*.BSSID` | **Graceful.** Shows "—". |
| Topology follows nodes joining and leaving | SSE object events on `Device.WiFi.DataElements.Network.Device.` | Not gated. |
| DHCP reservation names, DMZ host by MAC | `StaticAddress.*.X_LINKSYS_Name`, `Firewall.DMZ.*.X_LINKSYS_DestMACAddress` | Not gated. |

<details>
<summary><b>All 2.7.4 issues</b>: features, fixes and internals</summary>

### New Features

[#641](https://github.com/linksys/PrivacyGUI/issues/641) - feat: DDNS settings page on FL-WRT 2.0

[#1754](https://github.com/linksys/PrivacyGUI/issues/1754) - feat: Internet Settings: WAN VLAN tagging on every WAN type, a required VLAN ID and the priority

[#1698](https://github.com/linksys/PrivacyGUI/issues/1698) - feat: DHCP reservations: a name per reservation, and the router's refusal reasons by name

[#1775](https://github.com/linksys/PrivacyGUI/issues/1775) - feat: DMZ: the host by IP or by MAC, and the router's reason when it refuses a save

[#1777](https://github.com/linksys/PrivacyGUI/issues/1777) - feat: Reboot and factory-reset the whole network

[#1130](https://github.com/linksys/PrivacyGUI/issues/1130) - feat: Dashboard: the Firewall card shows what the internet can reach

[#1702](https://github.com/linksys/PrivacyGUI/issues/1702) - feat: Network Status card: WAN DNS servers, PPP type and the active gateway

[#1295](https://github.com/linksys/PrivacyGUI/issues/1295) - feat: WiFi Performance: channel utilization on the Channels tab

[#1782](https://github.com/linksys/PrivacyGUI/issues/1782) - feat: Wi-Fi: show the channel the radio is actually on

[#1312](https://github.com/linksys/PrivacyGUI/issues/1312) - feat: Dashboard card, preset and mascot text in the user's language

[#1755](https://github.com/linksys/PrivacyGUI/issues/1755) - feat: Instant Privacy: a hardware privacy switch change shows without a reload

[#1737](https://github.com/linksys/PrivacyGUI/issues/1737) - feat: MAC add dialog accepts a MAC typed without separators

[#1751](https://github.com/linksys/PrivacyGUI/issues/1751) - feat: Renaming: the backhaul card names a renamed parent; the controller falls back to its host name

[#1874](https://github.com/linksys/PrivacyGUI/issues/1874) - feat: Manual firmware upload in 192 KiB chunks over HTTP; the WebSocket path is removed

### Bug Fixes

[#1720](https://github.com/linksys/PrivacyGUI/issues/1720) - fix: Quick Setup keeps the password when only the WPA mode changes

[#1736](https://github.com/linksys/PrivacyGUI/issues/1736) - fix: Instant Privacy manual add keeps focus while typing

[#1829](https://github.com/linksys/PrivacyGUI/issues/1829) - fix: Port Forwarding, DHCP Reservation and IPv6 Port Service: address fields keep taking input after an error

[#1433](https://github.com/linksys/PrivacyGUI/issues/1433) - fix: One unsaved-changes prompt when a page opens an editable sub-page

[#1711](https://github.com/linksys/PrivacyGUI/issues/1711) - fix: Internet Settings: a save that fails partway shows what the router holds

[#1072](https://github.com/linksys/PrivacyGUI/issues/1072) - fix: PPPoE without VLAN no longer writes VLAN ID 0

[#1729](https://github.com/linksys/PrivacyGUI/issues/1729) - fix: Local Network: the DHCP pool is kept after a subnet mask change

[#1722](https://github.com/linksys/PrivacyGUI/issues/1722) - fix: Node detail shows the router's LAN addresses

[#1828](https://github.com/linksys/PrivacyGUI/issues/1828) - fix: Topology follows a mesh node joining or leaving

[#1838](https://github.com/linksys/PrivacyGUI/issues/1838) - fix: Devices: a 0.0.0.0 address reads as no IPv4

[#1811](https://github.com/linksys/PrivacyGUI/issues/1811) - fix: Wi-Fi Advanced: clearer Client Steering and Node Steering descriptions

[#1911](https://github.com/linksys/PrivacyGUI/issues/1911) - fix: WiFi Performance: 2.4 GHz channel utilization no longer reads unknown

[#1912](https://github.com/linksys/PrivacyGUI/issues/1912) - fix: Dashboard: the Firewall card updates right after a DMZ save

[#1841](https://github.com/linksys/PrivacyGUI/issues/1841) - fix: PnP: the step bar is announced by screen readers again

[#1844](https://github.com/linksys/PrivacyGUI/issues/1844) - fix: Dashboard: the connection banner is announced by screen readers

### Under the Hood

[#1511](https://github.com/linksys/PrivacyGUI/issues/1511) - refactor: PnP re-architected: one ShellRoute, steps as routes, Save before Your Network

[#1787](https://github.com/linksys/PrivacyGUI/issues/1787) - chore: usp-client 0.16.0

[#1414](https://github.com/linksys/PrivacyGUI/issues/1414) - chore: pubspec.lock committed and enforced

[#1753](https://github.com/linksys/PrivacyGUI/issues/1753) - chore: ui_kit v3.5.0 → v3.6.10

[#1836](https://github.com/linksys/PrivacyGUI/issues/1836) - refactor: USP test console deleted; no view or model imports a service, with no allowlist

[#1833](https://github.com/linksys/PrivacyGUI/issues/1833) - refactor: generated codegen types only in services, with a guard test

[#1837](https://github.com/linksys/PrivacyGUI/issues/1837) - refactor: package widgets: the data layer split into a service, a cache and a live notifier

[#1311](https://github.com/linksys/PrivacyGUI/issues/1311) - refactor: dashboard widget specs split by reason to change

[#1324](https://github.com/linksys/PrivacyGUI/issues/1324) - refactor: Statistics legends use the kit's chart legend

</details>

### Dependencies

| Package | Version | Previous |
|---|---|---|
| Flutter SDK | 3.47.2 | 3.47.2 |
| ui_kit_library / generative_ui | v3.6.10 | v3.5.0 |
| sliver_dashboard | ^2.7.0 | ^2.7.0 |
| usp-codegen | 0.19.0 | 0.19.0 |
| usp-client (WASM) | 0.16.0 | 0.13.0 |

</details>

---

<a id="v2.7.3"></a>

<details>
<summary><b>2.7.3</b> — 2026/10/30 · build 572</summary>

## 2.7.3

### 2026/10/30

**Build Number:** [572](http://fw-qa-internal.lswf.net/private-gui-olympus/572/linksysnow.tgz) (brotli pre-compressed only)
**Tag:** `release-2.7.3` (`05bdf92a`)
**Testing FW Image:** 2.0.4-RC2 — [FW_Pinnacle2.0_v2.0.4.26103108_release.img](https://fw-qa-internal.lswf.net/fw.linksyswrt.build.fw.pipeline/736/FW_Pinnacle2.0_v2.0.4.26103108_release.img) · [FW_Pinnacle2.0v2_v2.0.4.26103108_release.img](https://fw-qa-internal.lswf.net/fw.linksyswrt.build.fw.pipeline/734/FW_Pinnacle2.0v2_v2.0.4.26103108_release.img) (signed and production variants in [linksys/FWDEV#223](https://github.com/linksys/FWDEV/issues/223)); it bundles this build, 572
**Release ticket:** [#1746](https://github.com/linksys/PrivacyGUI/issues/1746): full statistics, test report, firmware-support list and USP definition changes
**Milestone:** [2.7.3](https://github.com/linksys/PrivacyGUI/milestone/21): 40 issues. 37 are listed below. The other three have no 2.7.3 code: #972 and #1562 were fixed in firmware, and #1426 could not be reproduced and is waiting for QA to re-test; see the release ticket.

> **One build this time.** 572 is built with `Compress=true`: the large static assets are brotli
> `-q11`'d and the originals **deleted**. The firmware now serves the pre-compressed assets, so
> unlike 2.7.2 there is no uncompressed build. On an image without the matching lighttpd rewrite
> rules, every compressed asset 404s and the page comes up blank.

### What this version requires from the firmware

Everything 2.7.2 required still applies. 2.7.3 reads much more of the firmware's own contract, and
**four pages are not gated**: on firmware without these paths the page fails to load instead of
hiding a switch.

| Feature | Requires | If the firmware does not serve it |
|---|---|---|
| Administration (UPnP, SIP ALG) | `Device.UPnP.Device.Enable` / `UPnPIGD`, `Device.Firewall.ConnectionTracking.SIP.Enable` | **The page fails to load.** |
| Wi-Fi Advanced (steering) | `Device.X_LINKSYS_Mesh.ClientSteeringEnabled` / `NodeSteeringEnabled` | **The tab fails to load**, DFS included. |
| Firewall | linksys/FWDEV#204's rule names | **The page fails to load** if no rule name matches. One missing rule locks only its switch. |
| Internet Settings, PnP ISP step | WAN `LowerLayers`, PPP `LCPEcho` / `LCPEchoRetry` | **The page fails to load.** |
| MLO switch | `Device.X_LINKSYS_Mesh.MLOEnabled` / `MLOStatus` | **Gated.** No MLO card. |
| NAT / Dynamic routing | `Device.Routing.RIP.Enable` | **Gated.** No radio; static routes still work. |
| Add nodes over BLE | `Device.X_LINKSYS_BLEOnboarding.*` | **Gated.** No "Add nodes" in the topology or PnP. |
| Auto-IPoE | `Device.X_LINKSYS_AutoIPoE.*` | **Gated.** No IPoE option. Only on product profiles that enable it. |
| Management over Wi-Fi | Firewall rule `RULE_MGMT_WIFI_ACCESS` | That switch is hidden. |
| Node reboot / factory reset | `X_LINKSYS_Reboot()` / `X_LINKSYS_FactoryReset()`, `X_LINKSYS_SupportedOperations` | An agent that does not list the operation has no button. |
| Device names and merge | `Hosts.Host.{i}.X_LINKSYS_*`, `X_LINKSYS_DetectedName` | **Graceful.** Names fall back to the hostname; a client on two interfaces shows twice. |

Gated features are decided once at login and are hidden in Remote Assistance. Every read is also
stricter: a table row that lacks one of its required fields now fails the read, where 2.7.2 read a
default.

<details>
<summary><b>All 2.7.3 issues</b>: features, fixes and internals</summary>

### New Features

[#1688](https://github.com/linksys/PrivacyGUI/issues/1688) - feat: Topology: the mesh is built from the firmware's DataElements, and wired clients sit under their node

[#879](https://github.com/linksys/PrivacyGUI/issues/879) - feat: Topology: add nodes over Bluetooth from the controller's node menu

[#1734](https://github.com/linksys/PrivacyGUI/issues/1734) - feat: PnP: add nodes from the Your Network step

[#1738](https://github.com/linksys/PrivacyGUI/issues/1738) - feat: Add nodes: several nodes in one session, each with its own status

[#876](https://github.com/linksys/PrivacyGUI/issues/876) - feat: Topology: reboot or factory-reset one mesh node

[#1693](https://github.com/linksys/PrivacyGUI/issues/1693) - feat: Devices: manufacturer, model, OS and type come from the firmware

[#1691](https://github.com/linksys/PrivacyGUI/issues/1691) - feat: Devices: name a client or the router, with location and type

[#1686](https://github.com/linksys/PrivacyGUI/issues/1686) - feat: Devices: band, rates and connected node for extender and MLO clients

[#1660](https://github.com/linksys/PrivacyGUI/issues/1660) - feat: Administration: UPnP switch

[#1694](https://github.com/linksys/PrivacyGUI/issues/1694) - feat: Administration: SIP ALG switch

[#1696](https://github.com/linksys/PrivacyGUI/issues/1696) - feat: Administration: management over Wi-Fi switch

[#1661](https://github.com/linksys/PrivacyGUI/issues/1661) - feat: Wi-Fi Advanced: Client Steering and Node Steering switches

[#1692](https://github.com/linksys/PrivacyGUI/issues/1692) - feat: Wi-Fi Advanced: MLO switch

[#1100](https://github.com/linksys/PrivacyGUI/issues/1100) - feat: Static Routing: NAT / Dynamic routing switch, 20-route limit and 1.0's route checks

[#1597](https://github.com/linksys/PrivacyGUI/issues/1597) - feat: Internet Settings: switch between every WAN type

[#762](https://github.com/linksys/PrivacyGUI/issues/762) - feat: Internet Settings: bridge mode works on FL-WRT 2.0

[#839](https://github.com/linksys/PrivacyGUI/issues/839) - feat: Internet Settings: PPTP with 1.0's fields and checks

[#840](https://github.com/linksys/PrivacyGUI/issues/840) - feat: Internet Settings: L2TP with 1.0's fields and checks

Auto-IPoE ([#1664](https://github.com/linksys/PrivacyGUI/pull/1664)) - feat: Internet Settings and PnP: Auto-IPoE, on routers whose firmware offers it

### Bug Fixes

[#1611](https://github.com/linksys/PrivacyGUI/issues/1611) - fix: Firewall: the eight switches work on FL-WRT 2.0

[#1080](https://github.com/linksys/PrivacyGUI/issues/1080) - fix: Port Range Forwarding and Triggering match Linksys Now 1.x

[#1687](https://github.com/linksys/PrivacyGUI/issues/1687) - fix: IPv6 Port Service: rule limits and errors match the firmware

[#1499](https://github.com/linksys/PrivacyGUI/issues/1499) - fix: Wi-Fi Settings: no false "Something went wrong" after changing the Wi-Fi name

[#1460](https://github.com/linksys/PrivacyGUI/issues/1460) - fix: Remote Assistance: Wi-Fi Settings no longer reports a successful save as failed

[#1510](https://github.com/linksys/PrivacyGUI/issues/1510) - fix: Internet Settings: switching to bridge mode no longer fails

[#1098](https://github.com/linksys/PrivacyGUI/issues/1098) - fix: PnP: "Try again" works on the "Couldn't establish a connection" page

[#1151](https://github.com/linksys/PrivacyGUI/issues/1151) - fix: Manual Tools: Traceroute no longer times out

[#1719](https://github.com/linksys/PrivacyGUI/issues/1719) - fix: Devices: a client on Wi-Fi and Ethernet is listed once

[#1665](https://github.com/linksys/PrivacyGUI/issues/1665) - fix: Device Information card shows the router's MAC, not "GATEWAY"

[#1735](https://github.com/linksys/PrivacyGUI/issues/1735) - fix: Instant Privacy can be turned on with no client online

[#1046](https://github.com/linksys/PrivacyGUI/issues/1046) - fix: Wi-Fi Settings: Guest Wi-Fi shows its security options

[#1453](https://github.com/linksys/PrivacyGUI/issues/1453) - fix: Dashboard: a card's detail button closes the card before opening the page

[#1121](https://github.com/linksys/PrivacyGUI/issues/1121) - fix: PDF report: a node's client count counts online clients only

[#1212](https://github.com/linksys/PrivacyGUI/issues/1212) - fix: A lost connection is reported as a network error, not "invalid input"

[#1315](https://github.com/linksys/PrivacyGUI/issues/1315) - fix: Screen readers announce controls in the user's language

### Under the Hood

[#1654](https://github.com/linksys/PrivacyGUI/issues/1654) - refactor: usp-codegen 0.19.0: every table is read as a list, and every row is picked by what identifies it

[#1681](https://github.com/linksys/PrivacyGUI/issues/1681) - refactor: No view or model reaches a service directly, and a test keeps it so

[#905](https://github.com/linksys/PrivacyGUI/issues/905) - test: Screenshot coverage for spinners, snackbars and dialogs

</details>

### Dependencies

| Package | Version | Previous |
|---|---|---|
| Flutter SDK | 3.47.2 | 3.47.2 |
| ui_kit_library / generative_ui | v3.5.0 | v3.5.0 |
| sliver_dashboard | ^2.7.0 | ^2.7.0 |
| usp-codegen | 0.19.0 | 0.17.0 |
| usp-client (WASM) | 0.13.0 | 0.13.0 |

All of `lib/generated/` is regenerated by usp-codegen 0.19.0 from `usp_framework` `main`. One
definition (PPTP / L2TP's tunnel interface) is taken from `usp_framework#105` before it merges; see
[#1746](https://github.com/linksys/PrivacyGUI/issues/1746) for the per-file
breakdown and the recheck.

</details>

---

<a id="v2.7.2"></a>

<details>
<summary><b>2.7.2</b> — 2026/10/06 · builds 565 · 566</summary>

## 2.7.2

### 2026/10/06

**Build Number:** [565](http://fw-qa-internal.lswf.net/private-gui-olympus/565/linksysnow.tgz) · [566](http://fw-qa-internal.lswf.net/private-gui-olympus/566/linksysnow.tgz) (brotli pre-compressed)
**Tag:** `release-2.7.2` (`1dc3c510`)
**Testing FW Image:** TBD
**Release ticket:** [#1657](https://github.com/linksys/PrivacyGUI/issues/1657): full statistics, test report, firmware-support list and USP definition changes
**Milestone:** [2.7.2](https://github.com/linksys/PrivacyGUI/milestone/19): 57 issues. 33 are listed below as this version's work and 14 as carried for QA re-verification. The other 10 are screenshot-baseline bookkeeping (8) and two tickets closed with no 2.7.2 change (#1051, #1317); see the release ticket.

> **Which build do I flash?** 565 and 566 are the same tree. **566** is built with `Compress=true`:
> the large static assets are brotli `-q11`'d and the originals **deleted**, so it only runs on
> firmware carrying the matching lighttpd rewrite rules; without them every compressed asset 404s
> and the page comes up blank. **565** is the uncompressed artifact and has no such requirement. If
> you are unsure what the image serves, take 565.

### What this version requires from the firmware

Everything 2.7.1 required still applies. 2.7.2 adds two firmware features of its own:

| Feature | Requires | If the firmware does not serve it |
|---|---|---|
| MAC filtering (Instant Privacy + MAC Filtering) | `Device.WiFi.DataElements.Network.X_LINKSYS_MACFilterMode` / `X_LINKSYS_MACFilterList`, `X_LINKSYS_SetMACFilter()` | **Gated.** Checked once at login. Without it, there is no MAC Filtering tab, and Instant Privacy shows a load error and cannot save. The old per-AP path is no longer used (FL-WRT 2.0 refuses it). |
| Time zone | `Device.Time.X_LINKSYS_TimeZones.*`, `X_LINKSYS_TimeZoneID`, `X_LINKSYS_AutoAdjustForDST`, `X_LINKSYS_SetTimeSettings()` | **Graceful for reads.** The page falls back to its built-in zone table. **Saving a zone needs `SetTimeSettings()`.** |

Remote Assistance's new features also need Guardian's USP v2 read APIs. A Guardian without
`/usp/health` falls back to the previous reachability check.

<details>
<summary><b>All 2.7.2 issues</b>: features, fixes, internals, and the QA re-verification list</summary>

### New Features

[#1575](https://github.com/linksys/PrivacyGUI/issues/1575) - feat: Remote Assistance moves onto Guardian's USP read APIs (epic)

[#1580](https://github.com/linksys/PrivacyGUI/issues/1580) - feat: Remote Assistance: a notification history timeline for the session

[#1576](https://github.com/linksys/PrivacyGUI/issues/1576) - feat: Remote Assistance: the reachability check uses Guardian's real health endpoint

[#1578](https://github.com/linksys/PrivacyGUI/issues/1578) - feat: Remote Assistance: a diagnostic whose result push was lost is recovered

[#1577](https://github.com/linksys/PrivacyGUI/issues/1577) - feat: Remote Assistance: the session tells "device offline" from "connection dropped"

[#1626](https://github.com/linksys/PrivacyGUI/issues/1626) - feat: Remote Assistance: Internet Settings is view-only

[#1627](https://github.com/linksys/PrivacyGUI/issues/1627) - feat: Remote Assistance: an expired session ends cleanly instead of asking for the router password

[#1636](https://github.com/linksys/PrivacyGUI/issues/1636) - feat: MAC Filtering Wi-Fi tab (Deny), sharing one firmware filter with Instant Privacy (Allow)

[#1635](https://github.com/linksys/PrivacyGUI/issues/1635) - feat: Features the firmware does not support are hidden, decided once at login

[#1609](https://github.com/linksys/PrivacyGUI/issues/1609) - feat: Time zone uses the firmware's own zone list and save command; the clock is right under DST

### Bug Fixes

[#1000](https://github.com/linksys/PrivacyGUI/issues/1000) - fix: PnP: the Guest Wi-Fi page no longer shows twice after renaming Wi-Fi

[#1490](https://github.com/linksys/PrivacyGUI/issues/1490) - fix: PnP: the Wi-Fi password matches what was set in the flow

[#1491](https://github.com/linksys/PrivacyGUI/issues/1491) - fix: PnP: saving the Guest Wi-Fi page again no longer changes the password

[#1141](https://github.com/linksys/PrivacyGUI/issues/1141) - fix: Topology: clicking the master node opens the router, not a client

[#1630](https://github.com/linksys/PrivacyGUI/issues/1630) - fix: Topology: on a phone, devices are listed with Devices on

[#1441](https://github.com/linksys/PrivacyGUI/issues/1441) - fix: Topology: a node's parent is never guessed, and a loop in the reported mesh no longer hangs the page

[#1442](https://github.com/linksys/PrivacyGUI/issues/1442) - fix: Topology: the backhaul rate says it is not your internet speed

[#1464](https://github.com/linksys/PrivacyGUI/issues/1464) - fix: Topology: a wired backhaul with no reported link type is no longer drawn as Wi-Fi

[#1159](https://github.com/linksys/PrivacyGUI/issues/1159) - fix: Devices: Clear no longer brings offline devices into the online list

[#1543](https://github.com/linksys/PrivacyGUI/issues/1543) - fix: Port Forwarding dialogs: Add/Save reflects the fields as typed

[#1623](https://github.com/linksys/PrivacyGUI/issues/1623) - fix: Remote Assistance no longer hangs on the splash screen (the page reloaded itself on every load)

[#1579](https://github.com/linksys/PrivacyGUI/issues/1579) - fix: A diagnostic that succeeded with no output is shown as succeeded, not "Unknown"

[#1533](https://github.com/linksys/PrivacyGUI/issues/1533) - fix: A command the router refuses is reported as failed, not as success

[#1531](https://github.com/linksys/PrivacyGUI/issues/1531) - fix: Mascot: announcements are no longer lost, wrong, or impossible for 4 of 9 triggers

[#1641](https://github.com/linksys/PrivacyGUI/issues/1641) - fix: Login no longer throws an internal error while redirecting

### Under the Hood

[#1614](https://github.com/linksys/PrivacyGUI/issues/1614) - chore: ui_kit v3.5.0: the topology becomes a general graph widget, with search, pan and zoom

[#1587](https://github.com/linksys/PrivacyGUI/issues/1587) - refactor: Live updates refresh the shared data, not the form being edited; conflicts are caught at Save

[#1615](https://github.com/linksys/PrivacyGUI/issues/1615) - fix: Live updates actually re-read the data (six data sources fixed)

[#1631](https://github.com/linksys/PrivacyGUI/issues/1631) - fix: The device list can no longer be overwritten by an older read

[#1620](https://github.com/linksys/PrivacyGUI/issues/1620) - fix: One definition of "internet online" for the dashboard and the page banner

[#1622](https://github.com/linksys/PrivacyGUI/issues/1622) - refactor: One way to protect a page with unsaved changes

[#1621](https://github.com/linksys/PrivacyGUI/issues/1621) - chore: Nine unused firmware-update members deleted

[#1602](https://github.com/linksys/PrivacyGUI/issues/1602) - fix: PnP completion and diagnostics screens fit narrow widths in every language

### Carried for QA re-verification

Fixed in earlier releases. Listed in 2.7.2 so QA re-tests them on this build; no 2.7.2 code
changes them.

[#970](https://github.com/linksys/PrivacyGUI/issues/970) · [#1008](https://github.com/linksys/PrivacyGUI/issues/1008) · [#1010](https://github.com/linksys/PrivacyGUI/issues/1010) · [#1032](https://github.com/linksys/PrivacyGUI/issues/1032) · [#1035](https://github.com/linksys/PrivacyGUI/issues/1035) · [#1059](https://github.com/linksys/PrivacyGUI/issues/1059) · [#1081](https://github.com/linksys/PrivacyGUI/issues/1081) · [#1143](https://github.com/linksys/PrivacyGUI/issues/1143) · [#1145](https://github.com/linksys/PrivacyGUI/issues/1145) · [#1148](https://github.com/linksys/PrivacyGUI/issues/1148) · [#1157](https://github.com/linksys/PrivacyGUI/issues/1157) · [#1158](https://github.com/linksys/PrivacyGUI/issues/1158) · [#1427](https://github.com/linksys/PrivacyGUI/issues/1427) · [#1431](https://github.com/linksys/PrivacyGUI/issues/1431)

</details>

### Dependencies

| Package | Version | Previous |
|---|---|---|
| Flutter SDK | 3.47.2 | 3.47.2 |
| ui_kit_library / generative_ui | v3.5.0 | v3.3.2 |
| sliver_dashboard | ^2.7.0 | ^2.7.0 |
| usp-codegen | 0.17.0 | 0.16.0 |
| usp-client (WASM) | 0.13.0 | 0.12.0 |

Upstream USP definition PRs consumed: `usp_framework#70`, `#71`, `#75`. Four new generated
definitions (network MAC filter and its operation, the time zone catalogue, the time-settings
operation); see [#1657](https://github.com/linksys/PrivacyGUI/issues/1657)
for the per-file breakdown.

</details>

---

<a id="v2.7.1"></a>

<details>
<summary><b>2.7.1</b> — 2026/09/18 · builds 561 · 562</summary>

## 2.7.1

### 2026/09/18

**Build Number:** [561](http://fw-qa-internal.lswf.net/private-gui-olympus/561/linksysnow.tgz) · [562](http://fw-qa-internal.lswf.net/private-gui-olympus/562/linksysnow.tgz) (brotli pre-compressed)
**Tag:** `release-2.7.1` (`39363c98`)
**Testing FW Image:** 2.0.2-RC1 — [FW_Pinnacle2.0_v2.0.2.26091900_release.img](https://fw-qa-internal.lswf.net/fw.linksyswrt.build.fw.pipeline/622/FW_Pinnacle2.0_v2.0.2.26091900_release.img) · [FW_Pinnacle2.0v2_v2.0.2.26091900_release.img](https://fw-qa-internal.lswf.net/fw.linksyswrt.build.fw.pipeline/620/FW_Pinnacle2.0v2_v2.0.2.26091900_release.img) (signed and production variants in the [source comment](https://github.com/linksys/LinksysWRT/issues/543#issuecomment-5740725184))
**Release ticket:** [#1591](https://github.com/linksys/PrivacyGUI/issues/1591) — full statistics,
test report, firmware-support list and USP definition changes
**Milestone:** [2.7.1](https://github.com/linksys/PrivacyGUI/milestone/18) — 41 issues

> **Which build do I flash?** 561 and 562 are the same tree. **562** is built with `Compress=true`:
> the large static assets are brotli `-q11`'d and the originals **deleted**, so it only runs on
> firmware carrying the matching lighttpd rewrite rules — without them every compressed asset 404s
> and the page comes up blank. **561** is the uncompressed artifact and has no such requirement. A
> lighttpd config tolerant of both was measured to be impossible, so this is a build-side choice: if
> you are unsure what the image serves, take 561.

### What this version requires from the firmware

Three changes altered what the app *requires* from the data model, not merely what it prefers:

| Feature | Requires | If the firmware does not serve it |
|---|---|---|
| Firmware auto-update | `Device.X_LINKSYS_Sysevent.fwup_*`, `Device.X_LINKSYS_UCI.linksys.fwup.*` | **Hard.** The OTA flow, progress UI, auto-update toggle, dashboard banner and PnP first-connection update have no data source. |
| Mesh / topology | `Device.WiFi.DataElements.*` (post-`usp_framework#57` shape) | **Hard.** Wrong shape on an image carrying the TR-181 2.20 replacements instead. |
| Remote Assistance | `Device.LocalAgent.EndpointID` | **Hard.** Replaces a `Hosts.Host` leaf FL-WRT 2.0 removed. |
| MTU Auto/Manual | `…X_LINKSYS_MTUMode` | Graceful — the toggle hides itself. |
| Remote Assistance MAC | `Device.DeviceInfo.X_LINKSYS_BaseMACAddress` | Graceful — RA reports itself unavailable. |

"Hard" and "Graceful" are read off the generated models: an `optional` leaf is absent-tolerant, a
required one makes the whole read fail. Verified on M60TB-EU `2.0.1.x`.

<details>
<summary><b>All 41 issues in this release</b> — features, enhancements, fixes, internals</summary>

### New Features

[#1547](https://github.com/linksys/PrivacyGUI/issues/1547) - feat: Firmware auto-update — the router checks, downloads and installs its own firmware (epic)

[#1549](https://github.com/linksys/PrivacyGUI/issues/1549) - feat: Firmware update splits into two entry points — router-side OTA and manual upload

[#1550](https://github.com/linksys/PrivacyGUI/issues/1550) - feat: Check for Updates asks the router instead of the cloud OTA API

[#1551](https://github.com/linksys/PrivacyGUI/issues/1551) - feat: Real OTA progress, a router-side install trigger, and recognition of updates the user did not start

[#1552](https://github.com/linksys/PrivacyGUI/issues/1552) - feat: Auto-update toggle, plus a dashboard banner when an update is waiting

[#1553](https://github.com/linksys/PrivacyGUI/issues/1553) - feat: PnP first-connection firmware auto-update — a new router updates during setup

[#1572](https://github.com/linksys/PrivacyGUI/issues/1572) - feat: A failed firmware check or install says why — the router's error code and trigger source become a localized message

[#1548](https://github.com/linksys/PrivacyGUI/issues/1548) - feat: OTA instance model and `fwup_state` status mapping

[#757](https://github.com/linksys/PrivacyGUI/issues/757) - feat: Internet Settings gains an MTU Auto/Manual toggle, backed by `X_LINKSYS_MTUMode`

[#1573](https://github.com/linksys/PrivacyGUI/issues/1573) - feat: The exported log and the in-app version line carry the source revision they were built from

### Enhancements

[#1081](https://github.com/linksys/PrivacyGUI/issues/1081) - enhancement: Port Forwarding field names match Linksys Now 1.x, and moved from in-field hints to labels

[#1224](https://github.com/linksys/PrivacyGUI/issues/1224) - enhancement: Dialog submit actions are primary buttons instead of looking identical to Cancel (15 sites)

[#1537](https://github.com/linksys/PrivacyGUI/issues/1537) - enhancement: Numeric range inputs show the number pad on a phone

[#1542](https://github.com/linksys/PrivacyGUI/issues/1542) - enhancement: Toggles show a real busy indicator instead of a dimmed track, which also meant "unavailable"

### Bug Fixes

[#970](https://github.com/linksys/PrivacyGUI/issues/970) - fix: Dashboard dialog showed a blank page, or closed, when a field took and lost focus

[#1032](https://github.com/linksys/PrivacyGUI/issues/1032) - fix: The navigation bar disappeared after editing the dashboard style

[#1059](https://github.com/linksys/PrivacyGUI/issues/1059) - fix: Instant Privacy — Add device manually accepted no text

[#1070](https://github.com/linksys/PrivacyGUI/issues/1070) - fix: Dashboard DHCP allowed a reservation with a duplicate address

[#1488](https://github.com/linksys/PrivacyGUI/issues/1488) - fix: Statistics — four legend rows overflowed on the Devices and System tabs

[#1492](https://github.com/linksys/PrivacyGUI/issues/1492) - fix: The Remote Support dashboard preset was selectable in local builds

[#1509](https://github.com/linksys/PrivacyGUI/issues/1509) - fix: Dashboard — the mascot never seeded its previous state, so the first update per domain could not fire

[#1555](https://github.com/linksys/PrivacyGUI/issues/1555) - fix: Topology — every mesh read failed on FL-WRT 2.0 because the DataElements definitions predated `usp_framework#57`

[#1582](https://github.com/linksys/PrivacyGUI/issues/1582) - fix: Remote Assistance — the support page's row was permanently un-tappable on FL-WRT 2.0; its device-UUID source had been removed

[#1322](https://github.com/linksys/PrivacyGUI/issues/1322) - fix: Remote Assistance — activating a session killed every USP read until the page was refreshed

[#1323](https://github.com/linksys/PrivacyGUI/issues/1323) - fix: Remote Assistance — the recovery flow was local-mode only: logout affordance, redirect loop, and a probe that could force logout

[#1357](https://github.com/linksys/PrivacyGUI/issues/1357) - fix: Remote Assistance — entering via `?session=` disagreed with the registered client about which mode was active

[#1529](https://github.com/linksys/PrivacyGUI/issues/1529) - fix: Remote Assistance — the "Session Ended" screen was hardcoded English in 25 locales

[#1592](https://github.com/linksys/PrivacyGUI/issues/1592) - fix: The router-identity read fetched the base MAC twice, and its test stub misrouted the device-info read

### Under the Hood

[#1474](https://github.com/linksys/PrivacyGUI/issues/1474) - refactor: The local and remote code paths now run behind five mode-strategy contracts instead of scattered mode checks (epic — [#1493](https://github.com/linksys/PrivacyGUI/issues/1493), [#1494](https://github.com/linksys/PrivacyGUI/issues/1494), [#1496](https://github.com/linksys/PrivacyGUI/issues/1496), [#1497](https://github.com/linksys/PrivacyGUI/issues/1497), [#1498](https://github.com/linksys/PrivacyGUI/issues/1498))

[#1501](https://github.com/linksys/PrivacyGUI/issues/1501) - refactor: The provider notify contract is pinned by tests, and live-update invalidation events are self-distinct

[#1502](https://github.com/linksys/PrivacyGUI/issues/1502) - chore: All 21 non-SSE listener sites audited against an equality-based notify rule

[#1310](https://github.com/linksys/PrivacyGUI/issues/1310) - refactor: The dashboard holds the grid library's own layout item instead of hand-rolling it into a map

[#1489](https://github.com/linksys/PrivacyGUI/issues/1489) - refactor: The layout gate sweeps every Statistics tab, not just the first

[#1554](https://github.com/linksys/PrivacyGUI/issues/1554) - test: First screenshot suite and layout-gate cells for the two firmware entry points and the PnP firmware phase

[#1561](https://github.com/linksys/PrivacyGUI/issues/1561) - chore: Firmware epic follow-ups — PnP re-entry persistence, a dead back handler, and one unseen `fwup_state`

[#1571](https://github.com/linksys/PrivacyGUI/issues/1571) - chore: Known issue — the app deliberately maps `fwup_state=5` to "rebooting", disagreeing with the definition it generates from

</details>

### Dependencies

| Package | Version | Previous |
|---|---|---|
| Flutter SDK | 3.47.2 | 3.47.2 |
| ui_kit_library / generative_ui | v3.3.2 | v3.2.0 |
| sliver_dashboard | ^2.7.0 | ^2.6.0 |
| usp-codegen | 0.16.0 | 0.16.0 |
| usp-client (WASM) | 0.12.0 | 0.12.0 |

Upstream USP definition PRs consumed: `usp_framework#57`, `#64`, `#65`, `#66`. Two new generated
definitions (firmware auto-update, EasyMesh network info); see [#1591](https://github.com/linksys/PrivacyGUI/issues/1591)
for the per-file breakdown.

</details>
