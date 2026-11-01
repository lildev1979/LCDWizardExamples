# Hello LCD for ESP-IDF

*The starter as an ESP-IDF project in C: a dial, a readout and a button on a Cheap Yellow Display.*

![Hello LCD for ESP-IDF, Screen1](screens/01-screen1.png)

The starting point for ESP-IDF on a Cheap Yellow Display.

It is the same design as Hello LCD. A slider drives the arc and the number above it through a widget-to-widget binding, and the button writes a new caption into the status label. No sensors and no wiring, and you can press Play in the designer to try it without flashing anything.

Exported, it is an idf.py project in C with nothing of Arduino in it. main.c drives the ILI9341 through esp_lcd and Espressif's own component for that panel, reads the XPT2046 touch panel itself, and runs LVGL in a task of its own. The screens are the same files the Arduino export writes, and ui_events.c is where your own code goes.

The first time it starts it asks you to touch a few crosses to calibrate the touch panel, and keeps the result on the board.

Set the target to esp32, then build and flash with idf.py. The README in the project says how, and how to build it with PlatformIO instead.

## Hardware and build

- **Board:** [ESP32-2432S028R "Cheap Yellow Display"](https://lcdwizard.com/boards/cyd-2432s028r)
- **MCU:** ESP32 (WROOM / WROVER)
- **Display:** ILI9341 320 x 240, XPT2046 touch
- **Graphics library:** esp_lcd (ESP-IDF)
- **LVGL:** 9
- **Exports to:** ESP-IDF (C)
- **Screens:** 1

## Open it

1. Open the designer: https://app.lcdwizard.com/app (nothing to install, no account needed).
2. **File > Open project file** and choose `design.json` from this folder.
3. Change what you like, then **Export code** for a project that builds for the board.

Or open a copy straight from the gallery: https://lcdwizard.com/p/hello-cyd-espidf
