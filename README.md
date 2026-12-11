<div align="center">

# ⚡ VoltCradle-10S

**A parametric 10-cell AAA battery holder (10S · 1.5 V nominal) — modelled, QC-audited and 3D-print ready.**

Designed with **SolidCraft** (parametric CAD) + **Qwen4** (dual-agent AI workflow) · MIT licensed

[![VoltCradle-10S — SolidCraft 0.61](docs/solidcraft_screenshot.png)](https://github.com/GadatheGod/VoltCradle-10S)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![CAD](https://img.shields.io/badge/CAD-SolidCraft-blue)
![Cells](https://img.shields.io/badge/cells-10×AAA-green)
![Voltage](https://img.shields.io/badge/10S-15%20V-orange)

</div>

---

## What is this?

A **10-cell AAA battery holder** wired in **series (10S → 1.5 V nominal)**, designed as a printable
cradle-and-lid enclosure:

- **Base** — ten semicircular cradles (R5.5) at 12.5 mm pitch, 20 × 2 vent/drain holes,
  20 contact pockets (6 × 3 deep) in 4 mm end walls, six catch windows for the lid latches.
- **Lid** — ten matching arches that capture the cells, six cantilever snap latches
  (0.8 mm hook engagement, lead-in ramps) with release tabs.
- **Cells** — ten 10.5 × 44.5 mm AAA references (separate bodies for fit checks).

Everything is **fully parametric**: change `n`, `pitch`, `cell_r`, `base_wid`, … and the whole
holder rebuilds.

![Closed](docs/iso_closed.png)

## Rotation

![Rotation](docs/rotation.gif)

## 2D drawing

![2D sketch](docs/holder_sketch.png)

---

## Specifications

| | Value |
|---|---|
| Configuration | 10 × AAA in series → **1.5 V nominal** |
| Closed envelope | **127.5 × 56.4 × 14.5 mm** (latches add 1.2 mm/side) |
| Cell pitch | 12.5 mm (1.5 mm rib between cradles) |
| Cradle radius | 5.5 mm (0.25 mm clearance over 10.5 max cell) |
| Cavity length | 46 mm (fits 43.3–45.0 mm cells incl. protected) |
| End walls | 4 mm, housing 6 × 3 contact pockets |
| Vents | 20 × 2 (2 per cradle, leak-drain + ventilation) |
| Latches | 6 cantilever snaps, 0.8 mm engagement, 45° ramps |
| Printed mass | ≈ 55.5 cm³ → ~70 g solid / ~45 g at 30 % infill |
| Loaded mass | ≈ 197 g (10 alkaline cells + contacts) |

## Parametric parameters

| Name | Default | Drives |
|---|---|---|
| `n` | 10 | cell/cradle/vent/pocket count + row centring |
| `pitch` | 12.5 mm | cradle + pattern spacing |
| `cell_r` | 5.5 mm | cradle radius |
| `cell_rad` | 5.25 mm | reference cell radius |
| `cell_l` | 44.5 mm | reference cell length |
| `base_wid` | 127.5 mm | overall width |
| `base_len` | 54 mm | overall length |
| `base_h` | 7.5 mm | base height (floor 2 + cradle 5.5) |
| `wall_end` | 4 mm | end-wall thickness |
| `lid_t` | 7 mm | lid thickness |
| `vent_d` | 2 mm | vent diameter |
| `pocket_d` | 6 mm | contact-pocket diameter |

## Clearances (verified)

| Interface | Clearance |
|---|---|
| Cell ↔ cradle (radial) | 0.25 mm |
| Cell ↔ lid arch | 0.25 mm |
| Cell end ↔ end wall | 0.75 mm (spring room) |
| Hook ↔ catch window | 0.2 mm (Y), 0.25 mm/side (X) |
| Beam ↔ base side | flush, zero overlap |
| Pocket ↔ window | 1.0 mm solid separation |

## QC audit

Independent read-only audit (separate AI agent) confirmed: **7/7 interference checks PASS**,
all dimensions conform to spec, 0 timeline errors, fully parametric. Verdict: **PASS**.
Deviations noted: 20 vents (vs 10), 7.5 mm flex (vs 8.0), 45° ramp (vs 30°) — all acceptable.

---

## 3D printing guide

| | Recommendation |
|---|---|
| Material | **PETG or PA12 (nylon)** for the lid/latches (flex fatigue). PLA only for the base. |
| Nozzle / layer | 0.4 mm, 0.2 mm layers |
| Walls | 3 perimeters |
| Infill | 30 % (grid or gyroid) |
| Orientation | base flat (cradles up); lid flat (arches up, latches up) |
| Supports | none needed |
| Post | none; snap latches need no assembly |

**Hardware:** 10 spring contacts + 10 contact pads (or bus-bar wiring). The 6 × 3 pockets take
5 mm contact caps; 1.5 mm spring travel per end absorbs the 43.3–45.0 mm cell-length spread.

## Cost estimate (₹4 / g)

| Scenario | Mass | Cost |
|---|---|---|
| Solid PETG | 70 g | ₹282 |
| Realistic print (3 walls + 30 % infill) | ~45 g | **~₹180** |
| + springs / contacts | +10 g | +₹40 |

## Files

| File | What |
|---|---|
| `cad/aaa_battery_holder_10cell.sc` | SolidCraft source (parametric + drawing sheet) |
| `cad/aaa_battery_holder_10cell.step` | STEP (CAD interchange, all bodies) |
| `cad/aaa_holder_base.stl` | printable base |
| `cad/aaa_holder_lid.stl` | printable lid |
| `cad/aaa_holder_assembly.stl` | full assembly (incl. cells) |
| `cad/aaa_holder_cells.stl` | cell reference bodies |
| `docs/` | isometric renders, rotation GIF, 2D drawing |

## Credits

- **SolidCraft** — parametric CAD kernel + MCP-driven modelling (`solidcraft-cli` / MCP bridge).
- **Qwen4-35B-A3B** — dual-agent AI workflow: one agent researched & specced (IEC 60086-2
  dimensions, tolerance stack, ergonomics), a second audited the model (QC), and the modelling
  agent built it parametrically in SolidCraft.
- **Design note:** SolidCraft + Qwen4 + CAD design. Cell dimensions per IEC 60086-2 (LR03),
  cross-checked against Duracell / Panasonic / Energizer datasheets.

## License

MIT — see [LICENSE](LICENSE).

---

*Modelled, spec'd, QC-audited and rendered with a dual-agent Qwen4 + SolidCraft workflow.*
*Reference Model only. 
