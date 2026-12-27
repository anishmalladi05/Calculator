# Calculator

A 16-key calculator with a 128 x 32 OLED and low-profile Kailh Choc switches, running CircuitPython on a Seeed Studio XIAO RP2040.

I built it to challenge myself, to use a screen in one of my builds, and to try Choc switches without committing to a full keyboard.

![Calculator render with all electronics](images/Calculator%20Render.webp)

*Render of the full CAD assembly: case, PCB, XIAO RP2040, OLED, 16 Choc switches and keycaps.*

## Features

- 4 x 4 key matrix: digits, operators, equals and clear
- 128 x 32 I2C OLED for input and results
- Low-profile Choc switches with 3D printed keycaps
- Custom PCB and 3D printed case, powered over USB-C

## Bill of Materials

| Item | Qty | Source | Price (USD) |
|------|-----|--------|-------------|
| Seeed Studio XIAO RP2040 | 1 | [Seeed Studio](https://www.seeedstudio.com/XIAO-RP2040-v1-0-p-5026.html) | $3.99 |
| Kailh Choc low-profile switches | 16 | [Amazon](https://www.amazon.com/dp/B0B3MN1ZLW) | $19 |
| 128 x 32 I2C OLED (SSD1306) | 1 | [Amazon](https://www.amazon.com/dp/B079BN2J8V) | $8 |
| Choc keycaps (or print them from `CAD/`) | 16 | [Amazon](https://www.amazon.com/dp/B0CP28G897) | $23 |
| Custom PCB (Gerbers in `KiCad/Gerbers/Calculator.zip`) | 1 | [JLCPCB](https://jlcpcb.com) | $4 |
| M3 x 16 mm socket head cap screws | 2 | [McMaster-Carr](https://www.mcmaster.com/products/socket-head-screws/) | $5 |
| USB-C cable | 1 | [Amazon](https://www.amazon.com/dp/B01GGKZ2SC) | $10 |
| **Total** | | | **$73** |

Tools used: Bambu Lab A1 mini with one spool of filament ([link](https://us.store.bambulab.com/products/a1-mini), $220) and a soldering iron. The BOM is also in [`BOM.csv`](BOM.csv).

## Pin map

All wiring is on the PCB. This is what `code.py` expects:

| XIAO pin | Connects to |
|----------|-------------|
| D0, D1, D2, D3 | Key matrix rows 1-4 |
| D6, D7, D8, D9 | Key matrix columns 1-4 |
| SDA (D4) / SCL (D5) | OLED SDA / SCL |
| GND | OLED ground |

## Repository layout

- `CAD/Calculator Full Assembly.step` - full assembly: case, cover, PCB, XIAO, OLED, all 16 Choc switches and keycaps, with every component placed from the KiCad layout
- `CAD/` - Fusion 360 source (`Calculator.f3d`) plus STEP and STL for the top, bottom, cover and keycap
- `KiCad/` - schematic and PCB, with Gerbers for ordering in `KiCad/Gerbers/Calculator.zip`
- `code/` - CircuitPython `code.py`, `lib/` and settings (copy all of it to CIRCUITPY)
- `video/Calculator Assembly.mp4` - assembly video
- `firmware/adafruit-circuitpython-seeeduino_xiao_rp2040-en_US-10.2.1.uf2` - CircuitPython firmware
- `BOM.csv` - bill of materials

## CAD and PCB

Full assembly in Fusion 360:

<img width="500" alt="Calculator full CAD assembly" src="https://cdn.hackclub.com/01a045ac-ef31-7736-8aea-93ba2520218a/Screenshot%202026-08-27%20at%205.02.25%E2%80%AFPM.png" />

Schematic:

<img width="650" alt="Calculator schematic" src="https://cdn.hackclub.com/019fa6ad-0c06-7465-9051-4e744b34e9f9/Screenshot%202026-07-27%20at%207.56.19%E2%80%AFPM.png" />

PCB:

<img width="350" alt="Calculator PCB routing" src="https://cdn.hackclub.com/019faaf0-9ce5-7c89-8986-2d315b55e38b/Screenshot%202026-07-28%20at%203.53.24%E2%80%AFPM.png" /> <img width="450" alt="Calculator PCB with components" src="https://cdn.hackclub.com/019faaf0-9050-7481-b1ea-ccaae5f95108/Screenshot%202026-07-28%20at%203.53.34%E2%80%AFPM.png" />

## Assembly

The full process is in [`Calculator Assembly.mp4`](video/Calculator%20Assembly.mp4).

1. Order the PCB by uploading `KiCad/Gerbers/Calculator.zip` to JLCPCB.
2. Print the top, bottom, cover and keycaps.
3. Solder the XIAO, the 16 switches and the OLED to the PCB.
4. Set the PCB in the bottom case and place the top over it so the switches come through.
5. Fasten it with the two M3 screws and press on the keycaps.

## Flashing

1. Hold BOOT on the XIAO, press and release RESET, then release BOOT.
2. A drive called RPI-RP2 appears. Drag the `.uf2` file from `firmware/` onto it.
3. The board restarts as CIRCUITPY. Delete everything on it and copy in the contents of the `code` folder:

<img width="1920" height="1080" alt="CIRCUITPY drive contents" src="https://github.com/user-attachments/assets/9d81d255-96f5-40ac-b8f0-d539884f1fc1" />

## Images
<img width="1228" height="916" alt="Calculator" src="https://github.com/user-attachments/assets/9f73c4b3-65e4-411f-b088-4195e79cb881" />

## Credits

The Choc switch, OLED and XIAO footprints and 3D models come from Joe Scotto's [ScottoKeebs KiCad library](https://github.com/joe-scotto/scottokeebs) (CC BY-NC-SA 4.0).
