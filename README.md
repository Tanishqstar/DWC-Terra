<div align="center">

# ⌚ DWC Terra — 3D-Printable Watch Replica

**A full, 3D-printable recreation of the DWC Terra powered by a generic Miyota quartz movement.**  
**Designed by Tanishq Gohil.**

![Designed By](https://img.shields.io/badge/Designed%20by-Tanishq%20Gohil-111827?style=for-the-badge)
![Movement](https://img.shields.io/badge/Movement-Generic%20Miyota%20Quartz-0ea5e9?style=for-the-badge)
![Lug Width](https://img.shields.io/badge/Lug%20Width-22%20mm-f59e0b?style=for-the-badge)
![Strap](https://img.shields.io/badge/Strap-20%20mm%20Parachute%20%2F%20Elastic-10b981?style=for-the-badge)
![Files](https://img.shields.io/badge/Format-STL%20(8%20files)-8b5cf6?style=for-the-badge)

</div>

---

## ✨ Highlights

- **Full 3D-printable watch kit** — case, caseback, movement spacer, dial options, crystal options, and a parachute-strap buckle.
- **Generic Miyota quartz compatible** — built around an affordable, easy-to-source quartz movement.
- **22 mm lug width, 20 mm strap versatility** — drop on a ready-made **20 mm parachute strap**, or **DIY your own** using **20 mm elastic webbing** + the included printable buckle.
- **Smart flat-print buckle design** — `Buckle.stl` prints completely flat with zero supports for maximum strength, then gets gently heated and bent from the front.
- **Designed & modeled from scratch by Tanishq Gohil.**

---

## ⚡ Quick Specs

| Spec | Value |
| --- | --- |
| **Designer** | **Tanishq Gohil** |
| **Inspiration** | DWC Terra |
| **Case Dimensions** | `31.93 × 44.00 × 6.87 mm` |
| **Lug Width** | **`22 mm`** |
| **Strap Options** | **`20 mm` parachute strap** *or* **`20 mm` elastic + printed `Buckle.stl`** |
| **Movement** | Generic Miyota quartz movement |
| **Crystal Options** | Lower dome (`glass v2.stl`) or taller dome (`GLASS.stl`) |
| **Dial Options** | With center hole (`DIAL V1.stl`) or blank (`dial.stl`) |

---

## 🧭 Build Flow

```mermaid
flowchart LR
    A["1. Print All STLs"] --> B["2. Sand & Dry-Fit"]
    B --> C["3. Heat & Bend Buckle"]
    B --> D["4. Fit Dial, Movement & Hands"]
    D --> E["5. Seat Crystal & Caseback"]
    C --> F["6. Thread 20 mm Strap & Wear!"]
    E --> F
```

---

## 📂 Repository Structure

```text
DWC TErra/
├── README.md
├── LICENSE                 # Copyright & attribution — Tanishq Gohil
├── .gitignore
└── 3d model/
    ├── case.stl            # Main watch case (22 mm lug width)
    ├── caseback.stl        # Rear case cover
    ├── spacer.stl          # Internal Miyota movement spacer
    ├── DIAL V1.stl         # Dial disc with center pinion hole (0.60 mm thick)
    ├── dial.stl            # Blank dial disc, no center hole (0.40 mm thick)
    ├── glass v2.stl        # Watch crystal — lower dome, v2 (3.07 mm high)
    ├── GLASS.stl           # Watch crystal — taller dome (4.12 mm high)
    └── Buckle.stl          # Flat parachute-strap buckle (heat-formed after printing)
```

---

## 🧱 File Inventory & Measured Dimensions

All STL files live in [`3d model/`](3d%20model/). Dimensions below are measured directly from the STL meshes (in millimeters).

| File | Dimensions (X × Y × Z) | Triangles | Volume | Purpose |
| --- | --- | ---: | ---: | --- |
| [`case.stl`](3d%20model/case.stl) | `31.93 × 44.00 × 6.87 mm` | 7,706 | 3,920.61 mm³ | Main case body (`22 mm` lug width) |
| [`caseback.stl`](3d%20model/caseback.stl) | `29.79 × 29.79 × 3.20 mm` | 3,224 | 1,233.47 mm³ | Rear cover |
| [`spacer.stl`](3d%20model/spacer.stl) | `27.25 × 27.25 × 3.03 mm` | 280 | 975.25 mm³ | Movement holder (`~16.26 mm` inner opening) |
| [`DIAL V1.stl`](3d%20model/DIAL%20V1.stl) | `27.05 × 27.05 × 0.60 mm` | 2,512 | 343.47 mm³ | Dial with `~1.60 mm` center pinion hole |
| [`dial.stl`](3d%20model/dial.stl) | `27.05 × 27.05 × 0.40 mm` | 1,996 | 229.78 mm³ | Thinner solid blank disc (drill hole if used) |
| [`glass v2.stl`](3d%20model/glass%20v2.stl) | `28.55 × 28.55 × 3.07 mm` | 3,100 | 350.61 mm³ | Updated lower-profile dome crystal |
| [`GLASS.stl`](3d%20model/GLASS.stl) | `28.59 × 28.59 × 4.12 mm` | 7,168 | 418.14 mm³ | Original taller dome crystal |
| [`Buckle.stl`](3d%20model/Buckle.stl) | `27.09 × 28.00 × 2.00 mm` | 1,754 | 1,153.34 mm³ | Flat parachute buckle (heat & bend from front) |

> [!TIP]
> **Which variants should I print?**
> - **Crystal:** Pick **`glass v2.stl`** for a sleeker, lower dome — or **`GLASS.stl`** for a taller vintage-style dome.
> - **Dial:** Pick **`DIAL V1.stl`** if you want the `~1.60 mm` center pinion hole already modeled — or **`dial.stl`** for a thinner blank disc to drill and customize yourself.

---

## 🛠️ Bill of Materials (Non-Printed Parts)

### Hardware
- **1× Generic Miyota quartz movement** (with matching silver-oxide battery)
- **1× Matching winding stem & crown** (trimmed to fit the case)
- **1× Set of watch hands** (matching your movement's pinion sizes)
- **2× `22 mm` spring bars** (for the `22 mm` lugs)
- **Strap — choose one:**
  - **Option A:** A ready-made **`20 mm` parachute strap**
  - **Option B (DIY):** **`20 mm` elastic webbing** + the printed & heat-formed **`Buckle.stl`**

### Tools & Consumables
- 3D printer (FDM or SLA/MSLA resin)
- Fine sandpaper (`400 / 800 / 1200 / 2000` grit) + optional plastic polish for the crystal
- Small watch screwdrivers, fine tweezers, flush cutters, and a small needle file
- Clear-drying crystal adhesive (**B-7000**, watch crystal cement, or UV resin) — *avoid CA superglue near the crystal as fumes can fog it*
- **Heat source for the buckle:** heat gun (low), strong hair dryer, or hot water bath
- Optional: acrylic paint / printed dial decals for indices & branding

---

## 🖨️ 3D Printing Settings

### Recommended Materials
- **PLA / PLA+:** Crisp details and **easiest to heat-form** for `Buckle.stl` (softens around `55–65 °C`).
- **PETG:** Tougher and more heat-resistant for everyday wear (needs slightly more heat when bending the buckle).
- **Clear Resin (SLA/MSLA):** Best clarity and finish for `glass v2.stl` / `GLASS.stl`. *(Print `Buckle.stl` on FDM in PLA/PETG instead of brittle standard resin so it bends cleanly.)*

### Per-Part Print Matrix

| Part | Orientation | Layer Height | Walls / Infill | Supports |
| --- | --- | --- | --- | --- |
| `case.stl` | Back down (crystal opening up) | `0.12 mm` | 4 walls, 100% infill | Minimal under lug overhangs |
| `caseback.stl` | Flat outer face down | `0.12 mm` | 4 walls, 100% infill | No |
| `spacer.stl` | Flat face down | `0.12–0.16 mm` | 3–4 walls, 100% infill | No |
| `DIAL V1.stl` / `dial.stl` | Flat on plate | `0.08–0.12 mm` | 100% infill | No |
| `glass v2.stl` / `GLASS.stl` | Rim down (dome up) | `0.05 mm` (clear resin) | 100% solid | Light rim supports only |
| `Buckle.stl` | **Completely flat** | `0.12–0.16 mm` | 4+ walls, 100% infill | No |

---

## 🔥 Forming the Parachute Strap Buckle (`Buckle.stl`)

Because the DWC Terra uses a parachute strap, **`Buckle.stl`** is intentionally modeled **flat (`2.00 mm` thick)** so it prints super clean and strong along the layer lines. After printing, you simply **heat it gently and bend it from the front**.

1. **Print Flat & Clean Up:**
   - Print `Buckle.stl` completely flat at **100% infill**.
   - Lightly sand any sharp edges or elephant's foot so it won't snag your `20 mm` elastic or parachute strap.
2. **Heat Gently & Evenly:**
   - Use a **hair dryer on high**, a **heat gun on low** (10–15 cm away, moving constantly), or **hot water** (`~60–70 °C` for PLA, `~80–90 °C` for PETG).
   - Warm the front bend zone for `15–30 seconds` until pliable — do **not** melt or bubble the plastic.
   - Use light gloves, a cloth, or pliers to protect your fingers.
3. **Bend From the Front:**
   - Hold the body of the buckle flat on a heat-safe surface.
   - Gently press and **bend it from the front** into the curved lip/hook profile that catches the parachute strap loop.
   - If it resists or shows stress-whitening, re-warm slightly before pushing further.
4. **Cool to Lock the Shape:**
   - Hold the angle steady for `20–30 seconds` (or dip in cool water) until rigid.
5. **Pair With Your Strap:**
   - Thread **`20 mm` elastic webbing** (or your parachute strap) through the buckle slots and adjust the curve slightly if needed.

> [!WARNING]
> Go slow with heat! PLA softens very quickly under a heat gun. Always warm gradually, bend evenly, and avoid using brittle standard resin for heat-forming.

---

## 🔧 Watch Assembly Guide

### 1. Post-Processing & Dry Fit
- Remove supports and brims cleanly from `case.stl`, `caseback.stl`, and `spacer.stl`.
- Lightly sand the crystal ledge, caseback rim, and outer wall of `spacer.stl` if tight.
- **Dry-fit everything first:** verify the spacer drops into the case, the dial sits flat, the stem aligns with the case hole, and `caseback.stl` closes cleanly.

### 2. Prepare the Dial
- Check that **`DIAL V1.stl`** (`~1.60 mm` center hole) clears your movement's hour pinion — or drill a centered hole in **`dial.stl`** sized to your movement.
- Apply any dial paint, indices, or decals and let them dry fully.

### 3. Mount Dial, Movement & Hands
1. Place the movement on a clean, lint-free surface.
2. Center the dial on the movement front (use tiny dial dots if needed, keeping the center pinion clear).
3. Press the **hour hand** straight onto the pinion at `12:00`.
4. Press the **minute hand** on directly above it, also aligned at `12:00`.
5. *(Optional)* Press on the **second hand**.
6. Turn the hands through a full 12-hour cycle to confirm nothing rubs or catches.

### 4. Seat Movement Into the Case
1. Drop the movement + dial assembly into **`spacer.stl`** with the stem tube aligned.
2. Lower the spacer assembly into **`case.stl`** from the back.
3. Trim and insert the **winding stem & crown** until it clicks into the movement. Confirm smooth time-setting.

### 5. Install Crystal & Caseback
1. Blow out any dust from the dial and inside of the case.
2. Apply a thin bead of **B-7000** (or watch crystal cement) around the crystal ledge.
3. Seat **`glass v2.stl`** (or **`GLASS.stl`**) evenly and wipe away any excess adhesive immediately.
4. Confirm the battery is installed and the watch is ticking.
5. Close **`caseback.stl`**. (If loose, use 2–3 tiny dots of removable adhesive so you can still change the battery later.)

### 6. Strap Up (`22 mm` Lugs / `20 mm` Strap)
1. Install **`22 mm` spring bars** into the lugs of `case.stl`.
2. Slide on either:
   - a ready-made **`20 mm` parachute strap**, or
   - your DIY strap made from **`20 mm` elastic webbing** + the heat-formed **`Buckle.stl`**.

---

## 🩺 Troubleshooting

| Issue | Likely Cause | Fix |
| --- | --- | --- |
| `spacer.stl` is too tight in `case.stl` | Over-extrusion / elephant's foot | Lightly sand the spacer's outer rim or lower flow by `1–2%` |
| Hands touch the crystal | Low dome clearance | Switch from `glass v2.stl` to the taller `GLASS.stl` |
| Dial has no center hole | Printed `dial.stl` instead of `DIAL V1.stl` | Print `DIAL V1.stl` or carefully drill a centered hole in `dial.stl` |
| Buckle cracks while bending | Too cold or brittle material | Print `Buckle.stl` flat in PLA/PETG at 100% infill and heat evenly |
| Buckle relaxes in heat | PLA left in sun / hot car | Reprint in PETG for better heat resistance |
| Crystal turns foggy | Superglue (CA) fumes | Use B-7000, crystal cement, or UV resin instead |

---

## ⚠️ Water-Resistance Disclaimer

A 3D-printed watch case without precision gaskets, O-rings, and pressure testing is **not waterproof**. Keep it dry or treat it as light splash-resistant only.

---

## 👤 Credits & License

- **3D Model & Watch Design:** **Tanishq Gohil**
- **Documentation & Build Guide:** Created for the DWC Terra 3D-printable project by **Tanishq Gohil**
- **License:** See [`LICENSE`](LICENSE) — credit **Tanishq Gohil** when sharing, remixing, or showcasing builds.

<div align="center">

<sub>Built & designed with care by <strong>Tanishq Gohil</strong> • DWC Terra 3D-Printable Replica</sub>

</div>
