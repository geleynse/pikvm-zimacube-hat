# v1 HAT — PCB Layout Guide

Step-by-step guide for routing the PCB in KiCad. All 35 footprints are already imported from the schematic. You just need to arrange them on the 65×56mm board and route traces.

---

## Setup (Before You Start)

### 1. Board Outline
If there's no edge cut already:
- Switch to **Edge.Cuts** layer
- Draw a **65 × 56 mm** rectangle (standard Pi HAT dimensions)
- Place origin at top-left corner (0,0)

### 2. Mounting Holes
Place H1-H4 at the Pi HAT standard positions:
- H1: (3.5, 3.5)
- H2: (61.5, 3.5)
- H3: (3.5, 52.5)
- H4: (61.5, 52.5)
These are M2.5 holes at 58 × 49mm spacing.

### 3. Design Rules (File → Board Setup → Design Rules)
- Min track width: **0.25mm** (signal), set default to **0.3mm**
- Power track class: **0.8mm** (for +5V, GND power traces)
- Min clearance: **0.2mm**
- Min drill: **0.3mm**
- Create a net class called "Power" with 0.8mm width, assign nets: +5V, GND, VBUS

### 4. Layers
- **F.Cu** — Signal traces + power
- **B.Cu** — Ground pour (copper fill zone, entire board)
- **F.SilkS** — Component labels
- **F.Mask / B.Mask** — Solder mask (auto)

---

## Phase 1: Place Connectors First (The Anchors)

These define where everything else goes. Place them at board edges.

| Ref | Component | Where | Notes |
|-----|-----------|-------|-------|
| **J1** | 2×20 GPIO header | **Bottom-center** of board, centered at (32.5, 28) | Goes on BOTTOM side of PCB — flip to B.Cu. Pin 1 top-left. This is the primary mechanical + electrical connection to Pi. |
| **J2** | 2×5 ATX header | **Top-left edge**, around (8, 5) | Ribbon cable to ZimaCube motherboard. Orient for cable exit toward board edge. |
| **J3** | USB-C receptacle | **Left edge**, around (0, 28) | Power input only. Receptacle should overhang board edge slightly for cable access. SMD — goes on F.Cu. |
| **J5** | Fan JST 2-pin | **Right edge**, around (65, 40) | Fan power out. |
| **J6** | I2C 4-pin header | **Bottom-right**, around (55, 52) | Breakout header. |
| **J7** | UART 3-pin header | **Bottom-right**, around (45, 52) | Next to I2C. |

**Note:** There is no J4 or U5 in v1. OTG data uses an external MOGOOD splitter cable from the Pi's own USB-C port to the ZimaCube motherboard. The HAT only handles power, ATX control, and breakout headers.

**Tip:** Use `Place → Interactive Router Settings → 45° routing` for clean traces.

---

## Phase 2: Place Power Section (Near J3)

Group these close to the USB-C input, left side of board:

| Ref | Component | Placement Notes |
|-----|-----------|----------------|
| **F1** | Polyfuse | Right next to J3 VBUS pin. Inline with power path. |
| **C1** | 100µF electrolytic | Near F1 output. This is the bulk cap — orient for short traces to +5V and GND. |
| **C2** | 100nF ceramic | Right next to C1. HF decoupling — keep traces short. |
| **R11, R12** | 5.1kΩ CC pull-downs | Near J3 CC pins. These tell the USB-C source to provide 5V. |

**Power trace routing order:**
1. J3 VBUS → F1 → +5V rail **(0.8mm wide traces)**
2. +5V rail runs across board top (or as a copper pour region)
3. J3 GND → ground pour (via to B.Cu if needed)
4. C1, C2 bypass: short traces from +5V to GND, close to source

---

## Phase 3: Place ATX Optocoupler Block (Center-Left)

This is the densest section. Group U1-U4 in a vertical column with their associated resistors:

```
  [R1]──[U1]     ATX Power Button    (GPIO24)
  [R2]──[U2]     ATX Reset Button    (GPIO25)
  [R3]──[U3]     ATX PLED Sense      (GPIO21)  + R5 pull-up
  [R4]──[U4]     ATX HDD LED Sense   (GPIO22)  + R6 pull-up
```

**Placement:**
- Stack U1-U4 vertically, centered around y=20-40, x=15-25
- Place R1-R4 horizontally to the left of their optocoupler (input side)
- Place R5, R6 above/beside U3, U4 (pull-up resistors to +3V3)
- All PC817 DIP-4 packages orient the same way (pin 1 dots same direction)

