 ESP8266 Battery-Powered Touch & Buzzer Board

A compact custom PCB (about **63.6 × 62.7 mm**, 2-layer) built around an **ESP8266 (ESP-12)** Wi-Fi module.
It is powered from a single Li-ion cell through a **TP4056 charge + step-up boost module**, and provides a regulated
3.3 V rail, **3.3 V ⇄ 5 V level shifting**, a **TTP223 capacitive touch input**, a **buzzer**, and
breakout headers for programming and expansion.

Designed in **EasyEDA** (May 2024) by *omarabdelrahim*.

## Features

- ESP8266 (ESP-12) Wi-Fi microcontroller
- Li-ion battery operation with on-board charging (TP4056) and 5 V boost output
- 3.3 V supply from an AMS1117-3.3 module, with 100 µF decoupling at the MCU
- Two bi-directional BSS138 level shifters (3.3 V ⇄ 5 V)
- TTP223 capacitive touch sensor module (5 V logic, level-shifted to the ESP)
- Buzzer on GPIO13
- 5 V power LED with 1 kΩ resistor
- 3-pin 5 V I/O connector for an external 5 V sensor/module
- Programming header (TX / RX) and boot-mode header (GPIO0 / GPIO2 / GPIO15 / GND)
- RST, ENABLE and 3.3 V test pads

## Block Diagram

```
Li-ion cell -> [TP4056 + boost] -> 5 V --+--> LED indicator
                                         +--> TTP223 touch module --> level shifter 2 --> GPIO5
                                         +--> 3-pin 5 V I/O connector --> level shifter 1 --> GPIO12
                                         +--> [AMS1117-3.3] -> 3.3 V -> ESP8266 (ESP-12)
                                                                         +--> GPIO13 -> Buzzer
```

## Pin Mapping

| ESP8266 pin | Net | Function |
|---|---|---|
| IO12 | LV1 | Level shifter 1 – external 5 V I/O connector (HV1) |
| IO5 | LV2 | Level shifter 2 – TTP223 touch output (HV2); also on U9 header |
| IO13 | GPIO13 | Buzzer |
| TXD0 / RXD0 | TX / RX | Programming / serial header (U9) |
| IO0 / IO2 / IO15 | GPIO0 / GPIO2 / GPIO15 | Boot-mode header (U3) |
| RST / EN | RST / ENABLE | Test pads P2 / P3 |
| VCC | 3.3 V | Test pad P4, 100 µF capacitor |



## PCB

- Board size: 63.627 mm × 62.738 mm
- Layers: 2 (top + bottom copper)
- Mounting holes: 4 corners



## Programming

1. Connect a USB-to-serial adapter (3.3 V logic) to the TX / RX header (U9) and GND.
2. Pull **GPIO0 to GND** (U3 header) and reset the board (RST pad) to enter flash mode.
3. Upload your firmware (Arduino IDE / PlatformIO, board: *Generic ESP8266 Module*).
4. Remove the GPIO0 jumper and reset to run.

> **Note:** GPIO15 must be low and GPIO2 high at boot for the ESP8266 to start normally.


## Author

**omarabdelrahim** –  project, 2024.
