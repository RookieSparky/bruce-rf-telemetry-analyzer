# bruce-rf-telemetry-analyzer

## ESP32-WROOM (Marauder Mini) — Buttonless / Headless Operation

By default, the **Marauder Mini** profile in Bruce Firmware expects 5 active-LOW directional/selection buttons (triggered when pulled to GND). Because **GPIO 34, 35, 36, and 39** on the ESP32-WROOM lack internal pull-up resistors, leaving them floating causes electrical noise to trigger phantom inputs—resulting in continuous menu scrolling and conflicts with **WebUI Navigator** commands.

To operate the board reliably without physical buttons or a joystick and control it directly via the WebUI, all 5 input pins are held constantly `HIGH` using external **10 kΩ pull-up resistors** connected to the **3.3V** rail:

| Function | ESP32-WROOM Pin | Connection |
| :--- | :--- | :--- |
| **Enter / Select** | `GPIO34` | `10 kΩ` resistor → `3.3V` |
| **Up** | `GPIO36 (VP)` | `10 kΩ` resistor → `3.3V` |
| **Down** | `GPIO35` | `10 kΩ` resistor → `3.3V` |
| **Right** | `GPIO39 (VN)` | `10 kΩ` resistor → `3.3V` |
| **Left / Back** | `GPIO13` | `10 kΩ` resistor → `3.3V` |

> **Note:** The 3.3V ends of the resistors can share a common rail, but each GPIO pin must have its own separate resistor. Never connect these pins to 5V.
## Starting & Verifying WebUI via Serial Monitor

When operating headless (without physical buttons or a display), you can start and verify the Bruce WebUI directly over USB using the Arduino IDE Serial Monitor (or PlatformIO Monitor):

1. Connect the ESP32 to your PC via USB and open the **Serial Monitor**.
2. Set the baud rate to **`115200`** and line ending to **`New Line`** (required for Bruce CLI commands to register).
3. Send the following commands **one by one** (not on the same line):

   

<img width="1513" height="1172" alt="bruce2" src="https://github.com/user-attachments/assets/efac57a4-de25-420c-9c96-0ab004b6e813" />

<img width="1642" height="1115" alt="bruce" src="https://github.com/user-attachments/assets/f15220c3-9cee-40a2-a894-3513f2d01a49" />


## References & Acknowledgments

This project relies on the following open-source firmware and hardware ecosystems:

* **[Bruce Firmware](https://github.com/BruceDevices/firmware)** – The core firmware powering this setup. You can also install it directly using the official **[Bruce Web Flasher](https://bruce.computer/flasher)**.
* **[Espressif Systems](https://www.espressif.com/)** – For the ESP32 microcontroller platform and the [ESP32 Arduino / ESP-IDF](https://github.com/espressif) development ecosystem.
<p align="center">
  <img width="45%" alt="bruce4" src="https://github.com/user-attachments/assets/420a985f-fb87-4723-b088-4cb8b821260a" />
  <img width="45%" alt="bruce 3" src="https://github.com/user-attachments/assets/37529a6d-02aa-4b4e-922e-f10207c8671b" />
</p>

> [!WARNING]
> **Research and educational purposes only.**
>
> This repository documents how instruction hierarchies, persona framing, prompt conflicts, and policy overrides can affect model behavior. These techniques are also useful to researchers and developers studying how to make AI systems more resistant to prompt injection and instruction manipulation.
>
> Do not use this material to harm others, bypass applicable laws, or violate the terms of service of a platform or model provider.


<img width="335" height="163" alt="Screenshot 2026-12-11 at 03 59 03" src="https://github.com/user-attachments/assets/b0f2b413-877a-4e59-842d-13f22814e499" />

<img width="392" height="247" alt="Screenshot 2026-12-11 at 04 00 14" src="https://github.com/user-attachments/assets/433572de-2e79-4013-b364-616ff70b26d4" />

<img width="939" height="445" alt="Screenshot 2026-12-11 at 03 58 15" src="https://github.com/user-attachments/assets/ce17c8b5-1e69-424e-862f-5da5880abfdc" />


  <p align="center">
  <img src="https://github.com/user-attachments/assets/b0f2b413-877a-4e59-842d-13f22814e499" width="32%" alt="Screenshot 1" />
  <img src="https://github.com/user-attachments/assets/433572de-2e79-4013-b364-616ff70b26d4" width="32%" alt="Screenshot 2" />
  <img src="https://github.com/user-attachments/assets/ce17c8b5-1e69-424e-862f-5da5880abfdc" width="32%" alt="Screenshot 3" />
</p>

```text


webui
