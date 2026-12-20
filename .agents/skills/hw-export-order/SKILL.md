---
name: hw-export-order
description: Export JLCPCB fabrication and PCBA files (Gerbers, BOM, CPL) from KiCad 10 using Fabrication Toolkit and walk through the exact JLCPCB Economic PCBA ordering and 3D DFM verification steps.
---

# Hardware Export & JLCPCB Ordering Guide (`hw-export-order`)

Use this runbook to export production files from `hardware/DMX-Node-4.kicad_pcb` and place a verified **JLCPCB Economic PCBA** order.

---

## 1. Pre-Export Gate (Must Pass First)
1. Run `kicad-cli sch erc --severity-all` → **0 errors, 0 warnings**.
2. Refill copper zones (`B` in KiCad PCB Editor, or `pcbnew.ZONE_FILLER(b).Fill(b.Zones())`).
3. Run `kicad-cli pcb drc --severity-all` → **0 errors, 0 unconnected pads, 0 `silk_overlap`, 0 `silk_over_copper`**.
4. Confirm `BOM_LCSC_Rev1.csv` matches all populated PCB footprints and LCSC codes.

---

## 2. Export Production Files (KiCad 10 Fabrication Toolkit)
Open `hardware/DMX-Node-4.kicad_pcb` in KiCad 10 PCB Editor → **Tools → External Plugins → Fabrication Toolkit**:

- **Archive name:** `DMX-Node-4_Rev1.2` (optional)
- **Additional layers:** *(leave blank)*
- `[ ]` **Plot all active layers** — Unchecked
- `[ ]` **Set User.1 as V-Cut layer** — Unchecked
- `[ ]` **Set User.2 as alternative Edge-Cut layer** — Unchecked
- `[x]` **Apply automatic component translations** — **Checked** (applies JLCPCB CPL rotation offsets)
- `[x]` **Apply automatic fill for all zones** — **Checked**
- `[x]` **Exclude DNP components from BOM** — **Checked** (strips THT DNP parts `J1`, `J2–J5`, `J6`, `U1`)
- `[x]` **Open browser after generation** — Optional
- `[x]` **Generate backup files** — Optional

Click **Generate**. Output lands in `hardware/production/` (`gerbers.zip`, `bom.csv`, `positions.csv`).

### Quick Post-Export File Check
- Open `production/bom.csv`: confirm `J1`, `J2–J5`, `J6`, `U1`, `H1–H7`, `JP1–JP4`, and `TP1–TP8` are **not** listed, and every remaining row has a valid `LCSC` code matching `BOM_LCSC_Rev1.csv`.
- Open `production/positions.csv`: confirm all components are on `top` side only (single-sided Economic PCBA).

---

## 3. Order on JLCPCB (Economic PCBA)

### Step A — Bare PCB Upload & Parameters
1. Go to **jlcpcb.com** → **Order Now** → upload `hardware/production/gerbers.zip`.
2. Verify board dimensions auto-detect as **`136.0 × 92.5 mm`** (2-layer).
3. Set PCB options:
   - **Base Material:** FR-4
   - **Layers:** 2
   - **PCB Qty:** 5 (minimum bare PCB qty)
   - **PCB Thickness:** `1.6 mm`
   - **PCB Color:** Your choice (Green = fastest/cheapest; Black/Blue/Matte Black also available)
   - **Silkscreen:** White
   - **Surface Finish:** **LeadFree HASL** (required for Economic PCBA RoHS compliance, or ENIG if preferred)
   - **Outer Copper Weight:** `1 oz`
   - **Confirm Production file:** Optional (`No` for fastest turnaround)

### Step B — PCB Assembly (PCBA) Settings
1. Toggle **PCB Assembly** ON.
2. **PCBA Type:** **Economic** (single-sided SMD, lowest setup fee).
3. **Assembly Side:** **Top Side**.
4. **PCBA Qty:** `2` (recommended for first Rev 1.2 bench bring-up) or `5`.
5. **Tooling Holes:** **Added by JLCPCB** (default for Economic).
6. **Confirm Parts Placement:** **Yes** (lets you inspect final rotations in JLCPCB's 3D viewer).
7. Click **Next**.

### Step C — BOM & CPL Upload + Stock Verification
1. Upload `hardware/production/bom.csv` (BOM) and `hardware/production/positions.csv` (CPL).
2. Click **Process BOM & CPL**.
3. Verify all **Basic** parts (`$0` feeder fee) and check live stock on **Extended** parts:
   - `F1` (`C21000`, `1.1 A / 33 V` 1812 PTC)
   - `D15` (`C87268`, `SMBJ24A`)
   - `L1` (`C2849539`, `22 µH / 3 A` 6045 inductor)
   - `C29`, `C30` (`C72478`, `100 µF / 35 V` `6.3×7.7 mm` SMD electrolytic)
   - `U2–U5` (`C7422574`, `CA-IS3092VW`)
   - `D9–D12` (`C2827658`, `SM712`)
   - *(If any Extended part is out of stock, substitute an equivalent part with identical footprint, voltage/current rating, and polarity.)*
4. Confirm **0 unmatched parts** and **0 THT parts** selected (so JLCPCB does not force a Standard PCBA upgrade).

### Step D — Mandatory 3D DFM Placement & Polarity Audit
Before clicking **Save to Cart**, inspect **every polarized component** in JLCPCB's 3D/2D placement viewer and rotate any misaligned part in-browser:
- **`U6` (`TPS5430DDAR`):** Pin-1 dot on top-left (`BOOT`).
- **`U2–U5` (`CA-IS3092VW`):** Pin-1 dot on top-right (logic side, matching silkscreen triangle).
- **`D1`, `D13`, `D14`, `D16` (`SS36`):** Cathode band matches footprint silkscreen bar.
- **`D15` (`SMBJ24A`):** Cathode band toward `/DC_IN_FUSED` (away from `GND`).
- **`D2–D8` (`0603` LEDs):** Cathode mark matches footprint silkscreen cathode bar.
- **`D9–D12` (`SM712` SOT-23):** Single pin (Pin 3, `GND_ISO`) aligned with single-pad side.
- **`C29`, `C30` (`100 µF / 35 V`):** Black stripe (`-` / cathode) on Pad 2 (`GND`), chamfered `+` side on Pad 1 (`/BUCK_VIN` and `/BUCK_5V3`).
- **`SW1`, `SW2` (`TS-1187A`):** All 4 leads centered on the 4 SMD pads.

### Step E — Manual Bench Assembly Parts (DNP)
Order or source separately for hand-soldering after boards arrive:
- `J1`: 5.5 × 2.1 mm horizontal PCB barrel jack (center positive)
- `J2–J5`: 4× right-angle 3-pin PCB XLR (`Neutrik NC3FAH` or verified-pin-drill A-series clone)
- `J6`: 1×3 2.54 mm vertical male pin header
- `U1`: 2× 1×20-pin 2.54 mm vertical female pin headers + `W6100-EVB-Pico2` (or `Pico 2`)
- **Mechanical:** 3D-printed plastic housing pins or nylon M3 hardware only for `H5–H7` (never metal screws/standoffs).
