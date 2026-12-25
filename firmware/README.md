# Firmware

Not written yet. This is the ESP32-WROOM-32U pin map taken from the V1.0 netlist.

| Function | GPIO | Notes |
|---|---|---|
| Battery current / voltage | 34 / 35 | ADC1; 10 mV/A by design / 100k–6.8k divider |
| MAVLink RX / TX | 16 / 17 | To a UART port of the flight controller |
| Power telemetry TX | 4 | To FC `UART7_RX` through 120 Ω |
| LoRa SCK / MISO / MOSI / NSS | 18 / 19 / 23 / 5 | |
| LoRa RESET / DIO0 | 27 / 26 | |
| Flash SCK / MISO / MOSI / CS | 14 / 33 / 13 / 22 | |
| Buzzer | 25 | PWM only, never hold high |
| Battery LEDs 25 / 50 / 75 / 100 % | 12 / 15 / 32 / 21 | Active high |
| Status LED | 2 | Active high |
| UART0 TX / RX | 1 / 3 | CH340C |
