# Smart electricity meter (DLMS/COSEM over RS485) + water meter pulse counter – ESPHome

Reads a **Czech/EU smart electricity meter** (tested with **Sagemcom XT211**, ČEZ/EG.D distribution) via its **RS485
customer interface (DLMS/COSEM push data)** using the ESPHome `dlms_meter` component, and counts a **water meter**
reed pulse output on the same ESP8266.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Electricity meter – what you get
* Import / export power now (W), per phase L1–L3 import and export
* Total import, **VT / NT (high/low tariff)** registers, tariff 3/4, total export to grid (kWh)
* Power limit, active tariff, manufacturer, meter serial number

## Water meter
* Reed contact between **RX (GPIO3)** and GND, 1 pulse = 10 l
* **Reading counted in the ESP and stored in flash** (max. 15 min of pulses lost on power failure) – survives Wi-Fi/HA outages
* Correct the reading with the number entity "Vodoměr - nastavit stav"; on boot it can take over the HA helper
  `input_number.water_meter_m3` (adapt or remove)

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

## Wiring (NodeMCU)
| Signal | Pin |
|---|---|
| RS485 module RO → ESP RX | GPIO12 (D6) |
| RS485 module DI ← ESP TX | GPIO13 (D7) |
| RS485 DE | GPIO5 (D1) – held low (receive) |
| RS485 /RE | GPIO4 (D2) – inverted, receive enabled |
| RS485 A / B / GND | meter RJ-12 pin 3 / 4 / 6 |
| Water meter reed | GPIO3 (RX) + GND, internal pull-up |

UART0 logging is disabled (`baud_rate: 0`) because RX is used for the water meter – logs go over Wi-Fi.
Entity names are in Czech.

## More projects by ZetorX
See **[github.com/HonzaZerak](https://github.com/HonzaZerak)** – Bosch oven, Samsung washer, AEG dryer, OpenTherm boiler, Tigo, WATTrouter and more.

## Author

**ZetorX** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).

---
### 🇨🇿 Česky
Čtení chytrého elektroměru (Sagemcom XT211, rozhraní RS485 DLMS/COSEM – VT/NT, výkon po fázích, přetoky) a vodoměru (pulzy, stav uložený v ESP) jedním ESP8266.
