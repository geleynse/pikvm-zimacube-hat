# ZimaCube PiKVM ATX Hat v1

A Raspberry Pi 4 HAT for [PiKVM](https://pikvm.org) that provides full ATX power control, LED monitoring, USB OTG passthrough, and fan control for the ZimaCube. Designed by [Wayward Signal Systems](https://waywardsignalsystems.com).

## SAFETY WARNING: Dual 5V Power Conflict

**DO NOT connect a standard USB-C cable (with 5V/VCC intact) between the Pi and the ZimaCube while the HAT is providing power via J3.**

This HAT supplies 5V to the Pi through the GPIO header (pins 2/4). If you also connect a standard USB-C data cable to the Pi's USB-C port for OTG/KVM functionality, that cable will carry a second 5V source from the ZimaCube's USB port. Two competing 5V supplies will back-feed into each other and **can damage the Pi, the ZimaCube motherboard, or both**.

### v1 Solution: MOGOOD USB OTG Splitter

For v1 of this HAT, use a **MOGOOD USB OTG splitter cable** (or equivalent) that separates power and data lines. The splitter provides:

- A **data-only** USB connection to the ZimaCube (5V/VCC line disconnected)
- A separate power input (unused — the HAT provides power via J3 instead)

```
  ZimaCube USB port                    Pi 4 USB-C port
       |                                     ^
       +--- MOGOOD splitter ---+             |
            (data only,        |             |
             VCC cut)          +-- data ---->+
                               |
            power leg ----X    (not connected, HAT powers Pi via J3)
```

**Alternatively**, if you're making your own cable, cut or tape over the 5V (VBUS) pin on the USB-C cable going to the Pi's USB-C port. Only D+, D-, and GND should be connected.

**This will be addressed in a future board revision.** Planned v2 improvement: an ideal diode IC (e.g., TI LM66100, SOT-23-5) on the 5V rail to automatically block back-feed between the HAT's power supply and any USB-C cable connected to the Pi's own port. This would eliminate the need for the MOGOOD splitter entirely — a standard USB-C cable could safely connect the Pi to the ZimaCube for OTG data while the HAT independently provides power.

## Board Specifications

| Parameter | Value |
|-----------|-------|
| Form factor | Raspberry Pi 4 HAT |
| Dimensions | 65 x 56 mm |
| Layers | 2 (F.Cu signal, B.Cu ground pour) |
| PCB thickness | 1.6 mm |
| Mounting holes | 4x M2.5 at 58 x 49 mm HAT standard spacing |
| GPIO connector | 2x20 female header (bottom side, plugs onto Pi 4) |
| Min track width | 0.25 mm (signal), 0.8 mm (power) |

## Block Diagram

```
                    +---------------------------------------------+
                    |         ZimaCube PiKVM ATX Hat v1            |
                    |                65 x 56 mm                    |
                    |                                             |
  USB-C Power  +--->| J3 --[F1 3A]--[D5 SS14]--> +5V rail        |
  (5V/3A)      |    |                  |                          |
               |    |              [C1 100uF]                     |
               |    |              [C2 100nF]                     |
               |    |                  |                          |
               |    |                 GND                         |
               |    |                                             |
  USB OTG Data |    | J3 D+/D- --[U5 TVS]--> J4 OTG Data Out     |
               |    |                                             |
  ATX Front    |    |        PC817 Optocouplers                   |
  Panel ------>| J2 |  GPIO24 --[R1]--> U1 --> PWR_BTN +/-       |
  (2x5 hdr)   |    |  GPIO25 --[R2]--> U2 --> RST +/-           |
               |    |  PWR_LED +/- --> [R3]--> U3 --> GPIO21     |
               |    |  HDD_LED +/- --> [R4]--> U4 --> GPIO22     |
               |    |                   |                         |
               |    |              [R7,R8 4.7k pull-up to 3.3V]  |
               |    |                                             |
  Fan Header   |    | GPIO18 --[R5 10k]--[Q1 2N7002]--> J5 Fan   |
  (JST-XH) <---| J5|                    [D6 1N4148 flyback]      |
               |    |                                             |
  Status LEDs  |    | +5V --[R9 1k]--> D1 Green (power good)     |
               |    | PWR_LED --[R10 1k]--> D2 Blue (ATX pwr)    |
               |    | HDD_LED --[R11 1k]--> D3 Yellow (HDD act) |
               |    |                                             |
  I2C -------->| J6 | 3.3V, SDA(GPIO2), SCL(GPIO3), GND         |
  UART ------->| J7 | TX(GPIO14), RX(GPIO15), GND               |
               |    |                                             |
  Pi GPIO <--->| J1 | 2x20 Female Header (bottom side)           |
               |    +---------------------------------------------+
```

## Schematic — ATX Control (Output Channels)

Power button and reset button emulation via optocouplers:

```
  GPIO24 (Pin 18)                           ATX Front Panel J2
  ------+                                   Pin 1: PWR_BTN+
        |     R1 220R        U1 PC817           |
        +----[===]----+    +---+---+            |
                      |    | 1   4 |----->------+
                      +--->| A   C |
                           | K   E |----->------+
                      +--->| 2   3 |            |
                      |    +---+---+        Pin 2: PWR_BTN-
                     GND

  GPIO25 (Pin 22)           U2 PC817       Pin 3: RST+
  ------+                                      |
        |     R2 220R      +---+---+           |
        +----[===]----+--->| 1   4 |----->-----+
                      |    | A   C |
                      +--->| 2   3 |----->-----+
                      |    +---+---+           |
                     GND                   Pin 4: RST-
```

## Schematic — ATX Control (Input Channels)

ATX LED sensing with pull-up to 3.3V:

```
  ATX PWR_LED+ (J2 Pin 5)           U3 PC817            To GPIO21 (Pin 40)
  ------+                          +---+---+                    |
        |     R3 220R              | 1   4 |----+----[===]------+
        +----[===]----+----------->| A   C |    |   R7 4.7k     |
                      |            | K   E |--+ |              +3.3V
  ATX PWR_LED- (J2 Pin 6)         | 2   3 |  | |
  ------+             +---------->+---+---+  | |
        |             |                      GND|
        +-------------+                        |
                                         Also drives D2 (Blue LED)
                                         via R10 1k

  ATX HDD_LED+ (J2 Pin 7)          U4 PC817            To GPIO22 (Pin 15)
  ------+                          +---+---+                    |
        |     R4 220R              | 1   4 |----+----[===]------+
        +----[===]----+----------->| A   C |    |   R8 4.7k     |
                      |            | K   E |--+ |              +3.3V
  ATX HDD_LED- (J2 Pin 8)         | 2   3 |  | |
  ------+             +---------->+---+---+  | |
        |             |                      GND|
        +-------------+                        |
                                         Also drives D3 (Yellow LED)
                                         via R11 1k
```

## Schematic — USB Power/Data Split

> **IMPORTANT:** J3 is the USB-C connector on the HAT, not the Pi's own USB-C port. The Pi 4 does not expose USB data lines on GPIO — there are no USB data signals available through the J1 GPIO header. J3's data lines (D+/D-) pass through U5 (ESD/TVS protection) and break out to J4 as a convenience header. In v1, **J4 is unused** — the Pi's own USB-C port connects to the ZimaCube via a MOGOOD OTG splitter for KVM/OTG functionality. See [Safety Warning](#safety-warning-dual-5v-power-conflict).

**USB data path (active in v1):**
```
  Pi 4 USB-C port --[MOGOOD splitter, VCC cut]--> ZimaCube USB port
  (direct cable, does not go through this HAT)
```

**J3/J4 data path (on-board, reserved for future use):**
```
  J3 USB-C Receptacle
  +--------+
  | VBUS 1 |---[F1 3A PPTC]---[D5 SS14]---+----> +5V Rail
  |        |                               |
  |  D-  2 |---+                      [C1 100uF]
  |  D+  3 |---|-+                    [C2 100nF]
  | GND  4 |   | |                         |
  +--------+   | |                        GND
                | |
                | |    U5 USBLC6-2SC6      J4 USB Data Header
                | |   +-----+-----+       +------+
                | +-->| 1       3  |----->-| D-  2|
                +---->| 6       4  |----->-| D+  3|
                      | GND  VBUS  |       | 5V  1|----> +5V
                      |  2     5   |       | GND 4|----> GND
                      +--+-----+--+       +------+
                         |     |
                        GND   +5V
```

## Schematic — Fan Control

```
  GPIO18 (Pin 12)          Q1 2N7002 (SOT-23)
  ------+                     D (pin 3)
        |                      |
        |     R5 10k      +----+----+         J5 Fan Header
        +----[===]----+-->| G     D |--+-->---| Pin 1 (+)
        |             |   |         |  |      | Pin 2 (-)-----> GND
        |            GND  | S (p2)  |  |      +----------+
        |                 +----+----+  |                  |
        |                      |    [D6 1N4148]           |
        |                     GND   (flyback)             |
        |                          |                      |
        |                          +----------------------+
```

## Schematic — Status LEDs

```
  +5V Rail ---[R9  1k]---[D1 Green LED]--- GND    (Power Good)
  PWR_LED  ---[R10 1k]---[D2 Blue LED ]--- GND    (ATX Power State)
  HDD_LED  ---[R11 1k]---[D3 Yellow LED]-- GND    (HDD Activity)
```

## Connector Pinouts

### J1 — Raspberry Pi GPIO (2x20 Female Header, Bottom Side)

```
              +-----+-----+
     3.3V   1 | o   o | 2    5V
 SDA/GPIO2  3 | o   o | 4    5V
 SCL/GPIO3  5 | o   o | 6    GND
     GPIO4  7 | o   o | 8    GPIO14/TX
       GND  9 | o   o | 10   GPIO15/RX
    GPIO17 11 | o   o | 12   GPIO18/FAN
    GPIO27 13 | o   o | 14   GND
    GPIO22 15 | o   o | 16   GPIO23
      3.3V 17 | o   o | 18   GPIO24/PWR_BTN
    GPIO10 19 | o   o | 20   GND
     GPIO9 21 | o   o | 22   GPIO25/RST_BTN
    GPIO11 23 | o   o | 24   GPIO8
       GND 25 | o   o | 26   GPIO7
     GPIO0 27 | o   o | 28   GPIO1
     GPIO5 29 | o   o | 30   GND
     GPIO6 31 | o   o | 32   GPIO12
    GPIO13 33 | o   o | 34   GND
    GPIO19 35 | o   o | 36   GPIO16
    GPIO26 37 | o   o | 38   GPIO20
       GND 39 | o   o | 40   GPIO21/PWR_LED
              +-----+-----+

  Pins used by this HAT:
    Pin 12 (GPIO18) — Fan MOSFET gate
    Pin 15 (GPIO22) — HDD LED sense input
    Pin 18 (GPIO24) — Power button output
    Pin 22 (GPIO25) — Reset button output
    Pin 40 (GPIO21) — Power LED sense input
    Pin 3  (GPIO2)  — I2C SDA (breakout)
    Pin 5  (GPIO3)  — I2C SCL (breakout)
    Pin 8  (GPIO14) — UART TX (breakout)
    Pin 10 (GPIO15) — UART RX (breakout)
```

### J2 — ATX Front Panel (2x5 Pin Header)

Standard ATX front panel header pinout. Connect to ZimaCube motherboard front panel header with ribbon cable.

```
            +----------+----------+
  PWR_BTN+  | 1  o   o | 2  PWR_BTN-
      RST+  | 3  o   o | 4  RST-
  PWR_LED+  | 5  o   o | 6  PWR_LED-
  HDD_LED+  | 7  o   o | 8  HDD_LED-
        NC  | 9  o   o | 10 GND
            +----------+----------+
```

### J3 — USB-C Receptacle (Power Input + Data Breakout)

Primary purpose: 5V/3A power input. VBUS is fused (F1, 3A PPTC) and diode-protected (D5, SS14 Schottky) before reaching the Pi 5V rail via GPIO pins 2/4. J3's D+/D- data lines pass through U5 (USBLC6-2SC6 TVS/ESD protection) and break out to J4. **Note:** The Pi 4 has no USB data on its GPIO header — J3/J4 data lines are independent of the Pi's own USB-C port.

### J4 — USB Data Breakout (1x4 Header)

Breaks out the D+/D- data lines from J3 through U5 ESD protection. **In v1, this header is unused** — the Pi's own USB-C port handles OTG/KVM data via a MOGOOD splitter cable. J4 is provided for future board revisions or alternative wiring.

```
  +-------+
  | 1  5V |
  | 2  D- |  (from J3 via U5 TVS)
  | 3  D+ |  (from J3 via U5 TVS)
  | 4 GND |
  +-------+
```

### J5 — Fan (2-pin JST-XH 2.5mm)

```
  +-------+
  | 1  +  | (switched 5V, via Q1 MOSFET)
  | 2  -  | (GND)
  +-------+
```

### J6 — I2C Breakout (1x4 Header)

```
  +--------+
  | 1 3.3V |
  | 2  SDA | (GPIO2, Pi pin 3)
  | 3  SCL | (GPIO3, Pi pin 5)
  | 4  GND |
  +--------+
```

### J7 — UART Breakout (1x3 Header)

```
  +-------+
  | 1  TX | (GPIO14, Pi pin 8)
  | 2  RX | (GPIO15, Pi pin 10)
  | 3 GND |
  +-------+
```

## Pi GPIO Usage Summary

| BCM GPIO | Pi Pin | Direction | Function |
|----------|--------|-----------|----------|
| GPIO2 | 3 | I/O | I2C SDA (J6 breakout) |
| GPIO3 | 5 | I/O | I2C SCL (J6 breakout) |
| GPIO14 | 8 | Output | UART TX (J7 breakout) |
| GPIO15 | 10 | Input | UART RX (J7 breakout) |
| GPIO18 | 12 | Output | Fan PWM (Q1 MOSFET gate) |
| GPIO21 | 40 | Input | ATX PWR_LED sense (U3 collector) |
| GPIO22 | 15 | Input | ATX HDD_LED sense (U4 collector) |
| GPIO24 | 18 | Output | ATX Power button (U1 LED anode) |
| GPIO25 | 22 | Output | ATX Reset button (U2 LED anode) |

## Bill of Materials (BOM)

### Active Components

| Ref | Value | Package | Description | MPN | Mouser | LCSC |
|-----|-------|---------|-------------|-----|--------|------|
| U1-U4 | PC817C | DIP-4 (7.62mm) | Optocoupler, phototransistor output | PC817X2CSZ9F | 852-PC817X2CSZ9F | C66583 |
| U5 | USBLC6-2SC6 | SOT-23-6 | USB ESD/TVS protection | USBLC6-2SC6 | 511-USBLC6-2SC6 | C7519 |
| Q1 | 2N7002 | SOT-23 | N-channel MOSFET, 60V/300mA | 2N7002 | 512-2N7002 | C8545 |

### Diodes

| Ref | Value | Package | Description | MPN | Mouser | LCSC |
|-----|-------|---------|-------------|-----|--------|------|
| D1 | Green LED | 3mm THT | Power good indicator | LTL-4231N | 859-LTL-4231N | C72043 |
| D2 | Blue LED | 3mm THT | ATX power state indicator | LTL-4231B (blue) | 859-LTL-4236 | C72041 |
| D3 | Yellow LED | 3mm THT | HDD activity indicator | LTL-4231Y | 859-LTL-4231NY | C72038 |
| D5 | SS14 | SMA (DO-214AC) | Schottky rectifier, 40V/1A | SS14 | 833-SS14-E3/61T | C2480 |
| D6 | 1N4148 | DO-35 | Small signal diode, fan flyback | 1N4148 | 512-1N4148 | C14516 |

### Passive Components

| Ref | Value | Package | Description | MPN | Mouser | LCSC |
|-----|-------|---------|-------------|-----|--------|------|
| R1-R4 | 220R 1/4W | Axial (DIN0207) | Current limiting resistors | MFR-25FBF52-220R | 603-MFR-25FBF52-220R | C17557 |
| R5 | 10k | 0805 SMD | Gate pull-down for Q1 | RC0805FR-0710KL | 603-RC0805FR-0710KL | C17414 |
| R7, R8 | 4.7k 1/4W | Axial (DIN0207) | Pull-up resistors (3.3V) | MFR-25FBF52-4K7 | 603-MFR-25FBF52-4K7 | C17673 |
| R9-R11 | 1k 1/4W | Axial (DIN0207) | LED series resistors | MFR-25FBF52-1K | 603-MFR-25FBF52-1K | C17513 |
| C1 | 100uF 16V | Radial D6.3mm | Electrolytic bulk decoupling | UVR1C101MPD1TD | 647-UVR1C101MPD1TD | C43341 |
| C2 | 100nF 50V X7R | 0805 SMD | Ceramic bypass capacitor | CC0805KRX7R9BB104 | 603-CC0805KRX7R9104 | C49678 |
| F1 | 3A hold | 1812 SMD | Resettable PTC fuse | MF-MSMF300/33X | 652-MF-MSMF300/33X | C369159 |

### Connectors

| Ref | Value | Package | Description | MPN | Mouser | LCSC |
|-----|-------|---------|-------------|-----|--------|------|
| J1 | 2x20 Female | 2.54mm vertical | Pi GPIO socket (bottom mount) | PPTC202LFBN-RC | 649-PPTC202LFBN-RC | C2977587 |
| J2 | 2x5 Male | 2.54mm vertical | ATX front panel header | 67997-210HLF | 649-67997-210HLF | C2685037 |
| J3 | USB-C Receptacle | SMD | Power input | USB4085-GF-A | 640-USB4085-GF-A | C2688568 |
| J4 | 1x4 Male | 2.54mm vertical | USB data breakout (from J3) | 68000-104HLF | 649-68000-104HLF | C2718274 |
| J5 | JST-XH 2-pin | 2.5mm vertical | Fan header | B2B-XH-A(LF)(SN) | 649-B2B-XH-ALF-SN | C158012 |
| J6 | 1x4 Male | 2.54mm vertical | I2C breakout | 68000-104HLF | 649-68000-104HLF | C2718274 |
| J7 | 1x3 Male | 2.54mm vertical | UART breakout | 68000-103HLF | 649-68000-103HLF | C2718273 |

### Hardware

| Ref | Description | Qty | Notes |
|-----|-------------|-----|-------|
| H1-H4 | M2.5 mounting holes | 4 | Plated, 2.7mm drill |
| -- | M2.5 x 11mm standoff | 4 | Nylon or brass, for Pi HAT mounting |
| -- | M2.5 x 6mm screw | 8 | Pan head, for standoffs |

### Quick-Buy Links (Amazon Alternatives)

For prototyping, these multi-packs cover most of the BOM:

- **PC817 DIP-4 optocouplers** — search "PC817 optocoupler DIP-4" (10-pack ~$5)
- **2N7002 SOT-23** — search "2N7002 MOSFET SOT-23" (50-pack ~$5)
- **USBLC6-2SC6 SOT-23-6** — search "USBLC6-2SC6" (~$3 for 5)
- **3mm LED assortment** — search "3mm LED kit green blue yellow" (~$6)
- **1/4W resistor kit** — search "1/4W metal film resistor kit" (~$10, covers all THT values)
- **0805 resistor kit** — search "0805 SMD resistor kit" (~$8, covers R5)
- **USB-C receptacle GCT USB4085** — search "USB4085-GF-A" (~$2 each)
- **JST-XH 2-pin connector** — search "JST XH 2 pin connector" (~$5 for 20)
- **2x20 female header 2.54mm** — search "2x20 GPIO header female" (~$3)
- **M2.5 standoff kit** — search "M2.5 nylon standoff kit raspberry pi" (~$6)

## Assembly Guide

### Tools Required

- Soldering iron (temperature-controlled, 300-350C)
- Solder (0.6-0.8mm rosin core, 63/37 or lead-free)
- Flux pen (for SMD work)
- Fine-tip tweezers
- Solder wick or desoldering pump
- Multimeter
- Magnifying glass or loupe (for SMD inspection)

### Component Placement Map

```
  +---------------------------------------------------------------+
  |  [H1]                                               [H2]      |
  |                                                                |
  |  (D1)(D2)(D3)    [R9][R10][R11]                               |
  |  GRN BLU YEL                                                  |
  |                                                                |
  |  [U1 PC817]  [R1 220R]    [J2 ATX 2x5]                       |
  |  [U2 PC817]  [R2 220R]                                        |
  |  [U3 PC817]  [R3 220R]  [R7 4.7k]                            |
  |  [U4 PC817]  [R4 220R]  [R8 4.7k]                            |
  |                                                                |
  |  [J3 USB-C]  [F1]  [D5]  [C1]  [C2]                          |
  |              (SMD)  (SMD) (THT) (SMD)                          |
  |                                                                |
  |  [U5 USBLC6] [J4 OTG]                                        |
  |  (SOT-23-6)                                                    |
  |                                                                |
  |  [Q1 2N7002] [R5 10k] [D6 1N4148] [J5 FAN]                   |
  |  (SOT-23)    (0805)                (JST-XH)                   |
  |                                                                |
  |  [J6 I2C]  [J7 UART]                                         |
  |                                                                |
  |  [H3]      +==================================+      [H4]     |
  |            |  J1  2x20 GPIO (BOTTOM SIDE)     |               |
  |            +==================================+               |
  +---------------------------------------------------------------+
```

### Step-by-Step Assembly

**Solder SMD components first (top side, F.Cu):**

1. **U5 (USBLC6-2SC6, SOT-23-6)** — Apply flux, tack one pad, then solder remaining pins. Pin 1 dot faces away from board edge.

2. **Q1 (2N7002, SOT-23)** — Pin 1 (gate) is the left pin when the flat side faces you. Tack and solder.

3. **R5 (10k, 0805)** — Gate pull-down for Q1. Orientation doesn't matter.

4. **C2 (100nF, 0805)** — Bypass cap near power input. Orientation doesn't matter.

5. **F1 (PPTC 3A, 1812)** — Resettable fuse. Orientation doesn't matter.

6. **D5 (SS14, SMA)** — **Polarity matters!** Cathode band faces toward the +5V rail (away from USB-C connector).

7. **J3 (USB-C receptacle)** — Align carefully, tack shield pins first, then solder signal pins. Inspect under magnification.

**Solder THT components (top side, F.Cu):**

8. **U1-U4 (PC817, DIP-4)** — **Pin 1 dot/notch orientation matters!** Pin 1 (anode) should face toward the GPIO edge of the board. Solder one pin, verify alignment, then complete.

9. **R1-R4 (220R, axial)** — Current limiters for optocouplers. Orientation doesn't matter.

10. **R7, R8 (4.7k, axial)** — Pull-up resistors. Orientation doesn't matter.

11. **R9-R11 (1k, axial)** — LED series resistors. Orientation doesn't matter.

12. **D1 (Green LED), D2 (Blue LED), D3 (Yellow LED)** — **Polarity matters!** Long leg = anode (+), flat side/short leg = cathode (-). Cathode goes toward GND.

13. **D6 (1N4148, DO-35)** — **Polarity matters!** Black band = cathode. Install across fan header.

14. **C1 (100uF electrolytic, radial)** — **Polarity matters!** Negative stripe faces GND. Positive lead is longer.

15. **J2 (2x5 pin header)** — ATX front panel. Solder from top.

16. **J4 (1x4 pin header)** — USB OTG data out.

17. **J5 (JST-XH 2-pin)** — Fan connector.

18. **J6 (1x4 pin header)** — I2C breakout.

19. **J7 (1x3 pin header)** — UART breakout.

**Solder GPIO header (bottom side, B.Cu):**

20. **J1 (2x20 female header)** — **This goes on the BOTTOM of the board** so it plugs onto the Pi's GPIO pins. Insert from the bottom, solder from the top. Use the Pi itself as an alignment jig (place header on Pi pins, set board on top, solder).

### Post-Assembly Checks

1. **Visual inspection** — Check all solder joints, especially SMD. Look for bridges on J3 USB-C and U5.
2. **Continuity test** — Verify no shorts between +5V and GND, +3.3V and GND.
3. **Polarity check** — Verify D1-D3 LEDs, D5 Schottky, D6 flyback, C1 electrolytic orientation.
4. **Optocoupler orientation** — Pin 1 dots on U1-U4 all face the same direction.

## PiKVM Software Configuration

### Override Configuration

Edit `/etc/kvmd/override.yaml` on your PiKVM:

```yaml
kvmd:
    gpio:
        drivers:
            power_btn:
                type: gpio
                pin: 24
                inverted: false
            reset_btn:
                type: gpio
                pin: 25
                inverted: false
        scheme:
            power:
                driver: power_btn
                pin: 0
                mode: output
                pulse:
                    delay: 0.1
                    max_delay: 0.1
            reset:
                driver: reset_btn
                pin: 0
                mode: output
                pulse:
                    delay: 0.1
                    max_delay: 0.1
            power_led:
                pin: 21
                mode: input
            hdd_led:
                pin: 22
                mode: input
```

### Fan Control (Optional PWM)

Add to `/boot/config.txt`:

```
dtoverlay=pwm,pin=18,func=2
```

Or control via GPIO directly:

```bash
# Turn fan on
echo 18 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio18/direction
echo 1 > /sys/class/gpio/gpio18/value

# Turn fan off
echo 0 > /sys/class/gpio/gpio18/value
```

## Ordering PCBs from JLCPCB

### Generating Gerber Files

1. Open `pikvm-zimacube-hat.kicad_pcb` in KiCad
2. **File > Plot** (or **File > Fabrication Outputs > Gerbers**)
3. Set output directory to `gerbers/`
4. Select layers:
   - F.Cu, B.Cu
   - F.SilkS, B.SilkS
   - F.Mask, B.Mask
   - Edge.Cuts
5. Click **Plot**
6. Click **Generate Drill Files** with these settings:
   - Drill file format: Excellon
   - Oval holes drill mode: Use route command
   - Map file format: Gerber X2
   - Drill origin: Absolute
7. Click **Generate Drill File**
8. Zip the entire `gerbers/` directory

### JLCPCB Order Settings

1. Go to [jlcpcb.com](https://jlcpcb.com) and click **Order now**
2. Upload your gerber .zip file
3. Configure:

| Setting | Value |
|---------|-------|
| Base Material | FR-4 |
| Layers | 2 |
| Dimensions | 65 x 56 mm (auto-detected) |
| PCB Qty | 5 (minimum) |
| PCB Thickness | 1.6 mm |
| PCB Color | Green (cheapest) or your preference |
| Surface Finish | HASL (lead-free) |
| Copper Weight | 1 oz |
| Via Covering | Tented |
| Remove Order Number | Specify a location (or Yes for clean board) |
| Confirm Production File | Yes (review gerbers before production) |

4. Add to cart, typical cost is $2-5 for 5 boards + ~$5 shipping
5. Production takes 1-3 days, shipping 5-15 days depending on method

### SMD Assembly (Optional)

JLCPCB offers SMT assembly for the SMD components. To use this:

1. Generate a BOM CSV and Pick-and-Place (CPL) file from KiCad
2. Upload during JLCPCB order process under "SMT Assembly"
3. SMD parts that can be assembled: U5, Q1, R5, C2, F1, D5
4. THT components (optocouplers, LEDs, resistors, connectors) must be hand-soldered

## Design Notes

- All THT components on F.Cu (top). GPIO header J1 on B.Cu (bottom).
- SMD components (U5, Q1, R5, F1, D5, C2) on F.Cu top side.
- Ground pour on B.Cu covers full board minus 0.5mm edge clearance.
- Power tracks (+5V, VBUS): 0.8mm minimum width. Signal tracks: 0.25mm.
- USB data lines (D+/D-): route as matched-length pair, 0.25mm, avoid vias.
- Courtyard clearances checked around J1 socket area.
- PC817 optocouplers provide galvanic isolation between Pi GPIO and ATX signals.
- Pull-up resistors R7/R8 on sense channels ensure clean HIGH when ATX LEDs are off (active-low output from optocoupler collector).

## Troubleshooting

| Symptom | Check |
|---------|-------|
| **Pi or ZimaCube damage / magic smoke** | **STOP. Disconnect everything.** You likely have two 5V sources fighting. See [Safety Warning](#safety-warning-dual-5v-power-conflict). The USB data cable to the Pi MUST have VCC disconnected. Use a MOGOOD OTG splitter. |
| Green LED (D1) doesn't light | Verify USB-C power, check F1 fuse, verify D5 orientation |
| Can't press power button via PiKVM | Check U1 orientation, verify R1 solder joints, test GPIO24 |
| Power LED sense not working | Check U3 orientation, verify R7 pull-up, test GPIO21 reads LOW when ATX LED is on |
| Fan doesn't spin | Verify Q1 orientation (pin 1=gate), check R5, test GPIO18 HIGH |
| USB OTG not working | Inspect J3 solder joints, verify U5 TVS orientation, check D+/D- continuity |

## License

Hardware design copyright 2026 Wayward Signal Systems. Released under [CERN-OHL-P v2](https://ohwr.org/cern_ohl_p_v2.txt).
