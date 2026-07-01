# whatakeyboard — Build Roadmap

A fully custom mechanical keyboard built from a 60-key layout, reduced to **letter keys only** on the physical plate, with numbers, punctuation, and modifiers accessed through two Fn keys on layered layouts. Everything except keycaps and switches is built or modified by hand.

## Goals

| Component | Approach |
|-----------|----------|
| Top plate | Buy standard 60% plastic plate; cut down to 26 letter keys + 2 Fn keys |
| PCB / wiring | Hand-wired matrix connected to an STM32 dev board |
| Bottom plate | Cardboard base + foam sheet for sound dampening and stabilization |
| Keycaps & switches | Purchased (not customized) |
| Firmware | Custom or QMK-compatible layer logic flashed to the STM32 |

---

## Physical Layout

Start from a standard 60% plate, remove all non-letter holes, and keep **26 letter keys** + **2 Fn keys** (Fn1, Fn2).

```
Row 1:  Q  W  E  R  T  Y  U  I  O  P
Row 2:  A  S  D  F  G  H  J  K  L
Row 3:  Z  X  C  V  B  N  M
Row 4:       [Fn1]         [Fn2]
```

> **Note:** Exact Fn1 / Fn2 positions (corner vs. thumb-cluster) must be decided before cutting the plate.

---

## Layer Map

| Layer | Trigger | Contents |
|-------|---------|----------|
| **0 — Base** | Default | Letters `A`–`Z` |
| **1 — Fn1** | Hold Fn1 | Numbers on row-1 letters; punctuation on free slots |
| **2 — Fn2** | Hold Fn2 | Shift, Ctrl, Tab, Alt, Super |

### Layer 1 — Fn1 (numbers + punctuation)

**Numbers** — row 1 letter keys output digits:

| Physical key | Output |
|---|---|
| Q | 1 |
| W | 2 |
| E | 3 |
| R | 4 |
| T | 5 |
| Y | 6 |
| U | 7 |
| I | 8 |
| O | 9 |
| P | 0 |

**Punctuation** — assign to remaining free letter slots (finalize before soldering):

| Symbol | Assigned key (TBD) |
|--------|-------------------|
| `[` | |
| `]` | |
| `;` | |
| `'` | |
| `,` | |
| `.` | |
| `/` | |

### Layer 2 — Fn2 (modifiers)

| Modifier | Assigned key (TBD) |
|----------|-------------------|
| Left Shift | |
| Right Shift | |
| Left Ctrl | |
| Right Ctrl | |
| Tab | |
| Left Alt | |
| Right Alt | |
| Super (Windows / Meta) | |

> Prefer symmetric placement (left-hand key → left modifier, right-hand key → right modifier).

### Navigation & Editing — Open Decision

Not yet assigned. Candidates to place on Fn1 and/or Fn2:

- Arrow keys (↑ ↓ ← →)
- Backspace, Enter, Esc
- Delete, Insert

**Must be decided in Phase 0** before the matrix size is locked.

---

## Phase 0 — Design & Parts List

### 0.1 Lock specifications

- [ ] Switch type (Cherry MX, Gateron, etc.) and plate cutout size
- [ ] STM32 dev board selection (e.g. Blue Pill / Black Pill / WeAct Mini)
- [ ] Diodes: 1N4148 or 1N4148W, **one per key** (28 minimum)
- [ ] Wire gauge: 30 AWG insulated copper wire recommended
- [ ] 60% plastic plate source (GH60-compatible footprint)
- [ ] Foam type and thickness
- [ ] Cardboard or hardboard for bottom plate

### 0.2 Draw the matrix

- [ ] Count rows × columns to cover all 28 keys (e.g. 4×7)
- [ ] Sketch matrix: assign each key a (row, col) coordinate
- [ ] Count required GPIO pins: `rows + columns` (e.g. 4+7 = 11 pins)
- [ ] Confirm STM32 board has enough free GPIO + one USB port
- [ ] Write out the pin assignment table; commit it to the repo

### 0.3 Choose firmware path

| Option | Pros | Cons |
|--------|------|------|
| **QMK** (if board is supported) | Layer system built-in, large community | Port effort varies per board |
| **Custom (STM32 HAL + TinyUSB)** | Full control, minimal dependencies | More code to write and maintain |
| **ZMK** | Clean layer system | Primarily targets nRF52 (wireless) |

- [ ] Check QMK repository for your STM32 board
- [ ] If not supported, plan a minimal custom firmware project

---

## Phase 1 — Top Plate Modification

### 1.1 Template

- [ ] Print or overlay a 60% plate diagram with target keys highlighted
- [ ] Mark Fn1 and Fn2 positions
- [ ] Verify standard switch spacing: 19.05 mm (0.75 in)

### 1.2 Cut plate

- [ ] Remove switch holes for all non-letter keys (number row, modifiers, space bar, punctuation)
- [ ] Keep holes for 26 letters + 2 Fn keys = 28 total
- [ ] Deburr edges; test-fit one switch in each hole

### 1.3 Validate

- [ ] Mount all switches (dry fit) and check keycap clearance
- [ ] Check for plate flex at cut edges; reinforce with tape or a small brace if needed

---

## Phase 2 — Hand Wiring

### 2.1 Prepare switches

- [ ] Install all switches into the plate
- [ ] Solder one diode per switch (consistent cathode direction across all keys)

### 2.2 Row and column buses

