# esphome-powerpal

Custom ESPHome firmware for an ESP32-WROOM-32 that:

1. Acts as a **generic Bluetooth proxy** for Home Assistant (passes through all
   nearby BLE advertisements).
2. Reads a **Powerpal** energy meter directly over BLE using the
   [WeekendWarrior1/powerpal_ble](https://github.com/WeekendWarrior1/powerpal_ble)
   external component, exposing power / daily energy / total energy / battery
   as native ESPHome sensors.

Both run on the same ESP32 in the same firmware — the chip can scan/advertise
while it has a persistent connection to the Powerpal.

## Hardware

- ESP32-WROOM-32 dev board (CP2102 USB-UART variant)
- Placed within BLE range of your electricity meter

## Setup

1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in the real values.
   Get the Powerpal MAC and pairing code from the official Powerpal app
   (settings → device info).
2. Install ESPHome locally or run via the official Docker image:
   ```
   docker run --rm -v "${PWD}":/config -it ghcr.io/esphome/esphome \
     run bluetooth-proxy-058564.yaml
   ```
3. First flash is over USB; subsequent updates are OTA over WiFi.
4. In Home Assistant: Settings → Devices & Services. The ESPHome integration
   auto-discovers the device via mDNS. Click **CONFIGURE**, paste the
   `api_encryption_key` from `secrets.yaml`, and the Powerpal sensors appear.

## Files

| File | Purpose |
|---|---|
| `bluetooth-proxy-058564.yaml` | ESPHome firmware definition |
| `secrets.yaml.example` | Template for the gitignored secrets file |
| `.gitignore` | Excludes `secrets.yaml`, build dirs, binaries |
