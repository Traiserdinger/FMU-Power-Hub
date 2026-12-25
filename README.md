# FMU Power Hub

A 70 × 70 mm power, telemetry and servo hub for a PX4 drone. It sits between the LiPo battery (3S–6S), a power distribution board and my [custom PX4 flight controller](https://github.com/Traiserdinger/Custom-PX4-Flight-Controller), and replaces a bundle of separate wires and modules with one board.

![FMU Power Hub](docs/v1.0/3d/3d_iso_top.png)

| Revision | Board | EDA tool | Status |
|---|---|---|---|
| **V1.0** | 70 × 70 mm, 2 layers, 1.6 mm, 1 oz | OrCAD Capture CIS 24.1 + Allegro PCB Editor 24.1 | Layout complete, Gerber exported. **Not fabricated or bench-tested yet** |

## What it does

- **Measures battery current and voltage:** 2 × 0.2 mΩ shunts in parallel with an INA186A3 (10 mV/A by design), sent to the flight controller as an analog `CURR` signal and read by the on-board ESP32.
- **Protects the flight controller supply:** TVS diodes, a 1 Ω series resistor and bulk capacitors on `+VIN`.
- **Fans out 8 motor signals** from two 8-pin connectors to eight 3-pin ESC ports. The signals never pass through the hub's MCU, so an ESP32 crash cannot stop the motors.
- **Drives 10 servos:** 8 channels from a PCA9685 controlled by a Raspberry Pi over I²C, 2 channels from PX4 PWM outputs, all on a separate 5 V servo rail.
- **Provides telemetry hardware:** ESP32-WROOM-32U, Ra-02 LoRa (433 MHz), MAVLink UART, 16 MB SPI flash for logging, buzzer and 4-LED battery gauge.
- **Programs over USB-C** with a CH340C and an auto-reset circuit.

## Block diagram

```mermaid
flowchart LR
    BATT["LiPo 3S–6S<br/>XT60"] --> SH["Shunt 2 × 0.2 mΩ<br/>INA186A3"] --> PDB["To PDB / ESC power<br/>XT60"]
    BATT --> PROT["TVS + 1 Ω + bulk caps"] -->|+VIN| FC["PX4 flight controller"]
    PROT --> BUCK["TPS5430 buck"] --> LDO["AMS1117-3.3"] --> ESP["ESP32-WROOM-32U"]
    USB["USB-C + CH340C"] --> ESP
    SH -->|CURR| FC
    SH -->|CURR| ESP
    ESP <-->|MAVLink UART| FC
    ESP <--> LORA["Ra-02 LoRa"]
    ESP <--> FLASH["W25Q128 flash"]
    FC -->|OUT1–8| ESC["8 × ESC signal"]
    PI["Raspberry Pi"] -->|I²C| PCA["PCA9685"] --> S8["Servo 1–8"]
    FC -->|PWM1–2| S2["Servo 9–10"]
    BEC["5 V servo supply<br/>XT30"] --> S8 & S2
```

## Repository structure

```
FMU-Power-Hub/
├── hardware/
│   └── v1.0/
│       ├── schematic/      Capture design (.DSN) and project (.opj)
│       ├── pcb/            Allegro board (.brd) and 3D mapper
│       ├── netlist/        Allegro netlist (pstxnet/pstxprt/pstchip)
│       ├── bom/            BOM (grouped) and part list with placement side
│       ├── gerber/         Gerber RS-274X + Excellon drill, ready for a fab
│       ├── reports/        DRC and netlist import reports
│       └── step/           3D model of the assembled board (zipped)
├── docs/
│   ├── images/             Social preview image
│   └── v1.0/               Schematic PDF, 3D renders, layer plots, design notes
├── firmware/               ESP32 pin map (firmware not written yet)
├── LICENSE
└── README.md
```

## Specifications

| Item | Value |
|---|---|
| Input | 3S–6S LiPo (25.2 V max), XT60 |
| Main current path | See [design notes](docs/v1.0/DESIGN_NOTES.md): about 20 A continuous on bare 1 oz copper, about 46 A with two added copper wires (thermal simulation, +40 °C, not measured) |
| Logic supply | TPS5430 buck or USB-C, diode OR-ed, then AMS1117-3.3 |
| Servo supply | External 5 V through XT30 |
| Connectors | XT60 × 2, XT30, USB-C, JST-SH 1.0 mm |
| Parts | 130 (85 top, 45 bottom), 54 BOM lines |
| Weight | About 37 g assembled (calculated) |

## Next steps

- [ ] Fabricate and assemble V1.0
- [ ] Bring-up: rails, USB programming, current-sense calibration
- [ ] ESP32 firmware: MAVLink bridge, LoRa link, logging
- [ ] Thermal test of the main current path

## License

Hardware released under [CERN-OHL-S v2](https://ohwr.org/cern_ohl_s_v2.txt). The full text is in [LICENSE](LICENSE).

> Copyright © 2026 Nguyễn Đức Trung
>
> This source describes Open Hardware and is licensed under the CERN-OHL-S v2. You may redistribute and modify this source and make products using it under the terms of the CERN-OHL-S v2.
>
> This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions.
>
> Source location: https://github.com/Traiserdinger/FMU-Power-Hub
