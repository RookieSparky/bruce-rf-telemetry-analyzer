# bruce-rf-telemetry-analyzer
Flipper Zero-inspired ESP32 multi-RF platform running Bruce Firmware. Integrates Sub-GHz CC1101 and 2.4GHz NRF24 modules for wireless spectrum analysis, signal testing, and RF interference/jamming research with buttonless serial WebUI telemetry. Working photos in the READ.me .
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

MIT License
Copyright (c) 2026 RookieSparky
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
   ## Attribution

If you use or adapt this project, attribution to the original
author, RookieSparky, is appreciated.

<img width="1513" height="1172" alt="bruce2" src="https://github.com/user-attachments/assets/efac57a4-de25-420c-9c96-0ab004b6e813" />

<img width="1642" height="1115" alt="bruce" src="https://github.com/user-attachments/assets/f15220c3-9cee-40a2-a894-3513f2d01a49" />

Lithium-ion battery 3.6V - 3.7V with a capacity of 1200mAh , for type of battery is approprite for nrf24 and esp32 module's enoughly current . 


-> KiCad files in the repo, there is their circuit photos : 

<img width="1202" height="572" alt="Ekran görüntüsü 2026-12-11 161938" src="https://github.com/user-attachments/assets/7f77d889-28f3-4b68-b497-79bd5bf21811" />


<img width="1817" height="1120" alt="Ekran görüntüsü 2026-12-11 161021" src="https://github.com/user-attachments/assets/ceac83dd-bdfc-408e-aaa9-198622c708b4" />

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

Working RSSI module cc1101 (real car key test) : 

<p align="center">
  <img src="https://github.com/user-attachments/assets/cd9cd8dd-50fe-4caf-a450-5e7b7ccfb7a4" height="220" alt="RF Telemetry Prototype 1" />
  &nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/936da6d1-c9fc-45da-8a38-2c057390f3e2" height="220" alt="RF Telemetry Prototype 2" />
</p>

software path ; 
Also , can go software branch of this repo and dowloand correct files esp32WROOM or esp32-s3 after uploud code or update code for spesific reason with IDE programs that your specical currently using editor programme for the microcontrollers. Can more easily path;  select the bruce-firmware website link "https://bruce.computer/flasher" and select the esp32 - esp32WROOM32ili9341 and connect your device for upload code to the esp32 . 

Artificial intelligence description: AI assistance was utilized throughout all stages of the project—excluding the initial ideation phase—including the physical integration and coding steps.
```text


for open control center with wifi connection esp32 to IDE APP , serial monitor : webui
