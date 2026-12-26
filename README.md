# KiCad L293D Motor Driver

A single-motor, bidirectional DC motor driver board built around the **L293D** H-bridge IC, designed in **KiCad 10**. This is my third PCB project, with robotics as the goal.

> **Status: design only, not fabricated.** The schematic and layout pass ERC and DRC and the Gerbers are generated and checked in a viewer, but I have not been able to fund a fabrication run. Nothing here has been tested on hardware.

## Preview

| Front | Back |
|---|---|
| ![PCB front](Images/Frontside.png) | ![PCB back](Images/Backside.png) |

### Schematic

![Schematic](Images/schematic.png)

Full-size PDF: [Documentation/KiCad-L293D-Motor-Driver.pdf](Documentation/KiCad-L293D-Motor-Driver.pdf)

## What it does

A microcontroller (for example an Arduino) sets the motor direction with two input pins (`IN1`, `IN2`) and the speed with a PWM signal on `EN`. The L293D switches the supply through its internal H-bridge. This v1 uses one half of the chip (one motor) from a single 5 V supply.

## Specifications

| Item | Value |
|---|---|
| Driver IC | L293D (DIP-16, built-in clamp diodes) |
| Supply (logic and motor) | 5 V, single supply |
| Motors | 1 DC motor |
| Output current | 600 mA continuous per channel (L293D rating, check the TI datasheet) |
| Control | `EN` (PWM speed), `IN1`, `IN2` (direction) |
| Board | 2-layer, through-hole, GND pour on the back, 2 x M3 mounting holes |
| Tool | KiCad 10.0.8 |

## Connectors

| Ref | Pins | Function |
|---|---|---|
| J1 | 1: +5V, 2: GND | Power input (screw terminal) |
| J2 | 1, 2 | Motor output (screw terminal) |
| J3 | 1: GND, 2: EN, 3: IN1, 4: IN2 | Control header |

## How to control it

| EN | IN1 | IN2 | Motor |
|---|---|---|---|
| H (or PWM) | H | L | Forward |
| H (or PWM) | L | H | Reverse |
| L | any | any | Stopped |

Apply PWM to `EN` to vary the speed. Connect the controller's GND to J3 pin 1.

## Design notes

- **Unused half of the IC:** inputs 3A, 4A and enable 3,4EN are tied to GND so they do not float. Outputs 3Y and 4Y (pins 11 and 14) are left unconnected.
- **Decoupling:** a 100 nF ceramic capacitor (C1) sits next to the supply pins, and a 100 uF electrolytic (C2, 16 V) sits near the power input.
- **Ground:** all four GND pins of the L293D connect to a GND copper pour on the back layer, which also helps spread heat.
- **Traces:** 0.3 mm for signals and 0.5 mm for power and motor connections.
- **Polarity:** C2 is polarized (+ to +5V). Pin names and polarity are marked on the silkscreen.

## Limitations (and what v2 would change)

- **Voltage drop:** the L293D uses bipolar output stages, so each output loses roughly 1.2 to 1.4 V at the rated current (see the datasheet). On a single 5 V supply, a motor sees much less than 5 V, so a 3 V motor suits this board best.
- **No separate motor supply:** logic and motor share the 5 V rail, so motor current noise can reach the logic.
- **No reverse-polarity protection** on J1.
- **One motor only:** the second channel is unused.
- **v2 plan:** an SMD MOSFET driver (for example TB6612FNG or DRV8833) with a separate motor supply, reverse-polarity protection and both channels.

## Verification

- [x] ERC: 0 errors, 0 warnings
- [x] DRC: 0 errors, 0 warnings, 0 unconnected items, schematic parity OK
- [x] Gerbers checked in a Gerber viewer (outline, copper, silkscreen, mask and drill layers)
- [ ] Fabricated and tested (not done)


## Repository structure

```
KiCad-L293D-Motor-Driver/
├── Project/         KiCad project, schematic and PCB
├── Manufacturing/   Gerbers and drill files (zip)
├── Documentation/   Schematic PDF and BOM
├── Images/          Schematic, 3D renders, Gerber check
├── README.md
└── LICENSE
```

## Bill of materials

| Ref | Part | Value | Footprint |
|---|---|---|---|
| U1 | L293D | - | Package_DIP:DIP-16_W7.62mm |
| J1, J2 | Screw terminal, 2-pin | 5.08 mm pitch | TerminalBlock_Phoenix_MKDS-1,5-2-5.08 |
| J3 | Pin header 1x4 | 2.54 mm pitch | PinHeader_1x04_P2.54mm_Vertical |
| C1 | Ceramic capacitor | 100 nF | C_Disc_D5.0mm_W2.5mm_P5.00mm |
| C2 | Electrolytic capacitor | 100 uF, 16 V | CP_Radial_D6.3mm_P2.50mm |

The mounting holes (H1, H2) are excluded from the BOM.

## What I learned

- Reading a datasheet for pin functions, supply limits and output voltage drop.
- Why decoupling capacitors, tying off unused inputs and a ground pour matter.
- Routing power, motor and signal traces with different widths.
- Using ERC and DRC, and that a clean report does not prove the design is right.
- Keeping the schematic, PCB and documentation in step (for example, the mounting-hole parity warnings).
- Checking Gerbers in a separate viewer before sending them to a fab.

## What I would do next

- Fabricate and test the board, and record the real voltage drop, current and chip temperature.
- Build v2 with an efficient SMD driver and a separate motor supply.
- Add a second motor channel.

## License

MIT (see `LICENSE`).

## Author

Harsh Darji.
