# TaktLight-DMX-Node — Hardware & Firmware Submodule Rules

## Scope

This repository contains the hardware (`hardware/`, KiCad 10), enclosure (`enclosure/`), and firmware for the **TaktLight DMX-Node-4**: a 4-universe isolated USB/Ethernet Art-Net & sACN DMX512/RDM node built on a socketed `W6100-EVB-Pico2` / `Raspberry Pi Pico 2` (`RP2350`) carrier PCB.

---

## Mandatory Hardware Engineering Rules

### 1. KiCad 10 File & Programmatic Edit Safety
- **Absolute Pad Rotations:** KiCad `.kicad_pcb` stores every pad's `(at lx ly abs_angle)` as an **absolute** board rotation. Whenever rotating a footprint programmatically, update every internal pad's angle to match (`pad_angle = (old_angle + delta) % 360`) and verify via `kicad-cli pcb drc` (`lib_footprint_mismatch` and pad geometry).
- **Mandatory Zone Refill After Copper Edits:** Never leave stale filled copper polygons after moving footprints, vias, or traces. Always refill and save zones via KiCad's bundled Python (`D:\Program Files\KiCad\10.0\bin\python.exe` → `pcbnew.ZONE_FILLER(b).Fill(b.Zones())`).
- **Headless Verification Gate:** After any schematic or PCB edit, run:
  - `kicad-cli sch erc --severity-all` → must pass with **0 errors, 0 warnings**.
  - `kicad-cli pcb drc --severity-all` → must pass with **0 errors, 0 unconnected pads**, **0 `silk_overlap`**, **0 `silk_over_copper`**, **0 `courtyards_overlap`**, and **0 `clearance` violations**.
  - `kicad-cli pcb render` (top & bottom) → visually inspect changes before declaring done.

### 2. Galvanic Isolation & Mechanical Safety
- **5 Independent Ground Domains:** `GND` (logic/MCU/buck) and `GND_ISO_1`–`GND_ISO_4` (CH1–CH4). Never bridge domains with copper pours, tracks, or conductive hardware.
- **Isolation Clearances (`.kicad_dru`):** Maintain `>= 2.5 mm` logic-to-isolated (`DMX_Isolation_Logic_To_Isolated`) and inter-channel (`DMX_Isolation_Inter_Channel`) clearance. Keep zero copper (`F.Cu` and `B.Cu`) directly under `U2`–`U5` (`CA-IS3092VW`).
- **Inter-XLR Support Holes (`H5`–`H7`):** `3.2 mm` NPTH holes centered in the `4.0 mm` copper-free isolation trenches between `J2`–`J5` (`X = 69, 102, 135; Y = 130`). Strictly **3D-printed plastic pins or nylon hardware only** — never metal M3 screws/standoffs.
- **USB-C Keep-Out Corridor:** `U1`'s USB-C port faces `-X` at `(85.5, 65.5)`. Keep `Y = 59.5–71.5 mm` (`X = 50–85.5 mm`) free of tall components (`> 3 mm`) so straight or right-angle USB-C plugs clear the board cleanly.

### 3. Power & Buck Converter Design (`TPS5430DDAR`, `U6`)
- **Output ESR Stability:** `TPS5430` is voltage-mode with internal Type-III compensation requiring `30–150 mΩ` output ESR. Never run all-ceramic MLCC output filters alone — keep `C30` (`100 µF / 35 V` electrolytic) on `/BUCK_5V3` inline beside `L1`/`C27`/`C28`.
- **Input Hot Loop & 24 V Damping:** Keep `C25` (`100 nF 50 V`) and `C24` (`10 µF 50 V`) within a few millimeters of `U6` Pin 7 (`VIN`) / Pin 6 (`GND`) and `D14` anode (`GND`), backed by bulk electrolytic `C29` (`100 µF / 35 V`) for 24 V hot-plug ringing damping.
- **Voltage Headroom:** Maintain `< 40 V` clamping (`D15` `SMBJ24A`, `V_C = 38.9 V` max) and `60 V` Schottky diodes (`D1/D13/D14/D16` `SS36`) for 12–24 V stage supplies.
- **Feedback Tap:** Tap `/BUCK_5V3` feedback after `C27`/`C28`/`C30` and route away from `C26`/`/BUCK_SW`. Never move `U6` feedback after OR-ing diode `D1` (open-loop risk when `D1` reverse-biases under USB power).

### 4. DMX512-A / RDM & MCU Interface (`CA-IS3092VW` + `RP2350`)
- **`CA-IS3092VW` Pinout:** Pin 14 is `VISOIN` (must tie to Pin 16 `VISO`), Pin 7 `VCCL` = `+3V3`, Pin 1 `VCC` = `5V_DMX`, Pin 10 `SEL` = `GND_ISO_x` (`VISO = 3.3 V`).
- **DMX/RDM Compliance at `VISO = 3.3 V`:** Keep `R31–R38` at `0 Ω` (1206 pads retained for bench tuning) so `|VOD| >= 1.5 V` at the XLR jack, and `R10/11` (and CH2–CH4 equivalents) at `270 Ω` for `> 245 mV` loaded RDM fail-safe bias.
- **RP2350 Constraints:** `GP16`–`GP21` strictly NC (reserved for W6100 SPI); `DE`/`/RE` pull-downs `<= 8.2 kΩ` (`4.7 kΩ` used for RP2350 A2 Erratum E9); 4-pad tactile switches (`SW1`/`SW2`) wired diagonally (Pin 1 + Pin 4).
- **4-Channel Symmetry:** Keep CH1–CH4 on exact `33.00 mm` pitch with unified component placement, 100% `F.Cu` differential `DMX_A`/`DMX_B` routing, and symmetric stitching vias (preserving CH1 `TP5`–`TP8` taps).

### 5. JLCPCB Economic PCBA, BOM & Silkscreen Standards
- **Single-Sided Economic PCBA:** Keep all SMD parts on `F.Cu`, prefer LCSC Basic parts (`$0` feeder fee), and mark all THT parts (`J1`, `J2`–`J5`, `J6`, `U1`) `DNP = Yes`.
- **Mandatory LCSC Part Verification:** Never assume an LCSC code matches a value/footprint — verify exact datasheet ratings (`I_hold`, `V_max`, package dimensions, pad land pattern) before committing to `BOM_LCSC_Rev1.csv` and schematics (e.g., `F1` must be `>= 1 A / 30 V` `C21000`, `L1` `C2849539` requires `L_Sunlord_SWPA6045S`).
- **Silkscreen Standard:** All visible `F.SilkS` text must be `>= 1.00 × 1.00 mm`, `0.18 mm` thickness, upright (`0°` where possible), and `knockout` styled for component references. All physical components must resolve to verified 3D STEP models (`${KICAD10_3DMODEL_DIR}` or `${KIPRJMOD}/3dmodels/`).

---

## Project Skills

- `.agents/skills/hw-audit/SKILL.md` — Full KiCad 10 ERC/DRC, BOM↔PCB parity, silkscreen, 3D model, and JLCPCB pre-order audit.
- `.agents/skills/hw-channel-sync/SKILL.md` — Replicate reference DMX channel (`CH3`) placement, isolated routing, and stitching vias across `CH1`–`CH4`.
- `.agents/skills/hw-export-order/SKILL.md` — Export Gerbers/BOM/CPL via Fabrication Toolkit and step through JLCPCB Economic PCBA ordering and 3D polarity checks.
