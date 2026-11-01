# Blocky Pixel-art Radio for the Cheap Yellow Display

*An internet radio drawn like a game's item window, for the original ESP32-2432S028R. It plays through the board's own speaker connector, and Wi-Fi is set up from a phone. Free to build, with a step-by-step tutorial.*

![Blocky Pixel-art Radio for the Cheap Yellow Display, Radio](screens/01-radio.png)

An internet radio for the original Cheap Yellow Display (the Sunton ESP32-2432S028R), drawn in chunky pixel art like an item window from a blocky building game.

The disc in the big slot shows while a station plays, and the purple tooltip names the station, its genre and the track. Five hearts are the volume. Slide a finger along them, or press VOL - and +. The green bar is the sound level. Under it are play, previous and next, and a Wi-Fi slot that opens the screen for setting up Wi-Fi. Along the bottom, eight coloured discs are eight stations, and the one playing has a white frame. Wi-Fi is set up from a phone, so the board never needs a keyboard.

It plays through the board's own speaker connector. A version that played to a Bluetooth speaker was made too, and on a real CYD it ran out of memory, because Wi-Fi and Bluetooth Classic together need more than a classic ESP32 without PSRAM has. Playing to a Bluetooth speaker needs a classic ESP32 with PSRAM, a WROVER module.

Every picture is ordinary artwork with widgets over it, so every part can be found and changed in the designer. Nothing in it is part of Pro. It is free to open, change, and generate.

The step-by-step tutorial that builds it from an empty designer is at https://lcdwizard.com/docs/tutorial-blocky-radio. A ready-made image to flash is coming soon.

It is an Arduino export for the ESP32. It has been compiled for the board, and it has not yet run on one.

## Hardware and build

- **Board:** [ESP32-2432S028R "Cheap Yellow Display"](https://lcdwizard.com/boards/cyd-2432s028r)
- **MCU:** ESP32 (WROOM / WROVER)
- **Display:** ILI9341 320 x 240, XPT2046 touch
- **Graphics library:** TFT_eSPI
- **LVGL:** 9
- **Exports to:** Arduino (C++)
- **Libraries:** lvgl, ESP8266Audio, TFT_eSPI
- **Screens:** 3

## Open it

1. Open the designer: https://app.lcdwizard.com/app (nothing to install, no account needed).
2. **File > Open project file** and choose `design.json` from this folder.
3. Change what you like, then **Export code** for a project that builds for the board.

Or open a copy straight from the gallery: https://lcdwizard.com/p/blocky-pixel-radio-cyd

## Screens

### Radio

![Radio](screens/01-radio.png)

### Stations

![Stations](screens/02-stations.png)

### Join

![Join](screens/03-join.png)


## Artwork

The images this design uses, as the original files. They are also inside `design.json`, so the design opens without them.

- [`assets/inv-main.png`](assets/inv-main.png) - 320 x 240
- [`assets/inv-second.png`](assets/inv-second.png) - 320 x 240
- [`assets/inv-disc.png`](assets/inv-disc.png) - 64 x 64
- [`assets/inv-frame.png`](assets/inv-frame.png) - 40 x 40
- [`assets/inv-stop.png`](assets/inv-stop.png) - 36 x 36
- [`assets/inv-gaps.png`](assets/inv-gaps.png) - 292 x 6
- [`assets/heart.png`](assets/heart.png) - 18 x 16
- [`assets/heart-half.png`](assets/heart-half.png) - 18 x 16
