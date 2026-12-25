# V1.0 – design notes

Everything here comes from the design files and simulation. Nothing has been measured on a real board yet.

## Main current path

The path runs from BATT through the shunts to MATEK. On 1 oz copper it is limited by a narrow `+BAT` neck and the ground return, so the top solder mask is opened over `+BAT` and a 2.2 mm plated hole is provided for a copper wire.

Simulated continuous current, no airflow, for a given rise at the hottest point:

| Build | +20 °C | +40 °C | +60 °C |
|---|---|---|---|
| Bare board | 15 A | 20 A | 24 A |
| `+BAT` wire, 2.5 mm² | 22 A | 31 A | 36 A |
| `+BAT` and GND wires | 28 A | 38 A | 45 A |
| Both wires + solder bridge at the shunt | 34 A | 46 A | 54 A |

At 80 A, both wires and the solder bridge give about +55 °C after 10 s. The original target of 80 A continuous is **not met** by V1.0. The simulation excludes connector and joint heating.

## Before flying

1. Add both copper wires and the solder bridge.
2. Check the FMU cables pin by pin.
3. Calibrate current sensing. The simulated reading is about 5 % low, up to about 40 % low in the worst-case model, so set PX4 `BAT1_A_PER_V` from a known current.
4. Keep the buzzer on PWM (about 2.7 kHz, low duty). Holding IO25 high drives about 230–240 mA through a 70 mA buzzer.

## Assembly

- C29 and C33 (tantalum, bottom) have no polarity mark on the silkscreen. The positive pad is the one farther from the XT connector edge.
- On the top side, the `+` next to the BATT negative pin belongs to MATEK. Follow the bottom-side marks.
- Q1 has small pads and no paste opening: solder it by hand.

## Planned for V1.1

- 2 oz copper or a wider main current path
- Series resistor for the buzzer
- Larger Q1 footprint, thermal copper on the AMS1117 tab
- Polarity marks for C29 and C33
