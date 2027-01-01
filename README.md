# TaktLight DMX-Node-4

Open-hardware **4-universe galvanically isolated USB / Ethernet Art-Net v4 & sACN (ANSI E1.31) DMX512-A / RDM node**, built on a socketed `W6100-EVB-Pico2` / `Raspberry Pi Pico 2` (`RP2350`) carrier PCB.

Designed as the companion hardware node for the **[TaktLight](https://github.com/nksb92/TaktLight)** lighting controller software ([Documentation](https://nksb92.github.io/TaktLight/) · [Releases](https://github.com/nksb92/TaktLight/releases)), while remaining fully standard-compliant for use with any Art-Net or sACN lighting console.

<p align="center">
  <img src="docs/images/pcb-3d-iso.png" alt="TaktLight DMX-Node-4 Rev 1.2 — 3D Isometric View" width="900">
</p>

---

## PCB & 3D Views (Rev 1.2)

| 3D Top View | 3D Bottom View (5 Isolated Ground Domains) |
| :---: | :---: |
| ![3D Top View](docs/images/pcb-3d-top.png) | ![3D Bottom View](docs/images/pcb-3d-bottom.png) |

<details>
<summary><strong>2D PCB Copper & Silkscreen Layout (Vector SVG)</strong></summary>
<br>
<p align="center">
  <img src="docs/images/pcb-layout.svg" alt="TaktLight DMX-Node-4 Rev 1.2 — 2D PCB Layout" width="900">
</p>
</details>

---

## Companion Software — TaktLight

This node is engineered to pair directly with **[TaktLight](https://github.com/nksb92/TaktLight)** — an offline-first, Ethernet-native DMX512 lighting controller and show designer built with Tauri v2 (Rust + React/TypeScript):

- **Repository:** [github.com/nksb92/TaktLight](https://github.com/nksb92/TaktLight)
- **User Manual & Setup Guides:** [nksb92.github.io/TaktLight](https://nksb92.github.io/TaktLight/)
- **Prebuilt Releases (Windows & Linux):** [github.com/nksb92/TaktLight/releases](https://github.com/nksb92/TaktLight/releases)

---

## Hardware Specifications (Rev 1.2)

| Feature | Specification |
| :--- | :--- |
| **Board Dimensions** | `136.10 × 92.60 mm`, 2-layer `1.6 mm` FR4, single-sided SMD (JLCPCB Economic PCBA) |
| **MCU / Ethernet Module** | Socketed `W6100-EVB-Pico2` (`RP2350` + WIZnet `W6100` Ethernet + USB-C) or `Raspberry Pi Pico 2` via 2× 20-pin 2.54 mm female headers (`U1`) |
| **DMX512-A / RDM Ports** | 4× independent right-angle PCB-mount 3-pin XLR female (`J2`–`J5`, Neutrik `NC3FAH` / A-series compatible, `33.0 mm` pitch) |
| **Isolated Transceivers** | 4× `CA-IS3092VW` (`SOIC-16W`) integrated isolated RS-485 transceivers with onboard DC-DC (`VISO = 3.3 V`, `VCCL = 3.3 V`, `VCC = 5 V`) |
| **Galvanic Isolation** | 5 physically separated ground domains (`GND` + `GND_ISO_1`–`GND_ISO_4`), `>= 2.5 mm` logic-to-isolated and inter-channel clearance, zero copper under `U2`–`U5` |
| **Bus Protection & Conditioning** | Per port: `SM712` (`-7 V` to `+12 V`) asymmetric ESD/surge TVS (`D9`–`D12`), `120 Ω` (`1206`, `0.25 W`) termination via Normally-Closed solder jumper (`JP1`–`JP4`), `270 Ω` RDM fail-safe bias |
| **Power Input (Dual OR-ing)** | **12–24 V DC** `5.5 × 2.1 mm` center-positive barrel jack (`J1`) → `1.1 A / 33 V` PTC polyfuse (`F1`) → `SMBJ24A` OVP TVS (`D15`, `38.9 V` max clamp) → `SS36` reverse-polarity diode (`D16`) → `TPS5430DDAR` (`U6`, `5.5–36 V`, `3 A`) buck converter (`5.29 V` before OR-ing diode `D1`) OR **5 V USB `VBUS`** via `SS36` (`D13`) |
| **Status & Controls** | 4× universe activity LEDs (`U1`–`U4`), `OK` (green) & `ERR` (red) status LEDs, `5V` power LED, `SW1` Config button (`GP22`), `SW2` Reset button (`RUN`), `J6` expansion header (`GP28`, `+3V3`, `GND`) |
| **Mechanical Mounting** | 4× M3 mounting holes (`H1`–`H4`) on logic side + 3× `3.2 mm` NPTH inter-XLR support holes (`H5`–`H7`) in the `4.0 mm` isolation trenches (**plastic/nylon hardware only** — never metal screws/standoffs) |
| **Verification Status** | KiCad 10 ERC: **0 errors, 0 warnings** ([`ERC.rpt`](hardware/ERC.rpt)) · DRC: **0 errors, 0 unconnected pads** ([`DRC.rpt`](hardware/DRC.rpt)) |

---

## Pinout (`W6100-EVB-Pico2` / `Raspberry Pi Pico 2`)

| Function | Pico GPIO | Carrier PCB Connection |
| :--- | :--- | :--- |
| **DMX Universe 1–4 TX** | `GP2`–`GP5` | `U2`–`U5` `DI` |
| **DMX/RDM Universe 1–4 RX** | `GP0`, `GP1`, `GP26`, `GP27` | `U2`–`U5` `RO` (`10 kΩ` pull-up to `+3V3`) |
| **DMX/RDM `DE` / `/RE`** | `GP6`–`GP9` | `U2`–`U5` `DE` + `/RE` tied (`4.7 kΩ` pull-down to `GND`, RP2350 E9 safe) |
| **Universe Activity LEDs (U1–U4)** | `GP10`, `GP11`, `GP14`, `GP15` | `D3`–`D6` (`330 Ω` to `GND`) |
| **Status LEDs (`OK` / `ERR`)** | `GP12` (Green), `GP13` (Red) | `D7`, `D8` (`330 Ω` to `GND`) |
| **W6100 Ethernet SPI** | `GP16`–`GP21` | **NC** (reserved on `W6100-EVB-Pico2`) |
| **Config / Factory Reset Button** | `GP22` | `SW1` (`10 kΩ` pull-up + `100 nF` debounce) |
| **Hardware Reset Button** | `RUN` (Pin 30) | `SW2` to `GND` |
| **Expansion / Spare GPIO** | `GP28` | `J6` (`GP28`, `+3V3`, `GND`) |

---

## Repository Structure

```text
TaktLight-DMX-Node/
├── docs/
│   └── images/                  # Rendered 2D layout SVG & 3D PNG views
├── hardware/
│   ├── DMX-Node-4.kicad_pro     # KiCad 10 project file
│   ├── DMX-Node-4.kicad_sch     # Top-level schematic (power, MCU, UI)
│   ├── dmx_ch1..4.kicad_sch     # Hierarchical isolated DMX channel sheets
│   ├── DMX-Node-4.kicad_pcb     # 2-layer PCB layout (Rev 1.2)
│   ├── DMX-Node-4.kicad_dru     # Custom >= 2.5 mm galvanic isolation DRC rules
│   ├── DMX-Node-4.kicad_sym     # Project-local symbol library
│   ├── DMX-Node-4.pretty/       # Project-local footprints (Pico carrier, SW, M3)
│   ├── 3dmodels/                # Local 3D STEP models (NC3FAH XLR, TS-1187A)
│   ├── BOM_LCSC_Rev1.csv        # Complete BOM with LCSC part numbers & tiers
│   ├── ERC.rpt / DRC.rpt        # KiCad 10 verification reports
│   └── production/              # Ready-to-order JLCPCB Rev 1.2 Gerber, BOM & CPL files
└── LICENSE                      # MIT License
```

---

## Manufacturing & Assembly (JLCPCB Economic PCBA)

Ready-to-upload Rev 1.2 fabrication and SMT assembly files are pre-exported in [`hardware/production/`](hardware/production/):

- **Gerbers & Drills:** [`DMX-Node-4_Rev1.2.zip`](hardware/production/DMX-Node-4_Rev1.2.zip)
- **SMT BOM:** [`DMX-Node-4_Rev1.2_bom.csv`](hardware/production/DMX-Node-4_Rev1.2_bom.csv) (full annotated BOM in [`hardware/BOM_LCSC_Rev1.csv`](hardware/BOM_LCSC_Rev1.csv))
- **Pick-and-Place (CPL):** [`DMX-Node-4_Rev1.2_positions.csv`](hardware/production/DMX-Node-4_Rev1.2_positions.csv)

### Assembly Notes

1. **Single-Sided Economic PCBA:** All SMD components are placed on the top side (`F.Cu`) and optimized around LCSC Basic parts where possible.
2. **Verify 3D Polarity Before Ordering:** Always inspect polarized component orientations in JLCPCB's 3D placement viewer — in particular `U6` (`TPS5430DDAR`), electrolytic capacitors `C29`/`C30`, diodes (`D1`, `D13`–`D16`), LEDs (`D2`–`D8`), and `U2`–`U5` (`CA-IS3092VW`).
3. **Through-Hole Parts (`DNP` — Hand Solder):**
   - `U1`: 2× 1×20-pin `2.54 mm` female headers (socket for `W6100-EVB-Pico2` or `Pico 2`)
   - `J1`: `5.5 × 2.1 mm` horizontal DC barrel jack (center-positive)
   - `J2`–`J5`: 4× right-angle PCB-mount 3-pin XLR female sockets (`NC3FAH` / generic A-series)
   - `J6`: Optional 1×3-pin `2.54 mm` expansion header
4. **Isolation Safety:** Never bridge `GND` and `GND_ISO_1`–`GND_ISO_4`. Use **3D-printed plastic pins or nylon hardware only** in the inter-XLR support holes `H5`–`H7`.

---

## License

MIT License — see [LICENSE](LICENSE).
