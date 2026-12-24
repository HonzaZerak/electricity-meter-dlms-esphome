# Smart electricity meter (DLMS/COSEM over RS485) → Home Assistant – ESPHome

Reads a **Czech/EU smart electricity meter** (tested with **Sagemcom XT211**, ČEZ/EG.D distribution) via its **RS485
customer interface (DLMS/COSEM push data)** using the ESPHome `dlms_meter` component on an ESP8266.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Electricity meter – what you get
* Import / export power now (W), per phase L1–L3 import and export
* Total import, **VT / NT (high/low tariff)** registers, tariff 3/4, total export to grid (kWh)
* Power limit, active tariff, manufacturer, meter serial number

## Supported meters
The RS485 customer interface is active only on these EG.D meters (per the EG.D document
*"Komunikační rozhraní RS485"*, 2025): **ZPA AM175**, **Meter & Control ST402D**, **Sagemcom XT211**.
Tested with **Sagemcom XT211** – the meter pushes a DLMS/COSEM frame **every 60 s** (Push setup – On Schedule 2, HAN),
no request or decryption key needed.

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

![RJ-12 plug on a UTP cable](docs/rj12-plug.jpg)
![Meter cabinet – the UTP cable leaves the cabinet to the ESP](docs/meter-cabinet.jpg)

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities from my installation (entity names in Czech).*

## Hardware used
* **ESP8266 NodeMCU**, powered from a USB charger
* **MAX485 RS485 ↔ TTL module** – the common blue board with a green 2-pin screw terminal (A, B) and the pins
  `RO RE DE DI` + `VCC GND` (~1 €)
* RJ-12 (6P) plug + a piece of cable (I used UTP) to the meter's customer port

Note: the MAX485 is a 5 V chip. If you power it from 5 V, its RO output is 5 V too – the ESP8266 usually copes,
but the cleaner way is a simple divider on RO (or a 3.3 V MAX3485 module).

## Wiring (NodeMCU)
| Signal | Pin |
|---|---|
| RS485 module RO → ESP RX | GPIO12 (D6) |
| RS485 module DI ← ESP TX | GPIO13 (D7) |
| RS485 DE | GPIO5 (D1) – held low (receive) |
| RS485 /RE | GPIO4 (D2) – inverted, receive enabled |
| MAX485 terminal A / B, module GND | meter RJ-12 pin 3 / 4 / 6 |
| MAX485 VCC / GND | NodeMCU power (see note above) / G |

Entity names are in Czech.

## Code
The complete ESPHome firmware is in **[`electricity-meter.yaml`](electricity-meter.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `electricity-meter.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pins / sensor addresses marked in the comments, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## More projects by ZetorX
See **[github.com/HonzaZerak](https://github.com/HonzaZerak)** – Bosch oven, Samsung washer, AEG dryer, OpenTherm boiler, Tigo, WATTrouter and more.

## Author

**ZetorX** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).

---
### 🇨🇿 Česky
Čtení chytrého elektroměru EG.D (Sagemcom XT211, rozhraní RS485 DLMS/COSEM na zásuvce RJ-12 – VT/NT, výkon po fázích, přetoky) přes ESP8266.
