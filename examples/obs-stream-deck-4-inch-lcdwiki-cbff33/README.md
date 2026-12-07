# OBS Stream Deck - 4 inch LCDWIKI

*the OBS StreamDeck redone for a larger screen 4 inch capacitive.*

![OBS Stream Deck - 4 inch LCDWIKI, Deck](screens/01-deck.png)

the OBS StreamDeck redone for a larger screen 4 inch capacitive.

## Hardware and build

- **Board:** [LCDWIKI 4.0" ESP32-S3 (ES3C40P)](https://lcdwizard.com/boards/lcdwiki-es3c40p)
- **MCU:** ESP32-S3
- **Display:** ST7796 / ST7796S 320 x 480, FT6236 / FT6336U touch
- **Graphics library:** GFX Library for Arduino
- **LVGL:** 9
- **Exports to:** Arduino (C++)
- **Peripherals:** SD card (SDMMC, 4-bit), NeoPixel string (WS2812 / SK6812)
- **Libraries:** lvgl, ESP8266Audio, GFX Library for Arduino, Adafruit NeoPixel
- **Screens:** 2

## Open it

1. Open the designer: https://app.lcdwizard.com/app (nothing to install, no account needed).
2. **File > Open project file** and choose `design.json` from this folder.
3. Change what you like, then **Export code** for a project that builds for the board.

Or open a copy straight from the gallery: https://lcdwizard.com/p/obs-stream-deck-4-inch-lcdwiki-cbff33

## Screens

### Deck

![Deck](screens/01-deck.png)

### Keys

![Keys](screens/02-keys.png)


## Artwork

The images this design uses, as the original files. They are also inside `design.json`, so the design opens without them.

- [`assets/deck-bg.png`](assets/deck-bg.png) - 480 x 320
