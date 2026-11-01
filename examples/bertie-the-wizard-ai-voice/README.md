# Bertie the Wizard: an AI voice assistant with a face

*Say "Hi ESP" or press Talk to me, ask a question, and Bertie listens, thinks and answers out loud, with his face following along. For the LCDWIKI ES3C35P.*

![Bertie the Wizard: an AI voice assistant with a face, Screen1](screens/01-screen1.png)

A tribute to Bertie, a helper on the way to perfection.

Bertie the Wizard is an AI voice assistant with a face, for the LCDWIKI ES3C35P (ESP32-S3, 3.5" 320 x 480, with its own microphone and speaker).

Say "Hi ESP", or press Talk to me, and ask him anything. He wakes up, listens, thinks and answers out loud through the board's speaker, and his face follows along: a wake-up, a listening look with sound bars in his glasses, a scan line while he thinks, and his beard moving only while his voice is actually playing.

The wizard is a Sprite cut from one spritesheet with five moods, and the AI Assistant drives it through the "AI Assistant stage" trigger. No code of your own anywhere.

The Wi-Fi button slides to a page with a QR code: scan it with your phone, join "LCD-Wizard", and pick your Wi-Fi on the page that opens, which is in Bertie's own colours.

Before you build it, put your own API key in the AI Assistant (an OpenAI key, or any service that speaks the OpenAI API). The gallery copy carries no key. Build it with PlatformIO: with the wake word it is 4.2 MB, more than the Arduino IDE allows for speech.

The mascot was drawn by Bertie (Ecothrive) and animated into the spritesheet. It runs on a real ES3C35P: it hears "Hi ESP", asks, and speaks the answer. The AI Assistant, the Sprite, the QR code and the Wi-Fi page's own look are part of Pro.

## Hardware and build

- **Board:** [LCDWIKI 3.5" ESP32-S3 (ES3C35P)](https://lcdwizard.com/boards/lcdwiki-es3c35p)
- **MCU:** ESP32-S3
- **Display:** ST77922 320 x 480, ST77922 (touch half) touch
- **Graphics library:** GFX Library for Arduino
- **LVGL:** 9
- **Exports to:** Arduino (C++)
- **Libraries:** lvgl, ESP8266Audio, GFX Library for Arduino
- **Screens:** 2

## Open it

1. Open the designer: https://app.lcdwizard.com/app (nothing to install, no account needed).
2. **File > Open project file** and choose `design.json` from this folder.
3. Change what you like, then **Export code** for a project that builds for the board.

Or open a copy straight from the gallery: https://lcdwizard.com/p/bertie-the-wizard-ai-voice

## Screens

### Screen1

![Screen1](screens/01-screen1.png)

### Connect

![Connect](screens/02-connect.png)


## Artwork

The images this design uses, as the original files. They are also inside `design.json`, so the design opens without them.

- [`assets/wizard.png`](assets/wizard.png) - 640 x 800
- [`assets/wizard-logo.png`](assets/wizard-logo.png) - 112 x 112