- [ ] Solder row wires across each row of switches
- [ ] Solder column wires down each column
- [ ] Label each row/column to match the matrix diagram from Phase 0

### 2.3 Connect matrix to controller

- [ ] Run row and column wires to STM32 GPIO pins
- [ ] Ensure common ground between controller and matrix
- [ ] Strain-relief all wire bundles (tape or hot glue)

### 2.4 Continuity check

- [ ] Multimeter: pressing each key closes exactly one (row, col) pair
- [ ] No shorts between adjacent rows or columns
- [ ] Diode orientation correct (test with two simultaneous key presses for phantom key check)

---

## Phase 3 — Bottom Plate, Foam & Case

### 3.1 Bottom plate

- [ ] Cut cardboard or hardboard to match top plate footprint
- [ ] Add a cutout or channel for the USB cable and dev board connector
- [ ] Attach top and bottom plate (standoffs, screws, or adhesive)

### 3.2 Foam

- [ ] Layer foam between plate and bottom plate for sound dampening
- [ ] Optional: thin foam under switch area to reduce hollow sound
- [ ] Verify foam does not restrict switch travel

### 3.3 Dev board mounting

- [ ] Secure STM32 board under plate (double-sided tape, standoffs, or small tray)
- [ ] USB port must be accessible without stressing wired connections

---

## Phase 4 — Firmware

### 4.1 Matrix scan

- [ ] Implement row/column GPIO setup and matrix scan loop
- [ ] Add debounce (5–20 ms typical)
- [ ] Map (row, col) → keycode via layer tables

### 4.2 Layer logic

- [ ] **Layer 0:** letters only (default)
- [ ] **Layer 1:** active while Fn1 is held
- [ ] **Layer 2:** active while Fn2 is held
- [ ] Define behavior when both Fn1 and Fn2 are held simultaneously

### 4.3 USB HID

- [ ] Enumerate as a standard USB keyboard
- [ ] Send 6KRO (or NKRO) key reports per scan cycle
- [ ] Test enumeration on Linux, Windows, macOS

### 4.4 Open layout tasks

- [ ] Finalize punctuation key positions on Layer 1
- [ ] Finalize modifier positions on Layer 2
- [ ] Assign navigation/editing keys to layers
- [ ] Document the final keymap in the repo

---

## Phase 5 — Assembly & Testing

### 5.1 Dry assembly

- [ ] Plate + switches + wire harness + foam + bottom plate
- [ ] Install keycaps

### 5.2 Functional test

| Test | Pass |
|------|------|
| Every letter key on Layer 0 | ☐ |
| Numbers 0–9 via Fn1 + row 1 | ☐ |
| All punctuation via Fn1 | ☐ |
| All modifiers via Fn2 | ☐ |
| No ghost keys on common combos | ☐ |
| USB enumeration and reconnect | ☐ |

### 5.3 Feel & sound

- [ ] Adjust foam layers if sound is too hollow or too muted
- [ ] Secure any loose wires or rattling components

---

## Phase 6 — Documentation & Iteration

- [ ] Photograph or diagram the final wiring
- [ ] Commit the final pin map and layer map to the repo
- [ ] Maintain a bill of materials with sources and prices
- [ ] Note known issues and ideas for the next version (metal plate, custom PCB, 3D-printed case)

---

## Bill of Materials (Starter)

| Qty | Part |
|-----|------|
| 1 | 60% plastic plate (GH60-compatible) |
| 28 | Mechanical switches |
| 28 | Diodes (1N4148) |
| 1 | STM32 dev board + USB cable |
| — | Insulated hook-up wire, solder, flux |
| 1 set | Keycaps |
| — | Cardboard or hardboard (bottom plate) |
| — | Foam sheet(s) |
| — | Tools: soldering iron, multimeter, cutting tool (knife / Dremel) |

---

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Plate cracks during cutting | Score slowly; avoid cutting too close to remaining holes |
| Too few GPIO pins | Verify pin count early; add an IO expander if needed |
| Ghost / phantom keys | One diode per switch; verify cathode direction across all keys |
| STM32 board not in QMK | Budget time for a custom firmware port |
| Layer fatigue from too many Fn combos | Finalize nav/editing keys in Phase 0; consider a momentary Layer 3 |

---

## Build Flow

```mermaid
flowchart LR
  A[Phase 0\nSpec & matrix] --> B[Phase 1\nCut plate]
  B --> C[Phase 2\nHand wire]
  C --> D[Phase 3\nBottom + foam]
  D --> E[Phase 4\nFirmware]
  E --> F[Phase 5\nTest]
  F --> G[Phase 6\nDocument]
```

**Recommended order of work:**

1. **Phase 0 first** — do not cut the plate until the matrix and layer maps are written down.
2. **Phase 1 prototype** — score cuts on paper or cardboard before touching the real plate.
3. **Phases 2 & 4 can overlap** — breadboard one row on the STM32 while the plate is being prepared.
4. **Phase 3 last structural step** — finalize bottom plate dimensions only after wire lengths are known.
5. **Navigation/editing keys** — this open item must be closed in Phase 0 before soldering begins.

---

## Immediate Next Actions

1. Choose the STM32 dev board and count available GPIO pins.
2. Draw the 28-key matrix on paper; assign Fn1 and Fn2 positions.
3. Fill in the punctuation assignment table for Layer 1.
4. Decide which layer(s) carry arrows, Backspace, Enter, Esc, Delete, Insert.
5. Order plate, switches, diodes, and the dev board if not already on hand.
