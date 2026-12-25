# Smart electricity meter (DLMS/COSEM over RS485) → Home Assistant (ESPHome)

Reads a **Czech/EU smart electricity meter** (tested with **Sagemcom XT211**, ČEZ/EG.D distribution) via its **RS485
customer interface (DLMS/COSEM push data)** using the ESPHome `dlms_meter` component on an ESP8266.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Electricity meter – what you get
* Import / export power now (W), per phase L1–L3 import and export
* Total import, **VT / NT (high/low tariff)** registers, tariff 3/4, total export to grid (kWh)
* Power limit, active tariff, manufacturer, meter serial number

## Supported meters
The RS485 customer interface is active only on these EG.D meters (per the EG.D document
*"Komunikační rozhraní RS485"* – "RS485 communication interface", 2025): **ZPA AM175**, **Meter & Control ST402D**, **Sagemcom XT211**.
Tested with **Sagemcom XT211** – the meter pushes a DLMS/COSEM frame **every 60 s** (Push setup – On Schedule 2, HAN),
no decryption key needed.

The RS485 port is the **customer interface intended by EG.D for informative reading by the customer** – you don't
need to ask the distributor to enable it (I checked this with EG.D directly; they even sent me the wiring
documentation). Only plug into the customer RJ-12 port, never open the sealed parts of the meter.

![Sagemcom XT211 (EG.D)](docs/meter-front.jpg)

## Meter RS485 port (RJ-12, 6P6C)
The socket is on the **underside of the meter**, accessible without breaking any seal:

![RJ-12 port on the underside](docs/meter-rj12-port.jpg)

| RJ-12 pin | Signal |
|---|---|
| 1 | not connected |
| 2 | not connected |
| **3** | **Data A** |
| **4** | **Data B** |
| 5 | not connected |
| **6** | **Shield (GND)** |

Use a twisted pair for A/B (e.g. one pair of a UTP cable crimped into a 6P6C plug) and connect pin 6 to the
RS485 module GND.

> **Note to the photo below:** my plug is crimped with more wires (all 6 positions), but **only pins 3, 4 and 6 are used**
> (A, B, GND – see the schematic); the other wires are not connected on the ESP side.
> **Wire colours do not matter** – just keep the right order: the wire on RJ-12 pin 3 goes to **A**, pin 4 to **B**
> and pin 6 to **GND** of the MAX3485 module at the other end.

![RJ-12 plug on a UTP cable](docs/rj12-plug.jpg)
![Meter cabinet – the UTP cable leaves the cabinet to the ESP](docs/meter-cabinet.jpg)
*Photo taken during the installation – the UTP cable has just been brought into the meter cabinet (the coil at the bottom) and is **not connected yet**.*

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities and values from my installation.*

## Hardware used
* **ESP8266 NodeMCU**, powered from a USB charger
* **MAX3485 RS485 ↔ TTL module** (3.3 V version of the common MAX485 board) – screw terminal A, B and pins
  `RO RE DE DI` + `VCC GND`; powered from the NodeMCU **3V3**, so all signal levels are 3.3 V (no divider needed)
* RJ-12 (6P) plug + a piece of cable (I used UTP) to the meter's customer port

## Wiring (NodeMCU)
![Wiring schematic](docs/wiring.png)

| Signal | Pin |
|---|---|
| RS485 module RO → ESP RX | GPIO12 (D6) |
| RS485 module DI ← ESP TX | GPIO13 (D7) |
| RS485 DE | GPIO5 (D1) – held low (receive) |
| RS485 /RE | GPIO4 (D2) – inverted, receive enabled |
| MAX3485 terminal A / B, module GND | meter RJ-12 pin 3 / 4 / 6 |
| MAX3485 VCC / GND | NodeMCU 3V3 / G |


## Code
The complete ESPHome firmware is in **[`electricity-meter.yaml`](electricity-meter.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `electricity-meter.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pins / sensor addresses marked in the comments, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## Home Assistant examples
Add the meter to the **Energy dashboard** (Settings → Dashboards → Energy):
* Grid consumption: `sensor.electricity_meter_import_energy_high_tariff` and `sensor.electricity_meter_import_energy_low_tariff`
  (or `sensor.electricity_meter_total_import_energy`)
* Return to grid: `sensor.electricity_meter_total_export_energy`

Net power (positive = import, negative = export) as a template sensor:
```yaml
template:
  - sensor:
      - name: "Grid power"
        unit_of_measurement: W
        device_class: power
        state_class: measurement
        state: >
          {{ states('sensor.electricity_meter_import_power') | float(0)
             - states('sensor.electricity_meter_export_power') | float(0) }}
```
Dashboard card:
```yaml
type: entities
title: Electricity meter
entities:
  - sensor.electricity_meter_import_power
  - sensor.electricity_meter_export_power
  - sensor.electricity_meter_active_tariff
  - sensor.electricity_meter_import_energy_high_tariff
  - sensor.electricity_meter_import_energy_low_tariff
  - sensor.electricity_meter_total_export_energy
```

## Troubleshooting
* **No values** – swap A and B; the meter pushes data only every 60 s, so wait at least a minute.
* **Some values missing** – different meters push different OBIS codes; check the ESPHome log for the received codes.
* Use only the customer RJ-12 port – never open the sealed parts of the meter.

## More projects by OLAF
See **[github.com/Olaf-laboratory](https://github.com/Olaf-laboratory)** – Bosch oven, Samsung washer, AEG dryer, OpenTherm boiler, Tigo, WATTrouter and more.
* [tapo-c200-unbrick-uart-recovery](https://github.com/Olaf-laboratory/tapo-c200-unbrick-uart-recovery) – Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery
* [solax-ev-charger-solar-home-assistant](https://github.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant) – SolaX X3-HAC EV charger – smart solar & off-peak charging (blueprints)
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
