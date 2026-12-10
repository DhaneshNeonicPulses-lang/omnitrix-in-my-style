# Omnitrix in My Style

A wearable, Omnitrix-inspired electronic prop. Turn the dial and an animated OLED shows alien symbols and robo-eyes animations. Three Hall-effect sensors read the dial rotation, and the whole thing runs from a small LiPo battery inside a custom 3D-printed case.

**Build video:** [I built an Omnitrix! — In my style](https://youtu.be/kFJVfIHS04M)
**Channel:** [Neonic Pulses on YouTube](https://www.youtube.com/@Neonicpulses22125) | Instagram [@neonicpulses](https://www.instagram.com/neonicpulses)

> This is an unofficial fan project. It is not affiliated with, endorsed by, or connected to the owners of *Ben 10* or the Omnitrix. See [Disclaimer](#disclaimer).

## How it works

- **Dial sensing:** Three A3144 Hall-effect sensors sit on a circle, 120° apart. Small neodymium magnets (3 mm diameter × 2 mm thick) in the dial pass over them, and the ESP32-C3 reads the three sensor states to work out how far the dial has been turned.
- **Display:** A 0.96" 128×64 OLED (SSD1306, I2C) shows alien bitmaps and animated eyes using the [FluxGarage RoboEyes](https://github.com/FluxGarage/RoboEyes) library.
- **Controls:** Side buttons A and B, plus a third button (C). Holding A+B for 5 seconds puts the watch to sleep or wakes it.
- **Power:** A LiPo battery charged through a TP4056 module. A slide switch connects the battery to the ESP32.

## Parts list

| # | Part | Notes |
| --- | --- | --- |
| 1 | 0.96" OLED display | 128×64, I2C |
| 2 | ESP32-C3 Super Mini | Controller |
| 3 | TP4056 charging module | Wired directly to the battery |
| 4 | LiPo battery | Any LiPo under 40×40 mm; a 480 mAh cell was used |
| 5 | RGB LED | See the TODO in [electronics](electronics/README.md) |
| 6 | A3144 Hall-effect sensor × 3 | Dial rotation sensing |
| 7 | Slide switch | Battery to ESP32 power |
| 8 | Push button | See the TODO in [electronics](electronics/README.md) |
| 9 | Neodymium magnets | 3 mm diameter × 2 mm thick; count TODO |

## Repository layout

```text
README.md
LICENSE
electronics/   Pin map, power wiring, parts notes
firmware/      Sketch libraries and where to get the code
prints/        STL parts list and assembly notes
```

## Files (firmware and STLs)

The ESP32-C3 Super Mini sketch and the STL files are in the creator's shared Drive folder:

**[Google Drive: code and STL files](https://drive.google.com/drive/folders/1sCtKMFOPWqWI0uUdDQVF7V5lCPNvraLK)**

## Quick start

1. Print the parts listed in [prints/README.md](prints/README.md) (default Ender 3 settings).
2. Wire the electronics following [electronics/README.md](electronics/README.md).
3. Install the libraries in [firmware/README.md](firmware/README.md), open the sketch from the Drive folder, select the ESP32-C3 board, and upload.
4. Assemble the case following the notes in [prints/README.md](prints/README.md).

## Credits

- Build, design, and code: **Neonic Pulses**
- Eye animations: [FluxGarage RoboEyes](https://github.com/FluxGarage/RoboEyes) by FluxGarage. His video: *#2 - Getting Started With the Free Robo Eyes Library*.

## Disclaimer

This is an unofficial fan-made project. *Ben 10* and the Omnitrix are the property of their respective rights holders. The alien images used on the display were sourced online and converted to bitmaps with image2cpp; they remain the property of their owners and are **not** covered by this repository's MIT license.

## License

Code, documentation, and original models in this repository are released under the [MIT License](LICENSE).
