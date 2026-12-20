---
name: hw-channel-sync
description: Replicate the reference DMX channel (CH3) component placement, isolated-side F.Cu differential routing, and stitching vias uniformly across CH1-CH4 in DMX-Node-4.kicad_pcb.
---

# DMX 4-Channel Layout & Routing Sync (`hw-channel-sync`)

Use this workflow whenever modifying isolated-side placement, routing, or stitching vias on one DMX channel so all 4 channels stay electrically and visually identical.

## Channel Geometry Reference
- **Pitch:** Exact `33.00 mm` center-to-center (`U2` at `X = 52.5`, `U3` at `85.5`, `U4` at `118.5`, `U5` at `151.5`; all at `Y = 96.0, rot = -90°`).
- **XLR Jacks:** `J2` (`56.5`), `J3` (`89.5`), `J4` (`122.5`), `J5` (`155.5`) at `Y = 126.5, rot = -90°` (`rel = (4.00, 30.50)`).
- **Isolated `GND_ISO_x` Zones:** `X = [38, 67]`, `[71, 100]`, `[104, 133]`, `[137, 166]`, `Y = [99.7, 137.9]` (`4.0 mm` copper-free isolation trenches centered at `X = 69, 102, 135`).
- **Reference Channel:** `CH3` (`U4`/`J4`, `dx` offsets: `CH1 = -66.0`, `CH2 = -33.0`, `CH3 = 0.0`, `CH4 = +33.0`).

## Net Mapping (CH3 → CH`n`)
| CH3 Net | Target Channel `n` Net |
| :--- | :--- |
| `/DMX_Channel_3/DMX3_A` | `/DMX_Channel_{n}/DMX{n}_A` |
| `/DMX_Channel_3/DMX3_B` | `/DMX_Channel_{n}/DMX{n}_B` |
| `/DMX_Channel_3/DMX3_XLR_A` | `/DMX_Channel_{n}/DMX{n}_XLR_A` |
| `/DMX_Channel_3/DMX3_XLR_B` | `/DMX_Channel_{n}/DMX{n}_XLR_B` |
| `Net-(JP3-B)` | `Net-(JP{n}-B)` |
| `VISO_3` | `VISO_{n}` |
| `GND_ISO_3` | `GND_ISO_{n}` |

## Procedure
1. **Filter strictly by the 7 isolated net names** (never touch logic-side `Y < 96` tracks).
2. **Deduplicate & clean** CH3 segments (drop any zero-length or overlapping duplicate segments).
3. **Replicate** CH3's isolated segments and stitching vias onto CH1 (`-66.0`), CH2 (`-33.0`), and CH4 (`+33.0`) with mapped net names and fresh UUIDs.
4. **Preserve CH1 test points (`TP5`–`TP8`):** Re-attach short `F.Cu` taps from `VISO_1` → `TP5` `(59.25, 101.25)`, `DMX1_A` → `TP7` `(47.50, 107.25)`, and `DMX1_B` → `TP8` `(53.50, 107.00)`; `TP6` `(62.50, 116.00)` connects directly to `GND_ISO_1`.
5. **Sync footprint placements & pad angles:** Match `(dx, dy, rot)` and absolute pad angles across CH1–CH4.
6. **Refill & verify:** Run `pcbnew.ZONE_FILLER(b).Fill(b.Zones())`, `kicad-cli pcb drc --severity-all` (`0` errors, `0` unconnected), and inspect top + bottom `kicad-cli pcb render` images.
