# Calculator

A **16-key calculator** with a **128 × 32 OLED display** and **low-profile Kailh Choc switches**. It runs **CircuitPython** on a **Seeed Studio XIAO RP2040**.

I made it to challenge myself, to use a screen in one of my builds, and to try Choc switches without building a whole keyboard.

---

## Features
- 4 × 4 key matrix (digits, operators, equals, clear)
- 128 × 32 I²C OLED shows the input and result
- Low-profile Choc switches with 3D printed keycaps
- Custom PCB and 3D printed case
- USB-C powered

---

## Bill of Materials

| # | Item | Qty | Link | Price (USD) |
|---|------|-----|------|-------------|
| 1 | Seeed Studio XIAO RP2040 | 1 | [Seeed Studio](https://www.seeedstudio.com/XIAO-RP2040-v1-0-p-5026.html) | $4 |
| 2 | Kailh Choc low-profile switches | 16 | [Amazon](https://www.amazon.com/dp/B0B3MN1ZLW) | $19 |
| 3 | 128 × 32 I²C OLED (SSD1306, 5 V tolerant) | 1 | [Amazon](https://www.amazon.com/dp/B079BN2J8V) | $8 |
| 4 | Choc keycaps (or 3D print them, files in `CAD/`) | 16 | [Amazon](https://www.amazon.com/dp/B0CP28G897) | $23 |
| 5 | Custom PCB (Gerbers in `Calculator.zip`) | 1 | [JLCPCB](https://jlcpcb.com) | $4 |
| 6 | M3 × 16 mm socket head cap screws | 2 | [McMaster-Carr](https://www.mcmaster.com/products/socket-head-screws/) | $5 |
| 7 | USB-C cable | 1 | [Amazon](https://www.amazon.com/dp/B01GGKZ2SC) | $10 |
| | **Total (parts)** | | | **$73** |
| — | 3D printer + 1 spool of filament (tool – I used a Bambu Lab A1 mini) | 1 | [Bambu Lab](https://us.store.bambulab.com/products/a1-mini) | $220 |
| — | Soldering iron + solder (tool) | 1 | — | — |

*The BOM is also in [`BOM.csv`](BOM.csv).*

---

## Wiring (pin map)
Everything is wired through the PCB. This is what `code.py` expects:

| XIAO pin | Connects to |
|----------|-------------|
| D0, D1, D2, D3 | Key matrix **rows 1–4** |
| D6, D7, D8, D9 | Key matrix **columns 1–4** |
| SDA (D4) / SCL (D5) | OLED SDA / SCL |
| GND | OLED GND |

---

## Repository layout
```
CAD/            → Fusion 360 (Calculator.f3d), STEP + STL for top, bottom, cover and keycaps
KiCad/          → KiCad schematic + PCB project
code/           → CircuitPython code.py, lib/ and settings (copy all of this onto CIRCUITPY)
Calculator.zip  → Gerber files to order the PCB
Calculator Assembly.mp4 → assembly video
adafruit-circuitpython-seeeduino_xiao_rp2040-en_US-10.2.1.uf2 → CircuitPython firmware
BOM.csv         → bill of materials
```

---

## Assembly
Watch [`Calculator Assembly.mp4`](Calculator%20Assembly.mp4) for the full assembly.

1. **Order the PCB.** Upload `Calculator.zip` to JLCPCB.
2. **Print** the top, bottom, cover and keycaps from `CAD/`.
3. **Solder** the XIAO, the 16 Choc switches and the OLED onto the PCB.
4. **Put the PCB** into the bottom case, then place the top over it so the switches come through.
5. **Screw it together** with the 2 M3 screws.
6. **Press on the keycaps.**

---

## Flashing
1. Hold **BOOT** on the XIAO. While holding it, press and release **RESET**, then release **BOOT**.
2. A drive called **RPI-RP2** appears. Drag the `.uf2` file onto it.
3. The board restarts as a drive called **CIRCUITPY**.
4. Delete everything on it and copy in everything from the `code` folder, so it looks like this:

<img width="1920" height="1080" alt="CIRCUITPY drive contents" src="https://github.com/user-attachments/assets/9d81d255-96f5-40ac-b8f0-d539884f1fc1" />

5. Enjoy!

---

## Images
<img width="1228" height="916" alt="Calculator" src="https://github.com/user-attachments/assets/9f73c4b3-65e4-411f-b088-4195e79cb881" />
