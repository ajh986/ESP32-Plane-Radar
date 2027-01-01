# ESP32 Plane Radar | Multicolour Aircraft & Helicopter Edition

<img width="3072" height="4080" alt="IMG_20270101_103229222" src="https://github.com/user-attachments/assets/ea57aae2-0d27-4185-b20a-21277eca667b" />


**[Download firmware from this fork's GitHub Actions](https://github.com/ajh986/ESP32-Plane-Radar/actions)** · **[Original project by MatixYo](https://github.com/MatixYo/ESP32-Plane-Radar)** · **[3D-printed case on MakerWorld](https://makerworld.com/en/models/2872376-esp32-plane-radar-live-ads-b-on-a-round-display#profileId-3207083)**

A customised version of **ESP32 Plane Radar** for an **ESP32-C3 Super Mini** and a **1.28-inch, 240 × 240 GC9A01 round display**. It shows nearby aircraft on a circular radar, with multicoloured aircraft silhouettes, dedicated helicopter symbols, flight-route labels and a compact runway overlay.

> **Firmware source:** This fork builds its own firmware. Do not download the upstream MatixYo release if you want the custom graphics and route features described here.

## What's different in this fork?

- **Multicoloured aeroplane silhouettes:** heading-oriented, TechTalkies-inspired graphics, replacing the original simple red triangles.
- **Helicopters:** smaller, yellow, heading-oriented symbols for recognised helicopter aircraft types, including the type observed for air-ambulance callsign HLE72.
- **Flight routes:** looks up departure and destination airport codes using **ADSBdb** (for example, `GVA-MAN`).
- **Less cluttered labels:** aeroplanes with a route show callsign and route, without altitude; aeroplanes without a route show callsign, type and altitude. Helicopters show callsign and altitude only.
- **Responsive tracking:** flight-route lookups run in a separate FreeRTOS task so network lookups do not sit directly inside the aircraft fetch operation.
- **Compact runway overlay:** runway graphics are approximately 30% shorter and airport labels approximately 25% smaller. Airport labels retain their **ICAO** codes (for example, `EGNX`).
- **Original setup and controls retained:** Wi-Fi configuration, selectable radar range, runway visibility and other existing settings.

## Get the firmware

### Updating an already-working installation (preserves settings)

This is the method used successfully for this fork's ESP32-C3 setup, **provided the existing device already uses the same partition layout**.

1. Open **[Actions for this repository](https://github.com/ajh986/ESP32-Plane-Radar/actions)**.
2. Select the latest **successful (green tick)** build on `main`.
3. Scroll to **Artifacts**, download the firmware artifact and unzip it.
4. Locate **`firmware.bin`**.
5. Connect the ESP32-C3 by USB and open the **[Espressif Web Flasher](https://espressif.github.io/esptool-js/)** in a compatible browser.
6. Select **`firmware.bin`** and enter flash address **`0x10000`**.
7. **Do not erase flash.** Flash the application and restart the board.

**Important:** `firmware.bin` at `0x10000` is an **application-only update**, not a complete first-time installation. It is appropriate only when the bootloader, partition table and app offset already match this fork. The custom partition layout places the application at `0x10000`; do not use this procedure after changing partitions.

### Fresh installation / complete image

A **merged firmware image** contains the bootloader, partition table and application and is flashed at **`0x0`**, not `0x10000`. If the workflow artifact includes a merged image, use that for a fresh installation with the appropriate ESP32-C3 flash configuration. A full installation may reset saved settings.

The original project documents local merged-image generation:

```bash
pio run -e supermini
pio run -t merge -e supermini
```

Check the actual output filenames in the downloaded artifact before flashing. **Never flash an application-only `firmware.bin` at `0x0`, or a merged image at `0x10000`.**

> GitHub Actions artifacts may require you to sign in to GitHub and may expire. The latest successful build is the best place to obtain the current firmware; this fork's releases page should not be confused with upstream releases.

## Hardware

| Component | Specification |
|---|---|
| Microcontroller | ESP32-C3 Super Mini |
| Display | 1.28-inch round GC9A01, 240 × 240 |
| Framework | Arduino / PlatformIO |
| PlatformIO environment | `supermini` |
| Graphics library | LovyanGFX |

### Wiring (GC9A01 to ESP32-C3 Super Mini)

| Display connection | ESP32-C3 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| RST | GPIO 0 |
| CS | GPIO 1 |
| DC | GPIO 10 |
| SDA / MOSI | GPIO 3 |
| SCL / SCLK | GPIO 4 |
| BOOT button | GPIO 9 |

## First-time Wi-Fi and location setup

1. Connect to the device's **`PlaneRadar-Setup`** Wi-Fi access point.
2. Open **`http://plane-radar.local`** or **`http://192.168.4.1`** (the setup screen shows the available address).
3. Enter your home Wi-Fi details and save.
4. Set your radar centre latitude/longitude, units and runway overlay preference.

To reconfigure later, visit `http://plane-radar.local` or the device's local IP address while connected to the same network. Settings are stored in non-volatile memory and were preserved during tested application-only firmware updates.

## Controls

| BOOT button (GPIO 9) | Action |
|---|---|
| Short press | Cycle the available radar range presets |
| Hold approximately 3 seconds | Clear saved Wi-Fi/location settings and return to setup |

**Caution:** Clearing settings is destructive. Holding BOOT during reset can also put the ESP32-C3 into download mode rather than normal operation.

## Radar display

### Aircraft and helicopter labels

| Target | Symbol | Displayed text |
|---|---|---|
| Aeroplane with a route | Multicoloured, heading-oriented aeroplane | Callsign + `ORIGIN-DESTINATION` |
| Aeroplane without a route | Multicoloured, heading-oriented aeroplane | Callsign + aircraft type + altitude |
| Recognised helicopter | Small yellow, heading-oriented helicopter | Callsign + altitude |

Helicopter recognition uses a list of aircraft type codes, so an unrecognised or missing type may still be displayed as an aeroplane. Aircraft outside the outer radar ring but inside the fetch area can appear as bearing dots at the rim.

### Runways

Major-airport runway data is embedded from **OurAirports**. Runway lines are displayed at their mapped location and orientation, with shortened visual length and smaller ICAO labels. Runway visibility can be changed in the settings portal.

Airport database source: `include/data/large_airports.h` and generated `src/data/large_airports_data.cpp`. To regenerate the embedded airport data, use `scripts/build_large_airports.py`; do not manually edit the generated `.cpp` file.

### Radar grid and ranges

The original circular grid, cardinal labels, centre marker and selectable range presets remain. The display can be centred on another location using the Wi-Fi settings portal. The proposed dynamic map background **has not been implemented**.

## Data sources and limitations

- **Aircraft positions:** [adsb.fi](https://opendata.adsb.fi/).
- **Flight-route lookup:** [ADSBdb](https://www.adsbdb.com/), queried by callsign.
- **Runway data:** [OurAirports](https://ourairports.com/data/), embedded in the firmware.

**Route accuracy:** ADSBdb can return missing, old or incorrect routes. For example, the radar displayed `ZRH-EDI` for `EZY47ED` when a flight-tracking service showed a Manchester-bound service. This is a limitation of route data, not evidence that the aircraft position is wrong. Route lookups are cached; successful lookups are cached for approximately **6 hours**, and unsuccessful ones retried after approximately **2 minutes**. No second route provider has been added.

This is a hobby display, **not a navigation or safety-critical aviation instrument**.

## Build from source

Install [PlatformIO](https://platformio.org/) and build the ESP32-C3 environment:

```bash
pio run -e supermini
```

For a locally connected board, PlatformIO also supports:

```bash
pio run -e supermini -t upload
pio device monitor
```

Serial monitor: **115200 baud**. See `platformio.ini` and `partitions/plane_radar.csv` for the active build and flash layout.

### Important files

| File | Purpose |
|---|---|
| `include/config.h` | Core settings and hardware defaults |
| `include/services/adsb_client.h` | Aircraft data structure |
| `src/services/adsb_client.cpp` | ADS-B parsing, route lookups and caching |
| `src/ui/radar_display.cpp` | Aircraft and helicopter symbols and labels |
| `src/ui/runway_overlay.cpp` | Airport labels and runway overlay |
| `src/main.cpp` | Main program and background tasks |
| `include/ui/radar_theme.h` | Radar colours and display constants |
| `include/ui/radar_range.h` | Radar range presets |
| `scripts/build_large_airports.py` | Airport database generator |

## Credits

This project is based on **[MatixYo's ESP32-Plane-Radar](https://github.com/MatixYo/ESP32-Plane-Radar)**. The original design, Wi-Fi setup, radar display and hardware foundation belong to that project and its contributors. The multicolour aeroplane styling is inspired by TechTalkies flight-radar graphics. This fork adds its own aircraft display, helicopter and route-label changes.

Other projects and services used include **LovyanGFX**, **WiFiManager**, **ArduinoJson**, **adsb.fi**, **ADSBdb** and **OurAirports**. Refer to the repository's `LICENSE` and the respective upstream licences and terms.
