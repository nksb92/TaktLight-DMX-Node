---
name: hw-audit
description: Run a complete KiCad 10 hardware audit (ERC, DRC, BOM-to-PCB parity, silkscreen sizing/knockout, 3D STEP resolution, buck/isolation checks, and JLCPCB export readiness) on TaktLight-DMX-Node.
---

# Hardware Pre-Order & Post-Edit Audit (`hw-audit`)

Run this checklist before ordering PCBs or after any significant schematic/PCB modification in `hardware/`.

## 1. Headless KiCad 10 Checks
Use KiCad 10 CLI (`D:\Program Files\KiCad\10.0\bin\kicad-cli.exe`):
1. **Schematic ERC:**
   ```powershell
   kicad-cli sch erc --severity-all -o hardware/ERC.rpt hardware/DMX-Node-4.kicad_sch
   ```
   Target: **0 errors, 0 warnings** across all 5 sheets (`DMX-Node-4.kicad_sch` + `dmx_ch1..4.kicad_sch`).
2. **Zone Refill (if PCB was modified):**
   ```powershell
   & 'D:\Program Files\KiCad\10.0\bin\python.exe' -c "import pcbnew; b=pcbnew.LoadBoard('hardware/DMX-Node-4.kicad_pcb'); pcbnew.ZONE_FILLER(b).Fill(b.Zones()); b.Save('hardware/DMX-Node-4.kicad_pcb')"
   ```
3. **PCB DRC:**
   ```powershell
   kicad-cli pcb drc --severity-all -o hardware/DRC.rpt hardware/DMX-Node-4.kicad_pcb
   ```
   Target: **0 errors, 0 unconnected pads, 0 `silk_overlap`, 0 `silk_over_copper`, 0 `courtyards_overlap`, 0 `clearance` violations**.

## 2. BOM, LCSC & Footprint Parity Audit
- Verify 1-to-1 designator, `DNP`, `Value`, `Footprint`, and `LCSC` match between `DMX-Node-4.kicad_pcb` and `BOM_LCSC_Rev1.csv`.
- Confirm every non-Basic / Extended LCSC part has verified datasheet ratings and matching pad land pattern:
  - `F1`: `>= 1.0 A / 30 V` PPTC (`C21000`, `1812`).
  - `L1`: `22 µH / 3 A` 6045 inductor (`C2849539`) on `Inductor_SMD:L_Sunlord_SWPA6045S`.
  - `C29`/`C30`: `100 µF / 35 V` SMD electrolytic (`C72478`, `CP_Elec_6.3x7.7`) — `C29` on `/BUCK_VIN`, `C30` on `/BUCK_5V3` (required for `TPS5430` ESR zero).
  - `D15`: `SMBJ24A` (`C87268`, `< 40 V` clamp); `D1/D13/D14/D16`: `SS36` (`C16015`, `60 V`).
  - `R10/11` (CH1–4): `270 Ω` (`C22966`); `R31–R38`: `0 Ω` (`C17888`).

## 3. Silkscreen, 3D Models & Visual Inspection
- Confirm all visible `F.SilkS` text is `>= 1.00 × 1.00 mm`, and all component references (except `H1`–`H7`) are visible, `0.18 mm` thickness, and `knockout` styled.
- Confirm 100% of physical footprints resolve to existing `.step` files (`${KICAD10_3DMODEL_DIR}` or `${KIPRJMOD}/3dmodels/`).
- Render top and bottom views via `kicad-cli pcb render` and visually inspect:
  - USB-C corridor (`Y = 59.5–71.5 mm`, `X = 50–85.5 mm`) clear of components `> 3 mm` tall.
  - `H5`–`H7` centered in the `4.0 mm` copper-free inter-XLR isolation trenches.
  - Through-hole pins (`J1`, `J2`–`J5`, `J6`, `U1`) centered in PCB drill holes on bottom view.

## 4. JLCPCB Pre-Checkout Checklist
- Export Gerbers + Excellon drills, JLCPCB BOM (DNP rows stripped), and CPL.
- Verify live LCSC stock on Extended parts.
- Inspect every polarized component (`U2`–`U6`, `D1`–`D16`, `C29`–`C30`, `SW1`–`SW2`) in JLCPCB's 3D assembly preview for 90°/180° rotation offsets.
