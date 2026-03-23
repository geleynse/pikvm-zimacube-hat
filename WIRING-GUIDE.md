# v1 HAT Schematic Wiring Guide

Open the schematic in KiCad. Components are already placed. Delete all existing wires (Edit → Select All, then filter to wires, delete). Then re-wire following this guide.

**KiCad shortcuts:**
- `W` — start wire
- `Esc` — cancel/stop wire
- `P` — place power symbol (VCC, GND, +3.3V)
- `L` — place net label
- `G` — grab/move component
- `R` — rotate component

**Tip:** Use net labels instead of long wires. Place a label "GPIO24" on a wire stub — KiCad connects all matching labels electrically.

---

## Step 0: Place Power Symbols

Place these power symbols (Press `P`, search for them):
- `+5V` — wherever 5V is needed
- `GND` — wherever ground is needed
- `+3V3` — wherever 3.3V is needed

---

## Step 1: ATX Power Button (U1 + R1)

**Circuit:** GPIO24 → R1 (220Ω) → U1 (PC817) LED → GND. Phototransistor across ATX pins.

```
Net label "GPIO24" ──→ R1 pin 1
                       R1 pin 2 ──→ U1 pin 1 (anode, LED +)
                                    U1 pin 2 (cathode, LED -) ──→ GND symbol

Net label "ATX_PWR+" ──→ U1 pin 4 (collector)
Net label "ATX_PWR-" ──→ U1 pin 3 (emitter)
```

**Wiring steps:**
1. Place net label "GPIO24" near R1 pin 1 → wire to R1 pin 1
2. Wire R1 pin 2 → U1 pin 1
3. Place GND symbol → wire to U1 pin 2
4. Place net label "ATX_PWR+" → wire to U1 pin 4
5. Place net label "ATX_PWR-" → wire to U1 pin 3

---

## Step 2: ATX Reset Button (U2 + R2)

**Identical to Step 1 but with:**
- Net label "GPIO25" → R2 pin 1
- R2 pin 2 → U2 pin 1
- U2 pin 2 → GND
- Net label "ATX_RST+" → U2 pin 4
- Net label "ATX_RST-" → U2 pin 3

---

## Step 3: ATX Power LED Sense (U3 + R3 + R5)

**Circuit:** ATX LED drives optocoupler, Pi reads state via pull-up.

```
Net label "ATX_PLED+" ──→ R3 pin 1
                          R3 pin 2 (220Ω) ──→ U3 pin 1 (anode)
Net label "ATX_PLED-" ──→ U3 pin 2 (cathode)

+3V3 ──→ R5 pin 1 (4.7kΩ)
          R5 pin 2 ──┬──→ U3 pin 4 (collector)
                     │
                     └──→ Net label "GPIO21"

U3 pin 3 (emitter) ──→ GND
```

**Wiring steps:**
1. Place net label "ATX_PLED+" → wire to R3 pin 1
2. Wire R3 pin 2 → U3 pin 1
3. Place net label "ATX_PLED-" → wire to U3 pin 2
4. Place +3V3 power symbol → wire to R5 pin 1
5. Wire R5 pin 2 → U3 pin 4
6. From the R5/U3 junction, also place net label "GPIO21"
7. Place GND → wire to U3 pin 3

---

## Step 4: ATX HDD LED Sense (U4 + R4 + R6)

**Identical to Step 3 but with:**
- "ATX_HLED+" → R4 → U4 pin 1
- "ATX_HLED-" → U4 pin 2
- +3V3 → R6 (4.7kΩ) → U4 pin 4 + net label "GPIO22"
- U4 pin 3 → GND

---

## Step 5: J2 ATX Front Panel Header (2×5)

Connect the ATX net labels to J2 pins. Standard ATX front panel pinout:

