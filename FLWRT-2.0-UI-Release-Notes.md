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

<a id="v2.7.1"></a>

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
