# NeuroVoice

NeuroVoice is a communication button device for non-verbal children. It is designed to record speech and play it back as customizable, one-press messages, without a complex touchscreen. It is a battery-powered AAC (augmentative and alternative communication) device, built around a custom ESP32-S3 circuit board.

[See this project on my website](https://rishonmuppaneni.github.io/work)

<!-- TODO: Why did you make it? Two or three sentences in your own words. -->

| Top | Bottom |
|---|---|
| ![3D render of the top of the board](images/board-top.png) | ![3D render of the bottom of the board](images/board-bottom.png) |

## Hardware

- **Controller:** ESP32-S3-WROOM-1-N8 module (Wi-Fi, Bluetooth LE, 8 MB flash)
- **Input:** nine large keys in a 3×3 grid, plus a separate record button
- **Audio out:** MAX98357A I2S amplifier, with space for a 40 mm speaker
- **Audio in:** SPH0645LM4H I2S digital microphone
- **Power:** single-cell lithium battery, charged over USB-C
- **Status:** red/green LED and a battery fuel gauge
- **Board:** 4 layers, 93 × 128 mm, L-shaped, six M2.5 mounting holes

## How it fits together

```mermaid
flowchart LR
    USB[USB-C] -->|5 V| CHG[BQ24074<br/>charger and power path]
    BAT[Lithium battery] <--> CHG
    BAT --- FG[MAX17048<br/>fuel gauge]
    CHG --> SW[Power switch] --> REG[TPS63020<br/>3.3 V buck-boost]
    REG -->|3.3 V| MCU[ESP32-S3]
    USB <-->|USB data| MCU
    FG -->|I2C| MCU
    KEYS[3×3 keypad and<br/>record button] --> MCU
    MIC[SPH0645<br/>microphone] -->|I2S| MCU
    MCU -->|I2S| AMP[MAX98357A<br/>amplifier] --> SPK[Speaker]
    MCU --> LED[Status LED]
```

## Design choices

- **Buck-boost regulator:** a lithium cell runs from about 4.2 V down to 3.0 V, crossing the 3.3 V rail. The TPS63020 holds 3.3 V across that range.
- **Power-path charger:** the BQ24074 can run the device from USB while the battery charges.
- **A diode on every key:** the 3×3 matrix uses six GPIO pins, and the diodes prevent false presses when several keys are held.
- **Shared audio clocks:** the microphone and amplifier share the I2S bit and word clocks, with a separate data line each.
- **Solid ground layer:** the second layer is a continuous ground plane, and the third carries power and slow signals.

<!-- TODO: What was the hardest problem, and what would you change in the next version? -->

## Pin map

| Function | GPIO |
|---|---|
| Keypad columns 1–3 | 4, 5, 6 |
| Keypad rows 1–3 | 12, 13, 48 |
| Record button | 11 |
| I2S word clock / bit clock | 15 / 16 |
| Amplifier data / enable | 17 / 47 |
| Microphone data | 14 |
| I2C SDA / SCL | 18 / 21 |
| Fuel gauge alert | 39 |
| LED green / red | 9 / 10 |
| USB D− / D+ | 19 / 20 |

## Project status

The board is fully routed, and Gerber files are included. Firmware is not in this repository yet.

<!-- TODO: Has the board been made and tested? Add photos or a short demo video if so. -->

## Files

| Path | Contents |
|---|---|
| [`AAC/`](AAC/) | KiCad project: schematics and board layout |
| [`AAC/jlcpcb/gerber/`](AAC/jlcpcb/gerber/) | Gerber and drill files for manufacturing |
| [`AAC/Symbols/`](AAC/Symbols/), [`AAC/Footprints/`](AAC/Footprints/) | Custom part libraries |
| [`AAC/3Dfiles/`](AAC/3Dfiles/) | 3D models of components |
| [`AAC/AAC.step`](AAC/AAC.step) | 3D model of the board, for enclosure design |

To view the design, open `AAC/AAC.kicad_pro` in KiCad 10 or later.

<!-- TODO: Credit teammates or mentors, and choose a license. -->
