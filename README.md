# Anenji–Daly ESP Gateway

[![Minimum ESPHome version](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Falidonet%2FESPHome-Anenji-Daly%2Fmain%2Fanenji-daly.yaml&search=%5E%5B%20%5Ct%5D%2Bmin_version%3A%5B%20%5Ct%5D%2A%5B%22%27%5D%3F%28%5B0-9%5D%2B%5C.%5B0-9%5D%2B%5C.%5B0-9%5D%2B%29%5B%22%27%5D%3F%5B%20%5Ct%5D%2A%28%3F%3A%23%5B%5E%5Cr%5Cn%5D%2A%29%3F%5Cr%3F%24&replace=%241%2B&flags=m&label=ESPHome&color=000000&logo=esphome)](https://esphome.io/)
[![Latest firmware release](https://img.shields.io/github/v/release/alidonet/ESPHome-Anenji-Daly?label=Firmware)](https://github.com/alidonet/ESPHome-Anenji-Daly/releases/latest)
<!-- [![Total release downloads](https://img.shields.io/github/downloads/alidonet/ESPHome-Anenji-Daly/total?label=Release%20downloads)](https://github.com/alidonet/ESPHome-Anenji-Daly/releases) -->

[Русский](README.ru.md)

<p align="center"><img src="images/anenji.jpg" alt="Anenji 4.2kW"></p>

This is a Home Assistant / ESPHome project for monitoring the inverter (tested on Anenji 4.2kW) via RS485 port and Daly BMS via BT protocol, as single ESP32 controller.

The inverter firmware has been tested only with the Anenji 4.2 kW. It may also work with Aninerel ANL-4200T-24L-W / ANL-4200T-24L-W-PRO, EASUN/iSolar SMG II, SMG III 6.2 kW 48 V, PowMr POW-HVM5.5K-48V / POW-HVM5.5K-48V-P, Qoltec 53963, and Anenji ANJ-4200W-24V-W-AE, 6200W-WiFi, and 6.2KWT.

## Install and configure

1. Download the firmware from [GitHub Releases](https://github.com/alidonet/ESPHome-Anenji-Daly/releases).
   The firmware targets the classic ESP32 (`esp32dev`, chip revision 3.1 or newer).
   Use the `.factory.bin` image for the first USB flash with [ESPHome Web](https://web.esphome.io/).
2. Configure Wi-Fi over USB with Improv Serial, or connect to the **Anenji Daly Setup**
   access point and enter your Wi-Fi credentials in its captive portal.
3. Open the ESP32's address in a browser. In **Daly setup**, click **Find Daly**.
   Find your Daly by name, MAC address, or signal strength in the list
   and choose its number under **Daly device**.
4. Wait for **Daly setup status** to confirm the saved device. The ESP32 stores the choice
   after receiving telemetry and reconnects on startup. When replacing a BMS, a failed
   connection attempt keeps the previous choice.

The default polling intervals are 30 seconds for Daly and 20 seconds for the inverter.
**Daly telemetry mode** defaults to **80 registers**. Switch to **62 registers**
if basic readings such as battery voltage, current, and state of charge do not
update. Keep **80 registers** if only the board or MOSFET temperature is missing.

Use **Daly poll interval** and **Inverter poll interval** in the web interface
under **Polling**, or in the Gateway settings in Home Assistant. Both offer
5, 10, 15, 20, 30, 45, 60, 90, and 120 seconds. Each selection applies without
a restart and is saved across restarts.


Required:
  - ESP32
  - RS485 to TTL converter (good to have a board with TX/RX leds);
  - RJ45 half-cable or connector



This is the simple schematics:
```
┌───────────┐              ┌────────────────┐           ┌────────────────────┐
│           │              │             GND│<--------->│GND           ESP32 │
│       1 B-│<-----B- ---->│B-   RS485   TXD│---------->│RX2 GPIO17          │
│ RJ45  2 A+│<---- A+ ---->│A+   to TTL  RXD│<----------│TX2 GPIO16          │
│       8   │<--- GND ---->│GND  module  VCC│<--------->│3.3V             VCC│<--5V
│           │              │                │           │                 GND│<--GND
└───────────┘              └────────────────┘           └────────────────────┘
```

## Updating over Wi-Fi

Download `anenji-daly-firmware.ota.bin` from the release. Starting with v1.5.0, the easiest way to update is to open `http://anenji-daly.local/` (or the ESP32's IP address), select the file under **OTA Update**, and click **Update**.

As an alternative, or when upgrading from a firmware version without **OTA Update**, use ESPHome CLI 2026.11 or newer from the same network. Substitute the ESP32's IP address if the hostname does not resolve.

```sh
esphome upload --device anenji-daly.local --file anenji-daly-firmware.ota.bin
```

Use `.factory.bin` for USB installation. OTA uses the prebuilt image directly and requires no YAML or compilation.

## Home Assistant dashboards

The ESPHome integration exposes three devices: **Anenji**, **Daly**, and
**Gateway**. The ESP32 uses the hostname `anenji-daly.local`. Assign each
board a unique ESPHome node name if you install more than one on the same
network. The sample dashboards use the default entity IDs,
such as `sensor.anenji_grid_power` and `sensor.daly_soc`. Advanced settings and
service readings marked disabled by default can be enabled from the entity registry.

The inverter's **Online** badge reflects fresh grid power readings. Grid, load, battery and PV power each become unavailable after three polling intervals without a reading. **PV energy today** uses UTC in the default build and restores a saved total only for the same calendar day. For a custom build, set the `timezone` substitution to your local IANA time zone.

The [inverter view](Hass/inverter.yaml) uses [Sunsynk Power Flow Card](https://github.com/slipx06/sunsynk-power-flow-card),
[Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus), and
[Home Flow Card](https://github.com/flixlix/home-flow-card). The
[Daly view](Hass/bms.yaml) uses [JK BMS Card](https://github.com/Pho3niX90/jk-bms-card).

## License and credits

This project is licensed under the [Apache License, Version 2.0](LICENSE).
The ESPHome inverter configuration is adapted from [syssi/esphome-smg-ii](https://github.com/syssi/esphome-smg-ii),
and Daly support uses [syssi/esphome-daly-bms](https://github.com/syssi/esphome-daly-bms).
Both upstream projects are distributed under Apache-2.0.

## Trademarks

Anenji, DALY, ESPHome, Home Assistant, Bluetooth, and other names and marks
belong to their respective owners. They are used to identify products,
technologies, and compatibility.

This project provides unofficial ESP32 firmware for use with Anenji inverters
and DALY BMS units. It is developed independently of the manufacturers.