```
J2 pin 1  ──→ Net label "ATX_PLED+"
J2 pin 2  ──→ Net label "ATX_PLED-"
J2 pin 3  ──→ Net label "ATX_PWR+"
J2 pin 4  ──→ Net label "ATX_PWR-"
J2 pin 5  ──→ Net label "ATX_HLED+"
J2 pin 6  ──→ Net label "ATX_HLED-"
J2 pin 7  ──→ Net label "ATX_RST+"
J2 pin 8  ──→ Net label "ATX_RST-"
J2 pin 9  ──→ GND
J2 pin 10 ──→ (key pin, no connect)
```

---

## Step 6: J3 USB-C Power Input

```
J3 VBUS ──→ F1 pin 1 (polyfuse)
             F1 pin 2 ──→ D5 anode (Schottky SS14)
                          D5 cathode ──→ +5V power symbol
                                    ──→ C1 pin 1 (100µF)
                                    ──→ C2 pin 1 (100nF)
             C1 pin 2 ──→ GND
             C2 pin 2 ──→ GND

J3 GND ──→ GND symbol
J3 D+ ──→ Net label "USB_DP"
J3 D- ──→ Net label "USB_DM"
```

---

## Step 7: U5 TVS Diode (USBLC6-2SC6) + J4 OTG Header

```
Net label "USB_DP" ──→ U5 I/O1
Net label "USB_DM" ──→ U5 I/O2
U5 VCC ──→ +5V (or +3V3 depending on datasheet)
U5 GND ──→ GND

U5 I/O1 (output side) ──→ J4 pin 2 (D+)
U5 I/O2 (output side) ──→ J4 pin 3 (D-)
J4 pin 1 ──→ NO CONNECT (VCC deliberately omitted!)
J4 pin 4 ──→ GND
```

**⚠️ J4 pin 1 (VCC) must NOT connect to anything. This is the USB 5V isolation.**

---

## Step 8: Fan Control (Q1 + R7 + D6 + J5)

```
Net label "GPIO18" ──→ Q1 gate (2N7002)
R7 (10kΩ) pin 1 ──→ Q1 gate
R7 pin 2 ──→ GND

J5 pin 1 (fan +) ──→ +5V
J5 pin 2 (fan -) ──→ Q1 drain

Q1 source ──→ GND

D6 (1N4148) cathode ──→ J5 pin 1 (+5V side)
D6 anode ──→ J5 pin 2 (drain side)
```

---

## Step 9: Status LEDs (D1 + R8, D2 + R9, D3 + R10)

**Green LED (power good):**
```
+5V ──→ R8 (1kΩ) ──→ D1 anode (green LED)
D1 cathode ──→ GND
```

**Blue LED (ATX power state) — wired to optocoupler collector for correct polarity:**
```
+3V3 ──→ R10 (1kΩ) ──→ D2 anode (blue LED)
D2 cathode ──→ U3 pin 4 (collector)
```
When ZimaCube is ON → U3 conducts → current flows through D2 → LED ON ✅
When ZimaCube is OFF → U3 off → no current → LED OFF ✅
(GPIO21 still reads the state via R5 pull-up on the same collector node)

**Yellow LED (HDD activity) — same approach:**
```
+3V3 ──→ R11 (1kΩ) ──→ D3 anode (yellow LED)
D3 cathode ──→ U4 pin 4 (collector)
```
When HDD active → U4 conducts → LED ON ✅
(GPIO22 still reads via R6 pull-up on the same collector node)

---

## Step 10: J1 GPIO Header (2×20)

Connect net labels to the appropriate J1 pins:

```
J1 pin 2  ──→ +5V (power to Pi)
J1 pin 4  ──→ +5V (power to Pi)
J1 pin 6  ──→ GND
J1 pin 9  ──→ GND
J1 pin 14 ──→ GND
J1 pin 17 ──→ +3V3 (reference only, Pi provides this)
J1 pin 20 ──→ GND
J1 pin 25 ──→ GND

J1 pin 3  ──→ Net label "GPIO2" (I2C SDA)
J1 pin 5  ──→ Net label "GPIO3" (I2C SCL)
J1 pin 8  ──→ Net label "GPIO14" (UART TX)
J1 pin 10 ──→ Net label "GPIO15" (UART RX)
J1 pin 12 ──→ Net label "GPIO18" (Fan PWM)
J1 pin 15 ──→ Net label "GPIO22" (HDD LED sense)
J1 pin 18 ──→ Net label "GPIO24" (Power button)
J1 pin 22 ──→ Net label "GPIO25" (Reset button)
J1 pin 40 ──→ Net label "GPIO21" (Power LED sense)
```

