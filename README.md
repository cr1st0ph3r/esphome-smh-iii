# esphome-easun-smh-iii

ESPHome configuration to monitor an **EASUN SMH III** hybrid solar inverter via RS232 and integrate it into Home Assistant.

> **Note:** Unlike the EASUN SMG II series (which uses Modbus RTU), the **EASUN SMH III** speaks the native **Voltronic / Axpert PIP** protocol at `2400` baud. This configuration uses ESPHome's built-in `pipsolar` component rather than `modbus_controller`.

## Supported Devices

* **EASUN SMH III** (tested on 24V / 8S LiFePO4 setup)
* Other Voltronic / Axpert PIP-compatible inverters using the standard RS232 (`2400` baud) interface

## Features

* **Grid & AC Output Monitoring:** Grid voltage/frequency, AC output voltage/frequency, active power (W), apparent power (VA), and load percentage.
* **PV / Solar Monitoring:** PV array input voltage, MPPT input power, battery charging current from PV, calculated high-voltage array current, and daily cumulative PV energy yield (`Wh`).
* **Battery Telemetry & Custom LiFePO4 Calculations:**
  * Native battery voltage, state of charge (SoC), charging current, and discharge current.
  * **Real Battery State of Charge (`%`):** Custom voltage-to-SoC lookup curve calibrated for an **8S LiFePO4** battery bank (`20.0V` – `27.2V`), bypassing inaccurate inverter voltage guesses.
  * **Charge / Discharge Power & Energy:** Real-time charge/discharge wattage (`W`), daily charged/discharged energy (`Wh`), and persistent energy discharged since the last charging cycle (survives ESP32 reboots).
* **System Status:** Inverter heatsink temperature (`°C`) and operational mode (`Line`, `Battery`, `Standby`, `Fault`, etc.).

## Hardware Requirements

* **ESP32 Development Board** (configured for `esp32` using the `esp-idf` framework)
* **RS232-to-TTL Converter Module** (e.g., `MAX3232` / `MAX3232CSE` compatible with 3.3V logic)
* **Inverter Communication Cable:** Standard RJ45 Ethernet cable (cut in half)
* Jumper wires

## Wiring & Schematics

The ESP32 communicates with the MAX3232 module over Hardware `UART2` (`GPIO17` TX, `GPIO16` RX) at **2400 baud**.

```
┌─────────────┐       ┌──────────────┐       ┌─────────────┐
│             │       │              │       │             │
│             │<--RX--│              │<--TX--│ GPIO17 (TX) │
│ EASUN       │       │   MAX3232    │       │             │
│ SMH III     │--TX-->│ RS232-to-TTL │--RX-->│ GPIO16 (RX) │
│ (RS232)     │       │              │       │   ESP32     │
│             │--GND--│              │--GND--│ GND         │
│             │       │              │<-3.3V-│ 3V3         │
└─────────────┘       └──────────────┘       └─────────────┘
```

### ESP32 to MAX3232 Pinout

| MAX3232 Pin | ESP32 Pin | Notes |
| :--- | :--- | :--- |
| `VCC` | `3V3` | Use 3.3V to match ESP32 logic levels |
| `GND` | `GND` | Common ground |
| `TXD` (or `DIN1`) | `GPIO17` | ESP32 `tx_pin` |
| `RXD` (or `ROUT1`) | `GPIO16` | ESP32 `rx_pin` |

### Inverter RJ45 Pinout Variations

Depending on the specific hardware sub-model/revision of your inverter, the manufacturer uses different RJ45 pinouts for **RS232** (`-01` through `-06`) and **RS485** (`-50` through `-53`).

> **⚠️ WARNING — Do NOT connect `VCC`:** The `VCC` pins on the inverter's RJ45 port typically output **12V** (used to power external Wi-Fi dongles). Leave `VCC` disconnected (`NC`) when wiring to your MAX3232, or you will damage your converter and ESP32! Power your MAX3232 strictly from the ESP32's `3V3` pin.

#### Interface Sub-Models & Pin Definitions
To find which variation your inverter is, if it was provided with the wifi dongle (called RWB1), you can look into its label as it contains the variation printed on it:

![Wiring Setup](images/RWB1.png)

