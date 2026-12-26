# Iron Man OLED Landing 🦾

A 37-frame Iron Man landing animation on a 128×64 OLED, driven by an ESP32.

![Demo](demo.jpg)

## Hardware
- Classic ESP32 board
- 1.3" 128×64 I2C OLED (SH1106)
- Jumper wires

## Wiring
| OLED | ESP32 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

## How to run
1. Install **U8g2** from the Arduino Library Manager.
2. Open `IronManLanding.ino`.
3. Select your ESP32 board and port, then upload.

## Status
Hardware testing pending.

## Credits
Fan project. Iron Man belongs to Marvel.
