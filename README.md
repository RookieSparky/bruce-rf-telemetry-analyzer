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
