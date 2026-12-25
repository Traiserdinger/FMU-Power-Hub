# V1.0 – hardware files

> **Status:** layout complete, not fabricated or bench-tested yet. Read the [design notes](../../docs/v1.0/DESIGN_NOTES.md) before ordering.

| Top | Bottom |
|---|---|
| ![Top](../../docs/v1.0/3d/3d_top.png) | ![Bottom](../../docs/v1.0/3d/3d_bottom.png) |

## Main parts

| Block | Parts |
|---|---|
| Current sense | INA186A3IDCKR, 2 × 0.2 mΩ 2512 shunt |
| Protection | SMCJ26A (battery), SMBJ26A (`+VIN`), 1 Ω 1 W series resistor |
| Logic supply | TPS5430DDAR buck, SS34 OR-ing diodes, AMS1117-3.3 |
| MCU | ESP32-WROOM-32U (U.FL antenna) |
| USB | USB-C (Amphenol 10155435), USBLC6-2SC6, CH340C, 2 × S8050 auto-reset |
| Radio | Ai-Thinker Ra-02 (SX1278, 433 MHz) |
| Logging | W25Q128 SPI flash |
| Servo driver | PCA9685PW, address 0x40, outputs disabled by default |

## Connectors

| Silkscreen | Ref | Pinout |
|---|---|---|
| BATT | J4 | Battery input, XT60, 6S max |
| MATEK | J7 | Output to the power distribution board, XT60 |
| SERVO 5V | J5 | Servo supply input, XT30 |
| FMU 1-4 | J6 | 1 CURR, 2 UART7_RX, 3 OUT4, 4 OUT3, 5 OUT2, 6 OUT1, 7 +VIN, 8 GND |
| FMU 5-8 | J3 | 1 PWM2, 2 PWM1, 3 OUT8, 4 OUT7, 5 OUT6, 6 OUT5, 7 +VIN, 8 GND |
| MAVLINK | J1 | 1 NC, 2 RX (hub), 3 TX (hub), 4 GND |
| PI I2C | J2 | 1 +3.3 V from Pi, 2 SDA, 3 SCL, 4 OE, 5 GND |
| ESC1–ESC8 | J12, J17, J22, J25, J11, J16, J21, J24 | 1 signal, 2 NC, 3 GND |
| SER1–SER10 | J10, J15, J20, J9, J14, J18, J28, J29, J19, J23 | 1 +5 V servo, 2 signal, 3 GND |

J6 and J3 match `MOTOR1` and `MOTOR2` of the flight controller Rev B pin for pin. **Use 1-to-1 cables and check continuity first:** a reversed cable puts battery voltage on a signal pin.

## Files

| Path | Content |
|---|---|
| `schematic/` | Capture CIS 24.1 design and project, 3 pages |
| `pcb/FMU_Power_Hub_V1.0.brd` | Allegro PCB Editor 24.1 board |
| `pcb/FMUPowerMapper.map` | 3D model mapping |
| `netlist/pst*.dat` | Netlist exported from Capture on 2026-12-24 |
| `bom/*_BOM.csv` | Grouped BOM. Order by *Manufacturer PN*, not by schematic symbol name |
| `bom/*_PartList.csv` | One line per part with placement side |
| `gerber/*_Gerber.zip` | 9 Gerber layers, plated and non-plated drill |
| `reports/drc.log` | 2 DRC markers, both package outlines overlapping by 0.02 mm (C32–C33, R33–D7) |
| `step/*.step.zip` | Assembled board. Exported before the last layout pass: C19, C45, copper and silkscreen differ from the final board |

Part data comes from a private CIS database that is not included. The resolved values are in `bom/`.
