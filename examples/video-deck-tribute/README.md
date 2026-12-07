# Video Deck: a tribute to Volos

*A video player for the Waveshare ESP32-P4 4.3" in Volos Projects' style: a library of clips from flash, the web, the SD card and cameras, his crest animated over the picture, keys and a seek bar over the video, a spectrum of the sound, an FPS gauge and a volume dial. Double tap for full screen.*

![Video Deck: a tribute to Volos, Deck](screens/01-deck.png)

Smooth video (but not as smooth as Volos) on the Waveshare ESP32-P4 4.3": flash, SD card, web, RTSP and MJPEG, with a library and a spectrum. The keys, seek bar and title sit over the moving picture and hide when you tap Hide; his crest stays up, animated. Double tap the video for full screen, paused or playing. Featuring a clip of Volos Projects' LCD Wizard workflow, with thanks for everything he's built with it. Press Play to start. Older 4.3 boards (chip before v3.0): set Hardware > Board > Chip revision to "Before v3.0" before exporting.

## Hardware and build

- **Board:** [Waveshare ESP32-P4-WIFI6-Touch-LCD-4.3](https://lcdwizard.com/boards/waveshare-p4-wifi6-touch-lcd-43)
- **MCU:** ESP32-P4
- **Display:** ST7701 (MIPI-DSI) 480 x 800, GT911 touch
- **Graphics library:** GFX Library for Arduino
- **LVGL:** 9
- **Exports to:** Arduino (C++)
- **Peripherals:** SD card (SDMMC, 4-bit), Wi-Fi co-processor (ESP32-C6 on SDIO, ESP-Hosted)
- **Libraries:** lvgl, ESP8266Audio, GFX Library for Arduino
- **Screens:** 2

## Open it

1. Open the designer: https://app.lcdwizard.com/app (nothing to install, no account needed).
2. **File > Open project file** and choose `design.json` from this folder.
3. Change what you like, then **Export code** for a project that builds for the board.

Or open a copy straight from the gallery: https://lcdwizard.com/p/video-deck-tribute

## Screens

### Deck

![Deck](screens/01-deck.png)

### Network

![Network](screens/02-network.png)


## Artwork

The images this design uses, as the original files. They are also inside `design.json`, so the design opens without them.

- [`assets/crest.png`](assets/crest.png) - 300 x 46
- [`assets/crest-intro-01.png`](assets/crest-intro-01.png) - 300 x 46
- [`assets/crest-intro-02.png`](assets/crest-intro-02.png) - 300 x 46
- [`assets/crest-intro-03.png`](assets/crest-intro-03.png) - 300 x 46
- [`assets/crest-intro-04.png`](assets/crest-intro-04.png) - 300 x 46
- [`assets/crest-intro-05.png`](assets/crest-intro-05.png) - 300 x 46
- [`assets/crest-intro-06.png`](assets/crest-intro-06.png) - 300 x 46
- [`assets/crest-intro-07.png`](assets/crest-intro-07.png) - 300 x 46
- [`assets/crest-intro-08.png`](assets/crest-intro-08.png) - 300 x 46
- [`assets/crest-intro-09.png`](assets/crest-intro-09.png) - 300 x 46
- [`assets/crest-intro-10.png`](assets/crest-intro-10.png) - 300 x 46
- [`assets/crest-intro-11.png`](assets/crest-intro-11.png) - 300 x 46
- [`assets/crest-intro-12.png`](assets/crest-intro-12.png) - 300 x 46
- [`assets/crest-intro-13.png`](assets/crest-intro-13.png) - 300 x 46
- [`assets/crest-intro-14.png`](assets/crest-intro-14.png) - 300 x 46
- [`assets/crest-shine-01.png`](assets/crest-shine-01.png) - 300 x 46
- [`assets/crest-shine-02.png`](assets/crest-shine-02.png) - 300 x 46
- [`assets/crest-shine-03.png`](assets/crest-shine-03.png) - 300 x 46
- [`assets/crest-shine-04.png`](assets/crest-shine-04.png) - 300 x 46
- [`assets/crest-shine-05.png`](assets/crest-shine-05.png) - 300 x 46
- [`assets/crest-shine-06.png`](assets/crest-shine-06.png) - 300 x 46
- [`assets/crest-shine-07.png`](assets/crest-shine-07.png) - 300 x 46
- [`assets/crest-shine-08.png`](assets/crest-shine-08.png) - 300 x 46
- [`assets/crest-shine-09.png`](assets/crest-shine-09.png) - 300 x 46
- [`assets/crest-shine-10.png`](assets/crest-shine-10.png) - 300 x 46
