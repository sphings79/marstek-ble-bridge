<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sphings79/marstek-ble-bridge/master/docs/img/hero-dark.svg">
  <img alt="Marstek BLE Bridge - your Venus storage on the network, without the cloud" src="https://raw.githubusercontent.com/sphings79/marstek-ble-bridge/master/docs/img/hero-light.svg" width="880">
</picture>

# Marstek BLE Bridge

**Your Marstek Venus storage, on the network — without the cloud, without an app, without standing next to the battery.**

[![Flash it in your browser](https://img.shields.io/badge/⚡_Flash_it_in_your_browser-1976d2?style=for-the-badge)](https://sphings79.github.io/marstek-ble-bridge/)

[![ESP32](https://img.shields.io/badge/ESP32-WROOM--32%20·%20S3-E7352C?style=flat-square)](#hardware)
[![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v5.5-blue?style=flat-square)](#build-it-yourself)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](LICENSE)
[![No cloud](https://img.shields.io/badge/cloud-not%20required-22C55E?style=flat-square)](#what-leaves-your-network)

**English** · [Deutsch](README.de.md)

</div>

> **Unofficial project. Not affiliated with, endorsed by, or supported by Marstek.**

---

## The problem

Bluetooth reaches a few metres through one wall on a good day. Storages live in cellars and
utility rooms. So every time you want to change a work mode, a charge limit, or a schedule, you
walk down there and stand next to the battery holding a phone.

Every other answer to this ends in Home Assistant. This one ends in a browser — and unlike them,
it also carries firmware updates.

## What it is

An ESP32 you leave near the storage. It holds the Bluetooth connection and relays it over your
network, and it serves [Marstek BLE Control](https://github.com/sphings79/marstek-ble-control) —
the entire web interface — out of its own flash.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sphings79/marstek-ble-bridge/master/docs/img/architecture-dark.svg">
  <img alt="A browser reaches the storage through an ESP32: WiFi and a WebSocket to the bridge, Bluetooth from the bridge to the battery" src="https://raw.githubusercontent.com/sphings79/marstek-ble-bridge/master/docs/img/architecture-light.svg" width="880">
</picture>

</div>

Open `http://marstek-bridge.local/` from anywhere in the house. That is the whole thing.

<div align="center">

<img alt="The control panel reached through the bridge, on a phone: state of charge, battery and grid power, and the bridge's own WiFi signal beside the Bluetooth one" src="https://raw.githubusercontent.com/sphings79/marstek-ble-bridge/master/docs/img/dashboard-mobile.png" height="620">

</div>

<details>
<summary>The whole panel on a desktop, including the bridge's own cards</summary>

<div align="center">

<img alt="The full control panel served by the bridge, ending in the Bridge Firmware and Bridge Password cards" src="https://raw.githubusercontent.com/sphings79/marstek-ble-bridge/master/docs/img/dashboard-desktop.png" width="100%">

</div>

</details>


## Why it serves the interface itself

A browser on an `https://` page is not allowed to open a `ws://` connection to a device on your
LAN. Serving the interface from the bridge makes it all same-origin over plain HTTP: no
certificate warnings, no mixed content, nothing to configure.

The bridge does **not** understand the Marstek protocol. It moves bytes — a WebSocket message
becomes a Bluetooth write, a notification becomes a WebSocket message. Every reverse-engineered
detail stays in the web app, where it is already maintained, in one place, in one language.

## Getting started

1. **Flash it** from [the web installer](https://sphings79.github.io/marstek-ble-bridge/) — Chrome or Edge,
   nothing to install. It asks for your WiFi over the same cable it just flashed through, then
   hands you the address the bridge ended up at.
2. **Open that address** and set a password. Only possible in the first ten minutes after boot, so
   a bridge left powered on and unclaimed does not stay open indefinitely.
3. **Pick your storage** from the scan and connect.

Flashed some other way, or no serial provisioning? The bridge opens its own access point,
`Marstek-Bridge-XXXX` — an open network, nothing to type to join — and its setup page (at
`http://marstek-bridge.local/`, or `http://192.168.4.1/`) takes the network from there.

> On firmware **up to v1.3.8** this access point was WPA2-protected — the password was
> `marstek-bridge`. **From v1.3.9** it is open and no password is needed.

The status LED says where it is without a console:

| Blink | Meaning |
|---|---|
| Short flicker at power-on | Firmware started |
| Flash every two seconds | Online |
| Fast blink | Running, no WiFi |
| Double flash | Its own access point is up — connect and set it up |
| Nothing at all | Never started — check the supply |

## Hardware

Any ESP32 with WiFi, Bluetooth LE and 4 MB of flash:

| | |
|---|---|
| **ESP32-WROOM-32** | The usual NodeMCU / DevKit boards. Recommended. |
| **ESP32-S3** | Also supported. |

A board with a USB port flashes straight from the browser. ESP32-CAM boards work — this was
developed on one — but they are the awkward choice: small antenna, and a 5 V rail that struggles
the moment the radio starts. Which is why transmit power ships capped low; if your supply is
solid, raise `BRIDGE_WIFI_MAX_TX_POWER` and get the range back.

The interface it serves is in **English and German**, following the browser and switchable at any
time.

## Updates

The bridge updates itself over WiFi. New releases show up in the interface with a link to the
[changelog](CHANGELOG.md), and it downloads and installs them on its own.

Firmware goes into the slot it is not running from and is only booted once it is complete, so a
failed update changes nothing. A firmware that boots but cannot be reached falls back to the
previous one by itself — which is what makes updating a board in a cellar reasonable at all.

## Several storages

One bridge holds up to **three storages** at once, each in its own slot. The interface shows a slot
bar at the top: pick a slot, choose the device for it once, and it is remembered across restarts.
Only the selected storage is polled; the others just keep their connection. A storage can sit in one
slot only. An existing single-storage setup moves into slot 1 by itself when you update.

Each connection costs RAM on the ESP32. The diagnostics endpoint (`/api/diag`, needs a login)
reports `heap.free`, `heap.minFree` and `heap.largestBlock`, so you can see how much room is left
with all slots connected. `/api/log` (also needs a login) lists the newest link events with timestamps:
connects, drops, what was written and what came back, which helps when a storage connects but stays silent.

## Home automation (REST)

For Home Assistant and similar systems the bridge has a small REST interface, so peak shaving can be
switched without a browser. It is off until you create an API token (interface → *API token*). The
token is shown once; the bridge keeps only its hash.

```bash
# on / off (power in watts, 0-2500; slot is 0, 1 or 2, or use "address" instead)
curl -X POST http://marstek-bridge.local/api/peak-shaving \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"slot":0,"enabled":true,"power":600}'

# what was sent last (the storage does not report this setting back)
curl -H "Authorization: Bearer <token>" http://marstek-bridge.local/api/peak-shaving
```

```yaml
# Home Assistant
rest_command:
  peak_shaving:
    url: "http://marstek-bridge.local/api/peak-shaving"
    method: POST
    headers:
      Authorization: "Bearer <token>"
      Content-Type: "application/json"
    payload: '{"slot":0,"enabled":{{ enabled }},"power":{{ power }}}'
```

### More settings

The same token and the same body style (`slot` or `address` as above) work for the other settings
the app offers. Each endpoint takes `POST` to send and `GET` to read back what was sent last (the
storage does not report these settings back, and the list is empty again after a restart of the bridge).

| Endpoint | Body | Accepted |
|---|---|---|
| `/api/discharge-limit` | `{"power":0}` | 0-2500 W, maximum discharge power; refused with `409` on a Venus E 3.0, which has none (use the power class) |
| `/api/charge-limit` | `{"power":2500}` | 0-2500 W, maximum charge power |
| `/api/power-class` | `{"power":2500}` | Venus A 800/1200/1500, Venus D 800/2200/2500, Venus E 1/2 800/2500, Venus E 3.0 600/800/2500 W; other values are refused with `409` |
| `/api/depth-of-discharge` | `{"percent":80}` | 30-90 |
| `/api/power-offset` | `{"offset":0}` | -2500 to 2500 W, the grid power the self-consumption controller aims for |
| `/api/backup-power` | `{"enabled":true}` | true / false |
| `/api/bluetooth` | `{"enabled":true}` | true / false - turning it off cuts the bridge's own link, a storage then needs a reset by hand |
| `/api/led` | `{"enabled":false}` | true / false |
| `/api/work-mode` | `{"mode":0}` | 0 self-consumption, 1 manual, 5 economy (Venus E 1/2 only) |

```bash
# switch the discharge off, later back to 2500 W
curl -X POST http://marstek-bridge.local/api/discharge-limit \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"slot":0,"power":0}'
```

Values outside the range are refused with `400` before anything is sent. Factory reset, firmware
update, schedule slots and the CT settings are not offered here.

If nothing holds the storage when a command arrives, the bridge connects for it (up to ~15 s),
sends it, and lets go again shortly after. With one storage the slot may be left out. Answers:
`200` sent, `401` token missing or wrong, `429` too many wrong tokens, `404` unknown slot or
address, `504` the storage did not connect, `502` the command could not be sent.
Peak shaving needs control firmware 150 or newer on the storage. The interface speaks plain HTTP, so
use the token on a network you trust.

**Testing from Home Assistant.** `GET /api/status` (same token) returns version, uptime, WiFi signal,
heap, the hold time, each slot (name, address, connected, signal, last peak-shaving values sent) and
the outcome of the last REST command. `POST /api/connection` with `{"slot":0,"action":"connect"}`
(or `"disconnect"`) opens or releases a storage without sending anything to it, which is the quickest
way to check that the bridge reaches it.

```yaml
sensor:
  - platform: rest
    name: Marstek bridge
    resource: "http://marstek-bridge.local/api/status"
    headers:
      Authorization: "Bearer <token>"
    scan_interval: 60
    value_template: "{{ value_json.version }}"
    json_attributes: [slots, heap, uptimeSeconds, wifiRssi, holdSeconds, lastCommand]
```

**Hold time.** After the last browser leaves or the last command is sent, the bridge keeps the
storage connected for a while (default 15 s, 5-3600 s, set in the interface under *Connection*) and
then lets go, so the vendor app can connect again. A page reload within that time keeps the link.

**Keep a slot connected.** In the interface under *Connection* a slot can be set to *Keep connected
permanently*. The bridge then connects it by itself after a restart and reconnects it after a drop
(after 5, 10, 30 s, then every 60 s), and the hold time no longer applies to it. **While the bridge is
connected, the manufacturer's app cannot connect: a storage only talks to one Bluetooth device at a
time.** While no browser is on the page, the bridge asks such a slot for its state when it has been quiet for 15 s, and cycles the link when three requests in a row stay unanswered. Disconnecting such a slot by hand makes the bridge wait 5 minutes before it reconnects. In
`/api/status` each slot shows `keepConnected` and `nextAttemptSeconds`.

## What leaves your network

Nothing. The bridge talks to your storage and to your browser. It reaches the internet for exactly
one thing: checking for and downloading its own updates from GitHub, when you ask it to.

## Security, stated plainly

The bridge serves plain HTTP. It has no certificate and deliberately does not fake one — a
self-signed certificate teaches people to click through warnings while protecting nothing, and TLS
costs the memory a firmware transfer needs.

Login is challenge-response, so **the password itself never crosses your network**. The session
cookie afterwards does, and whoever can read it can control the storage. That is a documented
limit, not an oversight: it stops a guest network or a housemate, not somebody already inside your
LAN.

**Do not expose the bridge to the internet.** Use a VPN for access from outside, and give it its
own VLAN if your network is not only yours.

## Build it yourself

Needs ESP-IDF v5.5.x.

```bash
. ~/esp/esp-idf/export.sh
./tools/sync-web.sh ../marstek-ble-control   # fetch and pack the web interface
idf.py set-target esp32                      # or esp32s3
idf.py menuconfig                            # Marstek BLE Bridge → LED pin, claim window, TX power
idf.py build flash monitor
```

`web/` holds a build artifact of the app repository and is not kept here. `sync-web.sh` builds the
app with a base path of `/`, drops the Web Bluetooth help image a bridge can never need, and gzips
the rest — about 200 KB instead of a megabyte.

See [RELEASING.md](RELEASING.md) for the full release routine, which keeps this bridge, the Control app and its hosted copy on the same state.

Leave the WiFi fields in `menuconfig` empty unless you are flashing by cable and would rather not
provision afterwards. Anything set there is written into NVS on the first successful join, so an
update to a normal build keeps the network.

## Flash layout

4 MB: two app slots so it can update itself, and a web partition beside them.

| Partition | Offset | Size |
|---|---|---|
| `nvs` | `0x9000` | 24 KB |
| `otadata` | `0xf000` | 8 KB |
| `phy_init` | `0x11000` | 4 KB |
| `ota_0` | `0x20000` | 1.5 MB |
| `ota_1` | `0x1A0000` | 1.5 MB |
| `web` | `0x320000` | 896 KB |

## ⭐ Found this useful?

If it got your storage onto the network without a cloud account, a **star** is genuinely
appreciated — it is how other Venus owners find this at all.

## Sponsor this project

These tools are built and maintained in my spare time, and they stay free, open and cloud-free.
If one of them saved you an afternoon, you can buy me a coffee.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-sphings-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=000000)](https://buymeacoffee.com/sphings)

## Related

- [marstek-ble-control](https://github.com/sphings79/marstek-ble-control) — the web interface this serves
- [More tools](https://sphings-dev.de/)

## License

Apache License 2.0 — see [LICENSE](LICENSE).
