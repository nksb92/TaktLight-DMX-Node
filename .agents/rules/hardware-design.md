---
trigger: glob
globs:
  - "hardware/**"
description: Hardware design, KiCad 10, galvanic isolation, buck layout, and JLCPCB PCBA guardrails for TaktLight-DMX-Node.
---

# Hardware Design Guardrails (`hardware/**`)

1. **Always verify headlessly after edits:** Run `kicad-cli sch erc --severity-all` (0 errors, 0 warnings) and `kicad-cli pcb drc --severity-all` (0 errors, 0 unconnected pads, 0 `silk_overlap`, 0 `silk_over_copper`).
2. **Always refill copper zones:** After any copper, via, or footprint move in `DMX-Node-4.kicad_pcb`, refill and save zones with KiCad's `pcbnew.ZONE_FILLER(b).Fill(b.Zones())`.
3. **Preserve KiCad absolute pad angles:** Any programmatic footprint rotation must update every internal pad's absolute angle to avoid merged/rotated pads or `lib_footprint_mismatch`.
4. **Enforce 5-domain isolation:** Keep `>= 2.5 mm` clearance across `GND` and `GND_ISO_1`–`GND_ISO_4`, zero copper under `U2`–`U5`, and nylon/plastic-only hardware in `H5`–`H7`.
5. **Protect the USB-C corridor:** Keep `Y = 59.5–71.5 mm` (`X = 50–85.5 mm`) free of components taller than `3 mm`.
6. **Verify LCSC codes & land patterns:** Cross-check exact LCSC MPN, electrical ratings, and footprint pad geometry before updating `BOM_LCSC_Rev1.csv` or schematics.
7. **Silkscreen & 3D consistency:** Keep all visible `F.SilkS` text `>= 1.00 mm`, component references visible (except `H1`–`H7`), `thickness 0.18 mm`, `knockout`, and all physical footprints mapped to valid `.step` models.
