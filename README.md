# Pegasus BMS

A battery monitor board for Pegasus 55, our team's 55 lb eVTOL. It plugs into the balance connector of one 12S pack and reads every cell, because the total pack voltage can look fine while one cell is dying.

It also reads the pack's temperature and current, and sends everything out over CAN.

It only watches. There are no power switches on the board, so it can't cut off a bad battery, and it isn't set up to balance cells. That's for a later version.

![The board, top side](images/pcb-top.png)

| What | Version | Where |
|---|---|---|
| Schematic | 12S-MX30 | `BMS_PEGASUS.kicad_sch` and four sub-sheets, or just open [schematic.pdf](schematic.pdf) |
| PCB | 12S-MX30: 80 × 62 mm, 2 layers, 1.6 mm | `BMS_PEGASUS.kicad_pcb` |
| Parts | 81 on the board, plus the shunt | [parts.csv](parts.csv) |

**Where it's at:** the PCB design is done, but no board has been made or powered yet. The firmware isn't in this repo.

## How it works

```
cell taps (J1) ─────┐
thermistors (J2,J3) ┼─> BQ76952 ──I2C──> STM32L431 ──> TCAN332 ──CAN──> isolator ──> Cube
shunt (J10) ────────┘                                                (off board)
```

The BQ76952 does the measuring. The STM32 reads it over I2C and puts the numbers on the CAN bus. From the Cube they go over the radio to a laptop on the ground.

- **Cells:** each of the 13 taps goes through a 20 Ω resistor and a 220 nF cap first. The BQ can take 16 cells and we have 12. TI wants a real cell on input 16, so cells 1–11 use inputs 1–11, cell 12 uses input 16, and the ones in between are shorted together. Remember that when you write the firmware.
- **Current:** a 100 µΩ shunt sits in the battery's negative cable, and only two thin sense wires come to the board. Motor current never touches the PCB. 200 A reads as 20 mV.
- **Power:** the STM32 side runs from a separate 5 V input (J9), not from the pack.

## Before you plug in a battery

1. **Check the J1 wiring with a meter.** The pinout comes from the Tattu Plus 1.0 manual. It hasn't been checked against our actual pack or cable.
2. **Use an isolated CAN link.** Board ground is battery negative, and there's no isolator on the board.
3. **Use an isolated 5 V supply on J9,** for the same reason. Battery negative and the aircraft's ground should only meet through the shunt. If they also meet through the board, current goes around the shunt.

## Connectors

**J1, cell taps** (Molex 43045-1612, 2×8). Looking into the header from above, latch at the bottom:

```
 1:B0   2:B2   3:B4   4:B6   5:B8   6:B10  7:B12  8:--
 9:B1  10:B3  11:B5  12:B7  13:B9  14:B11 15:--  16:--
                     [ latch ]
```

B0 is pack negative and B12 is pack positive.

| Ref | For | Pins |
|---|---|---|
| J2, J3 | Thermistors | 1 signal, 2 GND |
| J4 | Wakes the BQ76952 | 1 wake, 2 GND |
| J5 | SWD, 10-pin 1.27 mm | Standard Cortex debug pinout |
| J6 | UART, 3.3 V | 1 TX, 2 RX, 3 GND |
| J7, J8 | CAN in and out | 1 empty, 2 CAN H, 3 CAN L, 4 GND |
| J9 | 5.0–5.5 V in | 1 +5 V, 2 GND |
| J10 | Shunt sense wires | 1 battery side, 2 aircraft side |

JP1 turns on the 120 Ω CAN termination. Only bridge it if this board is at the end of the bus.

## STM32 pins

| Signal | Pin |
|---|---|
| I2C SCL, SDA | PB6, PB7 |
| CAN RX, TX | PB8, PB9 |
| UART TX, RX | PA9, PA10 |
| BQ alert, BQ reset | PA4, PA5 |
| Green LED, red LED | PA0, PA1 |
| 8 MHz clock in | PH0 |

## Opening it in KiCad

You need KiCad 10 with its standard libraries (I used 10.0.6). Clone the repo, keep the folders where they are, and open `BMS_PEGASUS.kicad_pro`.

DRC is clean. ERC gives one error: BREG on the BQ76952 is an output pin tied to ground. That's on purpose. We don't use that regulator, and TI's datasheet (Table 16-3) says to ground the pin when you don't.

The board has no mounting holes yet.

![The board, bottom side](images/pcb-bottom.png)

## What's in this repo

| File or folder | Contents |
|---|---|
| `BMS_PEGASUS.kicad_pro`, `.kicad_sch`, `.kicad_pcb` | The project, the top sheet and the routed board |
| `12s_input_filter.kicad_sch` | J1 and the cell filters |
| `BQ76952.kicad_sch` | The battery chip, thermistors and shunt |
| `STM32.kicad_sch` | The microcontroller, clock, LEDs and debug |
| `CAN-bus.kicad_sch` | CAN and the 3.3 V regulator |
| `schematic.pdf` | All five sheets, if you don't have KiCad |
| `parts.csv` | Every part with its part number and a link |
| `P55.pretty/`, `fp-lib-table` | Footprint for the debug header |
| `1_ECE_2300L_Components.kicad_sym`, `sym-lib-table` | Ground symbol from a class library |
| `images/` | The renders above |
