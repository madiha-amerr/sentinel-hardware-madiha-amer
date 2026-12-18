# SENTINEL: Smart Lock & Security System — Hardware Build

**Student:** Madiha Amer (Roll No. 2600809)  
**Role:** Hardware Lead & System Assembler  
**Course:** ICT-Enabled Mechatronic Systems (Fall 2026)  
**University:** Air University, Islamabad  
**Supervisor:** Sir Umer Farooq  

---

## Project Overview
SENTINEL is an offline-first ESP32-S3 smart lock and security system hosting a local Wi-Fi SoftAP (`SENTINEL_WiFi`) at `http://192.168.4.1`. It features `4x4` keypad PIN entry (`1234#`), Admin override (`9999#`), remote web unlock, a 5.0-second auto re-lock, and a 3-wrong-PIN configurable intrusion alarm (Physical, Silent, or Both).

## My Individual Contribution
* Assembled the physical prototype on an 830-point solderless breadboard and wooden demonstration tray.
* Wired all peripherals cleanly to the **ESP32-S3 N16R8 left header** (GPIOs `3–14` and `46`).
* Connected the `4x4` keypad, SG90 micro servo, `0.96"` SSD1306 I2C OLED, and Red/Green status LEDs with `220–330 Ω` resistors.
* Soldered the external DC adapter to the LM2596 buck converter (`IN+`/`IN-`) and calibrated the servo rail to **5.00 V DC ± 0.05 V** with a multimeter to stop brownout resets.
* Authored **1,692 words** of the project report (light blue color-coded).

## ESP32-S3 Pinout
| Component | ESP32-S3 Pin | Power |
| :--- | :--- | :--- |
| **4x4 Keypad (Rows)** | GPIO 4, 5, 6, 7 | Passive |
| **4x4 Keypad (Cols)** | GPIO 10, 11, 12, 13 | Passive |
| **0.96" SSD1306 OLED** | SDA: 8, SCL: 9 | ESP32 `3V3` & `GND` |
| **SG90 Micro Servo** | GPIO 14 (PWM) | LM2596 `OUT+` (5.0 V) |
| **Red LED** | GPIO 3 | `220–330 Ω` resistor to GND |
| **Green LED** | GPIO 46 | `220–330 Ω` resistor to GND |

## Links & Report
* **Full Project Report (PDF):** [Open Report](SENTINAL-CEA ICT Project-Complete Report.pdf)
* **Live Showcase Website:** https://sentinel-netlify-site.netlify.app/
```[cite: 42, 43, 53, 54, 78, 80]


