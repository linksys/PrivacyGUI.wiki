> **This page covers the 1.x UI only** (the 1.5-line firmware). For the 2.x USP UI on FL-WRT 2.0, see
> [FL-WRT 2.0 UI Release Notes](FLWRT-2.0-UI-Release-Notes).

---

## 1.3.7

### 2026/12/15

[Build Number 700585](http://fw-qa-internal.lswf.net/private-gui-olympus/585/linksysnow.tgz) - default build, no Router AI

[Build Number 700587](http://fw-qa-internal.lswf.net/private-gui-olympus/587/linksysnow.tgz) - Router AI build (`ENABLE_ROUTER_AI=true`)

[#2095](https://github.com/linksys/PrivacyGUI/issues/2095) - fix: turning Instant Safety on now sets OpenDNS FamilyShield, so adult sites are blocked (LinksysWRT#712)

[#1982](https://github.com/linksys/PrivacyGUI/issues/1982) - fix: Instant Safety no longer keeps a third DNS server that does not filter, and turning it off keeps the WINS server

[#1904](https://github.com/linksys/PrivacyGUI/issues/1904) - fix: a logout during the firmware check no longer sends the factory default password; a logout now stops polling, the firmware check and install, every status loop and Remote Assistance. Please check login, logout and a reload on the dashboard

[#1974](https://github.com/linksys/PrivacyGUI/issues/1974) - fix: Apps & Gaming no longer deletes the router's rules when a list could not be read; Save stays off until every tab has read

[#1975](https://github.com/linksys/PrivacyGUI/issues/1975) - fix: the PWA install banner shows in Chrome and on every model, with its INSTALL label

[#2073](https://github.com/linksys/PrivacyGUI/issues/2073), [#2089](https://github.com/linksys/PrivacyGUI/issues/2089) - fix: device filters opened right after login (Instant-Devices, DHCP Reservations) no longer show an error box or a blank Wi-Fi option, and list the devices once the data arrives

[#1983](https://github.com/linksys/PrivacyGUI/issues/1983) - fix: a device's detail page no longer breaks when the device leaves the list

[#1923](https://github.com/linksys/PrivacyGUI/issues/1923), [#1906](https://github.com/linksys/PrivacyGUI/issues/1906) - fix: each router's requests use the versions it supports; PnP's Auto Master reads only where the router has them; Instant-Verify no longer sends an unknown request. Please check PnP

[#1866](https://github.com/linksys/PrivacyGUI/issues/1866) - fix: 38 bugs found by new unit tests, in the dashboard data, the advanced settings saves, PnP and Instant-Admin, the device, node, WiFi and Instant pages, and the HTTP client

[#2031](https://github.com/linksys/PrivacyGUI/pull/2031) - feat: a Schedules card with a scheduled reboot of the whole network. It shows only on firmware with the ScheduledReboot2 service, which no shipping firmware has yet, so it stays hidden today

[#1937](https://github.com/linksys/PrivacyGUI/issues/1937) - test hooks: every control carries an E2E identifier; screen readers no longer read English names for icons (no visible change)

[#1834](https://github.com/linksys/PrivacyGUI/issues/1834), [#1835](https://github.com/linksys/PrivacyGUI/issues/1835) - refactor: Instant Privacy and VPN follow each poll, and PnP's pages ask its own state rather than the router. Please check PnP and Instant Privacy

[#1812](https://github.com/linksys/PrivacyGUI/issues/1812), [#2074](https://github.com/linksys/PrivacyGUI/issues/2074) - removed: pages no screen opened, dead session code and unused strings

## 1.3.6

### 2026/11/23

[Build Number 700579](http://fw-qa-internal.lswf.net/private-gui-olympus/579/linksysnow.tgz) - default build, no Router AI

[Build Number 700580](http://fw-qa-internal.lswf.net/private-gui-olympus/580/linksysnow.tgz) - Router AI build (`ENABLE_ROUTER_AI=true`)

[#1896](https://github.com/linksys/PrivacyGUI/issues/1896) - fix: factory-default PnP on core7 routers (e.g. M63) no longer stays on "Your router is not ready yet" after the save; the check now tries the WiFi password first

[#1847](https://github.com/linksys/PrivacyGUI/issues/1847) - fix: M63 (Pinnacle 2.3) gets Blink on the parent, Instant-Actions on child nodes, the night mode switch and its own router icon

[#1764](https://github.com/linksys/PrivacyGUI/issues/1764) - fix: Instant-Verify's Internet status now matches the Dashboard

[#1864](https://github.com/linksys/PrivacyGUI/issues/1864) - fix: scrolling pages are no longer cut short at the bottom

[#1876](https://github.com/linksys/PrivacyGUI/issues/1876) - fix: a page exactly 600, 1240 or 1440 px wide uses the right grid; at 600 px the WiFi band cards no longer run off the screen

[#1802](https://github.com/linksys/PrivacyGUI/issues/1802) - fix: layout fixes at 905 px, at 360 px and in short windows; the Vietnamese strings show their dates and times again

[#1803](https://github.com/linksys/PrivacyGUI/issues/1803) - fix: 14 bugs found by new unit tests, in firmware update, PnP, Internet and WAN settings, guest WiFi, the login redirect, wired node pairing, the speed test, troubleshooting and the topology

[#1861](https://github.com/linksys/PrivacyGUI/issues/1861), [#1849](https://github.com/linksys/PrivacyGUI/issues/1849) - removed: OTP, the cloud account login, Channel Finder, the support page's PIN flow and other code no screen reached. Please check login, logout and Support

## 1.3.5

### 2026/11/16

[Build Number 700576](http://fw-qa-internal.lswf.net/private-gui-olympus/576/linksysnow.tgz) - default build, no Router AI

[Build Number 700577](http://fw-qa-internal.lswf.net/private-gui-olympus/577/linksysnow.tgz) - Router AI build (`ENABLE_ROUTER_AI=true`)

[#1409](https://github.com/linksys/PrivacyGUI/issues/1409), [#1410](https://github.com/linksys/PrivacyGUI/issues/1410), [#1412](https://github.com/linksys/PrivacyGUI/issues/1412) - feat: warn before a WiFi change makes the printed QR codes stop working, and hand out a new printable QR; the hints sit above the WiFi fields

[#1748](https://github.com/linksys/PrivacyGUI/issues/1748) - fix: saving no longer fails with ErrorAlreadyMaster after Auto Master completes and the user logs in again

[#1767](https://github.com/linksys/PrivacyGUI/issues/1767) - fix: clearer Client Steering and Node Steering descriptions, and WiFi spelled the same way everywhere

[#1768](https://github.com/linksys/PrivacyGUI/pull/1768) - feat: Router AI loader and session lifecycle; the widget shows only after login ([#1813](https://github.com/linksys/PrivacyGUI/pull/1813)). Off by default: only build 700577 has it

## 1.3.4

### 2026/10/22

[Build Number 700571](http://fw-qa-internal.lswf.net/private-gui-olympus/571/linksysnow.tgz)

[#1683](https://github.com/linksys/PrivacyGUI/issues/1683) - fix: saving a Wi-Fi change no longer shows an Unknown error or leaves the Processing spinner stuck when the save drops the client

## 1.3.3

### 2026/10/08

[Build Number 700568](http://fw-qa-internal.lswf.net/private-gui-olympus/568/linksysnow.tgz)

[#1652](https://github.com/linksys/PrivacyGUI/issues/1652) - fix: Refresh never re-read client Wi-Fi signals; the app now asks the nodes for a live read

[#1637](https://github.com/linksys/PrivacyGUI/issues/1637) - fix: remote assistance session-end fixes and read-only remote mode

[#1668](https://github.com/linksys/PrivacyGUI/issues/1668) - fix: cancelling the dashboard WiFi toggle confirmation throws a TypeError

## 1.3.2

### 2026/09/18

[Build Number 700563](http://fw-qa-internal.lswf.net/private-gui-olympus/563/linksysnow.tgz)

[#1583](https://github.com/linksys/PrivacyGUI/issues/1583) - feat: AutoIPoE - IPoE (MAP-E / IPIP) support in Internet Settings and the PnP troubleshooter

[#1566](https://github.com/linksys/PrivacyGUI/issues/1566) - chore: stamp the source revision in the log and UI, and gate remote assistance behind a build flag

[#1558](https://github.com/linksys/PrivacyGUI/issues/1558) - fix: remote assistance session polling never runs due to an inverted expiredIn sign assumption

[#1559](https://github.com/linksys/PrivacyGUI/issues/1559) - fix: DUT is not notified when a remote assistance session leaves ACTIVE

[#1560](https://github.com/linksys/PrivacyGUI/issues/1560) - fix: stale state.pin blocks createPin, leaving a new session with no PIN shown

## 1.3.1

### 2026/09/11

Build number not recorded.

[#1180](https://github.com/linksys/PrivacyGUI/issues/1180) - fix: PnP PPPoE runs twice - detect Auto Master at WAN-up in ISP save flow

[#1417](https://github.com/linksys/PrivacyGUI/issues/1417) - fix: idle-logout timer ignores keyboard and scroll activity in the web GUI

[#1326](https://github.com/linksys/PrivacyGUI/issues/1326) - fix: Remote Assistance uses the previous device's Linksys token

[#1358](https://github.com/linksys/PrivacyGUI/issues/1358) - fix: remove the broken Noto fallback font mirrors from web/assets (removal only; the offline fallback-font path remains open)

[#1418](https://github.com/linksys/PrivacyGUI/issues/1418) - fix: a transient getDeviceMode failure in startPolling() stopped polling permanently

[#1419](https://github.com/linksys/PrivacyGUI/issues/1419) - fix: surface the router-unreachable state on polling failure

## 1.3.0

### 2026/07/09

[Build Number 700533](http://fw-qa-internal.lswf.net/private-gui-olympus/533/linksysnow.tgz)

[#947](https://github.com/linksys/PrivacyGUI/issues/947) - feat: Support Remote Assistance - Local side

[#949](https://github.com/linksys/PrivacyGUI/issues/949) - feat: Support Remote Assistance - Cloud (CA) side

[#985](https://github.com/linksys/PrivacyGUI/issues/985) - feat: Add Web Interface Guide link to FAQ page

[#980](https://github.com/linksys/PrivacyGUI/issues/980) - feat: Add Auto Master status check in PnP flow to prevent race condition

[#1004](https://github.com/linksys/PrivacyGUI/issues/1004) - fix: DFS confirmation dialog shows incorrectly when saving other advanced WiFi settings

[#1006](https://github.com/linksys/PrivacyGUI/issues/1006) - fix: PnP saveChanges timing incorrect for AutoParent scenario

[#1018](https://github.com/linksys/PrivacyGUI/issues/1018) - fix: Add loading indicator and retry for SmartConnect not ready in Add Nodes

[#1095](https://github.com/linksys/PrivacyGUI/issues/1095) - fix: CPU utilization displays unnecessary decimal places (0.00%)

## 1.2.14 (1.2.13.700521)

### 2026/06/16

[Build Number 700521](http://fw-qa-internal.lswf.net/private-gui-olympus/521/linksysnow.tgz)

[#935](https://github.com/linksys/PrivacyGUI/issues/935) - feat: support split SSID per band in PnP setup

[#933](https://github.com/linksys/PrivacyGUI/issues/933) - fix: replace parentheses with dash in language display names for RTL compatibility

[#927](https://github.com/linksys/PrivacyGUI/issues/927) - fix: extract inline scripts to external JS for CSP compliance

## 1.2.13

### 2026/06/01

[Build Number 700513](http://fw-qa-internal.lswf.net/private-gui-olympus/513/linksysnow.tgz)

[#908](https://github.com/linksys/PrivacyGUI/issues/908) - fix: extend UI idle timeout from 5 to 15 minutes

## 1.2.12

### 2026/05/19

[Build Number 700507](http://fw-qa-internal.lswf.net/private-gui-olympus/507/linksysnow.tgz)

[#883](https://github.com/linksys/PrivacyGUI/issues/883) - feat: show YourNetworkStep for AutoParent devices in PnP flow

[#866](https://github.com/linksys/PrivacyGUI/issues/866) - fix: replace "私隱" with "隱私" in zh_TW localization

## 1.2.11

### 2026/04/29

[Issues Tracking](https://github.com/orgs/linksys/projects/39/views/2)

[Build Number 700499](http://fw-qa-internal.lswf.net/private-gui-olympus/499/linksysnow.tgz)

[#747](https://github.com/linksys/PrivacyGUI/issues/747) - feat: unify PnP and AutoParent first-time login into single PnP flow

## 1.2.10

### 2026/04/15

[Issues Tracking](https://github.com/orgs/linksys/projects/39/views/2?visibleFields=[%22Title%22%2C%22Assignees%22%2C%22Status%22%2C%22Milestone%22%2C%22Labels%22%2C%22Linked+pull+requests%22%2C%22Sub-issues+progress%22]&groupedBy[columnId]=Milestone)

[Build Number 700498](http://fw-qa-internal.lswf.net/private-gui-olympus/498/linksysnow.tgz)

[#817](https://github.com/linksys/PrivacyGUI/issues/817) - fix: brand text logo displays incorrectly on HTML web renderer

### 2026/04/08

[Issues Tracking](https://github.com/orgs/linksys/projects/39/views/2?visibleFields=[%22Title%22%2C%22Assignees%22%2C%22Status%22%2C%22Milestone%22%2C%22Labels%22%2C%22Linked+pull+requests%22%2C%22Sub-issues+progress%22]&groupedBy[columnId]=Milestone)

[Build Number 700495](http://fw-qa-internal.lswf.net/private-gui-olympus/495/linksysnow.tgz)

[#761](https://github.com/linksys/PrivacyGUI/issues/761) - feat: [Toob] Update Toob router logo to new branding

## 1.2.9

### 2026/03/26
[Build Number 700487](http://fw-qa-internal.lswf.net/private-gui-olympus/487/linksysnow.tgz)

[#712](https://github.com/linksys/PrivacyGUI/issues/712) - Make topology scrollbar thumb draggable on desktop/web

[#710](https://github.com/linksys/PrivacyGUI/issues/710) - Update Japanese translations for improved accuracy and naturalness

### 2026/03/20
[Build Number 700486](http://fw-qa-internal.lswf.net/private-gui-olympus/486/linksysnow.tgz)

[Issues Tracking](https://github.com/orgs/linksys/projects/39/views/2?visibleFields=[%22Title%22%2C%22Assignees%22%2C%22Status%22%2C%22Milestone%22%2C%22Labels%22%2C%22Linked+pull+requests%22%2C%22Sub-issues+progress%22]&groupedBy[columnId]=Milestone)

[#710](https://github.com/linksys/PrivacyGUI/issues/710) - Update Japanese translations for improved accuracy and consistency

[#711](https://github.com/linksys/PrivacyGUI/issues/711) - Correct GHZ to GHz casing in WiFi channel labels

[#712](https://github.com/linksys/PrivacyGUI/issues/712) - Add scrollbar to topology view and fix horizontal overflow

[#713](https://github.com/linksys/PrivacyGUI/issues/713) - Fetch speed test servers on-demand instead of polling

## 1.2.8 

### 2026/02/12
[Build Number 700482](http://fw-qa-internal.lswf.net/private-gui-olympus/482/linksysnow.tgz)

[#625](https://github.com/linksys/PrivacyGUI/issues/625)- [1.2.x] Add specific error message for input invalid characters on hostname

### 2026/02/03
[Build Number 700478](http://fw-qa-internal.lswf.net/private-gui-olympus/478/linksysnow.tgz)

[#602](https://github.com/linksys/PrivacyGUI/issues/602)- Implement PWA "Add to Home Screen" & Standalone Experience

### 2026/01/28
[Build Number 700476](http://fw-qa-internal.lswf.net/private-gui-olympus/476/linksysnow.tgz)

[#567](https://github.com/linksys/PrivacyGUI/issues/567)- Add supports select Speed Test server function

### 2026/01/23
[Build Number 700469](http://fw-qa-internal.lswf.net/private-gui-olympus/469/linksysnow.tgz)

[#605](https://github.com/linksys/PrivacyGUI/issues/605) - Fixes speed test unit transform calculation

[#606](https://github.com/linksys/PrivacyGUI/issues/606) - Updates the year on the copyright statement

***