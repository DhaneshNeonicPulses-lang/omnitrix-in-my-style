# Electronics

## Pin map (ESP32-C3 Super Mini)

From the firmware sketch.

| Function | GPIO | Notes |
| --- | --- | --- |
| OLED SDA | 8 | I2C, address 0x3C |
| OLED SCL | 9 | I2C |
| Hall sensor H1 | 1 | A3144 |
| Hall sensor H2 | 2 | A3144 |
| Hall sensor H3 | 3 | A3144 |
| Button A | 6 | Side button |
| Button B | 5 | Side button |
| Button C | 7 | TODO: describe what this button does |
| LED "transform" | 20 | PWM |
| LED "recharge" | 21 | PWM |
| Buzzer | none | Not fitted (`BUZZER_PIN = -1`) |

Holding A+B for 5 seconds sleeps or wakes the watch.

## Hall sensors and magnets

- 3 × A3144, placed on a circle 120° apart.
- Neodymium magnets, 3 mm diameter × 2 mm thick, in the dial. TODO: magnet count and polarity.
- The sensors read the dial rotation.

## Power

- LiPo battery (under 40×40 mm; a 480 mAh cell was used) wired directly to the TP4056 charging module.
- A slide switch connects the battery to the ESP32.