| Sub-Model | Interface | PIN 1 | PIN 2 | PIN 3 | PIN 4 | PIN 5 | PIN 6 | PIN 7 | PIN 8 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **-01** | **RS232** | `RXD` | `TXD` | `VCC` | *NC* | *NC* | *NC* | *NC* | `GND` |
| **-02** | **RS232** | `TXD` | `RXD` | `VCC` | *NC* | *NC* | *NC* | *NC* | `GND` |
| **-03** | **RS232** | `TXD` | `RXD` | *NC* | `VCC` | *NC* | *NC* | *NC* | `GND` |
| **-04** | **RS232** | `RXD` | `TXD` | *NC* | `VCC` | *NC* | *NC* | *NC* | `GND` |
| **-05** | **RS232** | `RXD` | `GND` | `TXD` | `VCC` | *NC* | *NC* | *NC* | *NC* |
| **-06** | **RS232** | *NC* | `VCC` | `RXD` | *NC* | `GND` | `TXD` | *NC* | *NC* |
| **-50** | RS485 | `GND` | `GND` | `RS485 B-` | `VCC` | `VCC` | `RS485 A+` | *NC* | *NC* |
| **-51** | RS485 | `RS485 A+` | `RS485 B-` | *NC* | `VCC` | *NC* | *NC* | *NC* | `GND` |
| **-52** | RS485 | `VCC` | `GND` | *NC* | *NC* | *NC* | *NC* | `RS485 A+` | `RS485 B-` |
| **-53** | RS485 | `RS485 B-` | `RS485 A+` | *NC* | `VCC` | *NC* | *NC* | *NC* | `GND` |

*(Note: This configuration uses **RS232**. If your inverter only exposes an RS485 sub-model `-50` to `-53`, you will need a MAX485 transceiver and Modbus configuration instead.)*

#### Standard T-568B Ethernet Wire Color Reference

If you cut a standard Ethernet cable in half, use this table to identify each RJ45 pin by wire color:

| RJ45 Pin | T-568B Wire Color |
| :--- | :--- |
| **PIN 1** | White / Orange |
| **PIN 2** | Orange |
| **PIN 3** | White / Green |
| **PIN 4** | Blue |
| **PIN 5** | White / Blue |
| **PIN 6** | Green |
| **PIN 7** | White / Brown |
| **PIN 8** | Brown |

> **Tip:** Remember that serial connections cross over: connect the inverter's **`TXD`** pin to the MAX3232's **`RX`** (`RIN1`), and the inverter's **`RXD`** pin to the MAX3232's **`TX`** (`DOUT1`).

## Installation

1. **Install ESPHome** (or open the ESPHome Dashboard in Home Assistant):
   ```bash
   pip install esphome
   ```

2. **Clone this repository:**
   ```bash
   git clone https://github.com/cr1st0ph3r/esphome-smh-iii.git
   cd esphome-smh-iii
   ```

3. **Create a `secrets.yaml` file** with your Wi-Fi credentials:
   ```yaml
   wifi_ssid: "YOUR_WIFI_SSID"
   wifi_password: "YOUR_WIFI_PASSWORD"
   ```

4. **Customize for your battery (Optional):**
   * The `Real Battery State of Charge` sensor in `SMHIII.yaml` is configured with a voltage curve for a **24V (8S) LiFePO4** battery. If you use a 48V (16S) or Lead-Acid battery, adjust the voltage values in the `curve` lookup table accordingly.

5. **Compile and flash to your ESP32:**
   ```bash
   esphome run SMHIII.yaml
   ```

6. **Add to Home Assistant:**
   * Once flashed and connected to Wi-Fi, Home Assistant will automatically discover the **EASun SMH III** device under **Settings → Devices & Services → ESPHome**.

## Troubleshooting

* **No data / `nan` values in Home Assistant:**
  * Check which sub-model pinout (`-01` through `-06`) matches your inverter. Swapping `TXD` and `RXD` on the RS232 side is the most common issue (and completely safe to test as long as `VCC` is disconnected).
  * Ensure `baud_rate` is set to `2400`.
  * Check the ESPHome logs (`logger` is set to `VERBOSE` for `pipsolar` and `uart` in `SMHIII.yaml`) to see if raw `QPIGS` / `QMOD` responses are being received from the inverter. Once everything works smoothly, you can change `logger` level to `INFO` or `DEBUG` to reduce log noise.

## Credits & Acknowledgments

* Inspired by [syssi/esphome-smg-ii](https://github.com/syssi/esphome-smg-ii) for documentation structure and hardware troubleshooting insights.
* Built using the native [ESPHome `pipsolar` component](https://esphome.io/components/pipsolar.html).

## References

* https://powerforum.co.za/topic/11341-i-want-to-know-protocol-used-in-isolar-smg-ii-5kw/