**Routing:**
- GPIO net labels from J1 → R1-R4 → U1-U4 (signal traces, 0.3mm)
- ATX net labels from J2 → U1-U4 phototransistor side
- +3V3 from J1 → R5, R6 (0.3mm signal trace is fine, low current)
- GND vias to B.Cu ground pour

---

## Phase 4: Place Fan Flyback Diode

| Ref | Component | Notes |
|-----|-----------|-------|
| **D4** | 1N4148 | Flyback protection diode across fan header J5. Place close to J5. Cathode to +5V, anode to Q1 drain. |

**Note:** There is no U5 or J4 in v1 — OTG data is handled externally.

---

## Phase 5: Place Fan + LED Section (Right Side)

| Ref | Component | Notes |
|-----|-----------|-------|
| **Q1** | 2N7002 MOSFET | Near J5 fan connector. |
| **R7** | 10kΩ gate pull-down | Next to Q1. |
| **D4** | 1N4148 flyback | Across J5 (if not placed in Phase 4, place here). |
| **D1** | LED Green (power good) | Along bottom edge, visible from bracket window. |
| **D2** | LED Blue (ATX state) | Next to D1. |
| **D3** | LED Yellow (HDD activity) | Next to D2. |
| **R8, R9, R10** | 1kΩ LED resistors | Near their LEDs. |

---

## Phase 6: Ground Pour

1. Switch to **B.Cu** layer
2. **Add Filled Zone** (right toolbar, or `Add → Zone`)
3. Select net: **GND**
4. Draw zone covering entire board (click the 4 corners)
5. Set clearance: **0.3mm**, min width: **0.25mm**
6. **Edge clearance:** 0.5mm from board edge
7. Press **B** to fill zones

---

## Phase 7: Route Signal Traces

Use the **Interactive Router** (`X` key) on F.Cu:

**Routing priority (do these first):**
1. Power traces (+5V, GND vias) — 0.8mm width
2. USB D+/D- — 0.3mm, keep short and parallel
3. GPIO signals to optocouplers — 0.3mm
4. ATX signals to J2 — 0.3mm
5. I2C (SDA/SCL) to J6 — 0.3mm
6. UART (TX/RX) to J7 — 0.3mm
7. Fan PWM to Q1 — 0.3mm

**Tips:**
- Use **vias** to drop GND connections to the B.Cu ground pour (reduces trace clutter on F.Cu)
- Keep power traces wide (0.8mm+) and short
- The ratsnest lines (thin lines showing unrouted connections) guide you — route them all until none remain
- Press **D** to drag traces, **U** to unroute
- `Inspect → Design Rule Check` (DRC) after routing — fix all errors before ordering

---

## Phase 8: Silkscreen + Final Checks

1. Add text labels on F.SilkS:
   - Board name: "ZimaCube PiKVM HAT v1"
   - "WSS" or "waywardsignalsystems.com"
   - Pin 1 markers if not already on footprints
   - "5V IN" near J3, "ATX" near J2, "FAN" near J5
2. Run **DRC** (Inspect → Design Rules Check) — 0 errors required
3. **3D Viewer** (View → 3D Viewer) to sanity-check component placement
4. Check J1 is on the BOTTOM and aligns with Pi GPIO pins
5. Verify mounting holes match Pi 4 hole pattern

---

## Quick Reference: Net Classes

| Net Class | Width | Nets |
|-----------|-------|------|
| Default | 0.3mm | All signals |
| Power | 0.8mm | +5V, GND (via stitch), VBUS |

## Component Count: 30

All through-hole except: J3 USB-C (SMD). No J4, U5, or D5 in v1.
OTG data handled by external MOGOOD splitter cable (Pi USB-C → ZimaCube USB header).

## Quick Reference: KiCad Shortcuts

| Key | Action |
|-----|--------|
| X | Route trace |
| V | Place via (while routing) |
| W | Change trace width (while routing) |
| B | Fill all zones |
| D | Drag |
| M | Move footprint |
| R | Rotate |
| F | Flip to other side |
| N | Toggle ratsnest |
| Ctrl+Shift+D | DRC |

---

**Estimated time:** 1-2 hours for first layout. It's a simple 2-layer board with mostly through-hole parts.