All other J1 pins: leave unconnected (they pass through to the Pi but we don't use them).

---

## Step 11: I2C Breakout Header (J6, 4-pin)

```
J6 pin 1 ──→ +3V3
J6 pin 2 ──→ Net label "GPIO2" (SDA)
J6 pin 3 ──→ Net label "GPIO3" (SCL)
J6 pin 4 ──→ GND
```

---

## Step 12: UART Breakout Header (J7, 3-pin)

```
J7 pin 1 ──→ Net label "GPIO14" (TX)
J7 pin 2 ──→ Net label "GPIO15" (RX)
J7 pin 3 ──→ GND
```

---

## Step 13: Final Checks

1. **Run ERC** (Inspect → Electrical Rules Check)
2. Fix any unconnected pin warnings
3. Add "no connect" flags (X symbol) to unused J1 pins
4. Verify all power symbols are placed (+5V, +3V3, GND)
5. Verify net labels match between GPIO header and circuit blocks
6. Save!

---

## Connection Summary (all wires)

| From | To | Net |
|------|-----|-----|
| J1 pin 18 | R1 pin 1 | GPIO24 |
| R1 pin 2 | U1 pin 1 | — |
| U1 pin 2 | GND | — |
| U1 pin 4 | J2 pin 3 | ATX_PWR+ |
| U1 pin 3 | J2 pin 4 | ATX_PWR- |
| J1 pin 22 | R2 pin 1 | GPIO25 |
| R2 pin 2 | U2 pin 1 | — |
| U2 pin 2 | GND | — |
| U2 pin 4 | J2 pin 7 | ATX_RST+ |
| U2 pin 3 | J2 pin 8 | ATX_RST- |
| J2 pin 1 | R3 pin 1 | ATX_PLED+ |
| R3 pin 2 | U3 pin 1 | — |
| J2 pin 2 | U3 pin 2 | ATX_PLED- |
| +3V3 | R5 pin 1 | — |
| R5 pin 2 | U3 pin 4 + J1 pin 40 | GPIO21 |
| U3 pin 3 | GND | — |
| J2 pin 5 | R4 pin 1 | ATX_HLED+ |
| R4 pin 2 | U4 pin 1 | — |
| J2 pin 6 | U4 pin 2 | ATX_HLED- |
| +3V3 | R6 pin 1 | — |
| R6 pin 2 | U4 pin 4 + J1 pin 15 | GPIO22 |
| U4 pin 3 | GND | — |
| J3 VBUS | F1 pin 1 | — |
| F1 pin 2 | D5 anode | — |
| D5 cathode | +5V + C1 + C2 | +5V |
| C1, C2 | GND | — |
| J3 D+ | U5 + J4 pin 2 | USB_DP |
| J3 D- | U5 + J4 pin 3 | USB_DM |
| J1 pin 12 | Q1 gate + R7 | GPIO18 |
| R7 | GND | — |
| Q1 drain | J5 pin 2 + D6 anode | — |
| Q1 source | GND | — |
| J5 pin 1 | +5V + D6 cathode | — |
| +5V | R8 → D1 → GND | Power LED |
| +3V3 | R10 → D2 anode, D2 cathode → U3.4 | ATX power mirror |
| +3V3 | R11 → D3 anode, D3 cathode → U4.4 | HDD mirror |
| J6 | +3V3, GPIO2, GPIO3, GND | I2C |
| J7 | GPIO14, GPIO15, GND | UART |
