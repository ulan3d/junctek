# Junctek BLE Monitor (Web Bluetooth)

A single-page web app that reads a Junctek battery monitor over Bluetooth LE
from the browser. No install, no drivers, no backend.

Developed against a **KMF532002** unit (ESP32-based BLE module). Other Junctek
models may use a different protocol; see [Protocols](#protocols).

## Files

| File | Purpose |
|---|---|
| `junctek.html` | The whole app (UI, BLE, parsing) |
| `manifest.webmanifest`, `sw.js`, `icons/` | PWA support: installable, opens offline |

## Requirements

- Microsoft Edge or Chrome (desktop or Android). Firefox and Safari do not
  support Web Bluetooth.
- A Bluetooth adapter, with Bluetooth turned on.
- The vendor phone app **closed**: the device accepts only one connection.
- A secure origin: `https://`, or `http://localhost`. `file://` works in
  Chromium for basic use, but permissions and the service worker do not persist.

## Run locally

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/junctek.html`, click **Connect** and pick the
device (here: `KMF532002`).

## Features

- **Summary tiles:** state of charge (%), voltage, current (signed by charge
  state), power, Ah remaining, time to full/empty.
- **Raw fields tables:** one per record type, with editable label and divisor
  per field. Edits are saved in the browser (`localStorage`).
- **Auto-connect:** the device ID is saved and reconnected on page open, using
  `navigator.bluetooth.getDevices()` (may need
  `edge://flags/#enable-web-bluetooth-new-permissions-backend` on some
  versions). **Connect**, **Disconnect** and **Forget device** buttons remain.
- **Raw log:** every packet as hex and ASCII, for debugging.
- **PWA:** installable on Android via Chrome (needs HTTPS hosting).

## Protocols

### KMF532002 (implemented)

GATT service `4fafc201-1fb5-459e-8fcc-c5c9c331914b`, characteristic
`beb5483e-36e1-4688-b7f5-ea07361b26a8` (read, write, notify). It streams ASCII
lines `:<type>=<v1>,<v2>,...,\r\n`; no command needs to be written.

**`:A=` (about once per second): live readings**

| # | Meaning | Conversion | Status |
|---|---|---|---|
| 1 | Voltage | ÷ 100 → V | confirmed |
| 2 | Current | ÷ 1000 → A | confirmed |
| 3 | Charge state | 1 = charging, 0 = discharging | confirmed |
| 4 | Time to full/empty | minutes | confirmed |
| 5 | Ah remaining | ÷ 1000 → Ah | confirmed |
| 6 | Battery capacity | ÷ 10 → Ah | confirmed |
| 7, 8, 9 | Unknown (7 and 8 constant, 9 noisy) | | unidentified |

State of charge is computed as `#5 ÷ 1000 ÷ (#6 ÷ 10) × 100`.

**`:C=` (about every 12 s): counters**

Fields 1, 2 and 9 look like energy counters in Wh (field 2 increments by 1
roughly every 12 s at ~290 W). **Unverified**: labelled with "?" in the UI.
Fields 3–8 were always 0 in captures.

### Original KG-series protocol (not used by this app)

Older KG-series units use a binary BCD protocol on the `fff0` service
(`bb … ee` frames, checksum mod 100). The app still contains a parser for it
and uses it if the `fff1`/`fff2` characteristics are found.

## Limitations

- Connection drops when the browser tab or Android app is in the background or
  the screen is locked, so it suits live viewing, not logging.
- The `:A` fields 7–9 and the `:C` fields are not yet identified.
- Only tested with a single KMF532002 device.
- The app is read-only; it does not write any commands to the device.

## Updating the PWA

Bump `CACHE` in `sw.js` after changing `junctek.html` so installed copies
refresh.
