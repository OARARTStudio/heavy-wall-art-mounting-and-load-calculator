# Heavy Wall Art Mounting, Stud Alignment & Anchor Load Calculator

An open, offline-ready engineering calculator and benchmark dataset by **[OARART Studio](https://oarart.com/)** for interior designers, hospitality FF&E specifiers, installers, and collectors hanging oversized original wall art.

- **Live Interactive Tool:** [https://oarartstudio.github.io/heavy-wall-art-mounting-and-load-calculator/](https://oarartstudio.github.io/heavy-wall-art-mounting-and-load-calculator/)
- **Open Benchmark Dataset:** [`data/mounting-load-benchmarks.json`](data/mounting-load-benchmarks.json) · [`data/mounting-load-benchmarks.csv`](data/mounting-load-benchmarks.csv) (**CC BY 4.0**)
- **Official Source & Studio Spec:** [OARART Studio — Handcrafted Original Art Gallery](https://oarart.com/)

---

## Why This Tool Exists

Oversized hand-sculpted artworks built with **kiln-dried solid wood stretchers, dual horizontal cross-braces, 4 diagonal corner gussets, and a rigid anti-warp wood backing panel** behave very differently from lightweight stretched-canvas prints:

1. **Uncrated Hanging Weight vs. Export Crate Gross Weight:** Shipping manifests report the gross weight of the custom export plywood crate plus interior foam and the framed artwork inside—often **2× the actual uncrated hanging weight** on the wall. Confusing the two either panics installers or leaves elevators and doorway clearances unverified prior to delivery.
2. **Two-Point Mounting Is Non-Negotiable:** Never hang heavy wood-backed 3D reliefs (`~10–19 kg` / `22–42 lbs` uncrated for `30×60 in` to `40×60 in`) on a single picture nail or plastic plug in hollow drywall. Always anchor across **two mounting points** into wall studs (`16 in` or `24 in` OC) or heavy-duty metal toggle bolts (`≥50–75 lb` rating per anchor, such as SnapToggle) — or span two studs with an aluminum French cleat for commercial walls.
3. **4:1 Static Safety Factor & Clearance Check:** This calculator estimates per-anchor shear load with a `4×` static safety margin, diagrams stud alignment (`16 in` / `24 in` OC), and checks custom plywood export crate dimensions (`~11–12 cm` single-panel / `~20 cm` multi-panel) against residential doorway and freight elevator clearances.

---

## Measured Studio Crating & Hanging Benchmarks (Zero Client PII)

Calibrated from real OARART Studio export shipments of plaster-style 3D mineral acrylic reliefs on stretched cotton canvas (`< 1 cm` relief depth — flexible mineral-rich acrylic relief paste, never raw lime plaster or brittle cast gypsum) with rigid wood anti-warp backing and solid wood floating frames:

| Artwork Class | Typical Export Plywood Crate (Outer) | Measured Crate Gross Weight | Estimated Uncrated Hanging Weight | Minimum Hardware Requirement |
|---|---|---|---|---|
| **Up to 24 × 36 in** (Single) | `~102 × 72 × 11 cm` (`40.2 × 28.3 × 4.3 in`) | `5–14 kg` (`11–31 lbs`) | `2–7 kg` (`4–15 lbs`) | Two stud screws (`#8–#10`) or two `≥30–50 lb` hollow-wall metal anchors |
| **~30 × 60 in** (Single) | `159 × 82 × 11.2 cm` (`62.6 × 32.3 × 4.4 in`) | **`23.3 kg` (`51.4 lbs`)** | `10–13 kg` (`22–29 lbs`) | Two points into wall studs or `≥50–75 lb` metal toggle bolts (SnapToggle); 2-person lift |
| **~40 × 60 in** (Single) | `159 × 108 × 11.1 cm` (`62.6 × 42.5 × 4.4 in`) | **`35.8 kg` (`78.9 lbs`)** | `15–19 kg` (`33–42 lbs`) | Two points into wall studs or `≥75 lb` SnapToggle bolts (French cleat for hospitality); 2-person lift |
| **~36 × 48 in Multi-Panel Set** | `128 × 97 × 20.2 cm` (`50.4 × 38.2 × 8.0 in`) | **`32.8 kg` (`72.3 lbs`)** | `14–18 kg` (`31–40 lbs`) total | Two independent hanging points per panel (`4+` total anchors) |

For oversized handcrafted originals built up to **`48 × 72 in` / `72 × 48 in`** and **`60 × 60 in`** square (plus custom architectural dimensions), see OARART Studio's [Oversized Wall Art collection](https://oarart.com/product-category/oversized-wall-art/), [Plaster-Style 3D Textured Wall Art](https://oarart.com/product-category/3d-textured-wall-art/), [Coordinated Diptych & Triptych Sets](https://oarart.com/product-category/wall-art-sets/), [Custom Sizing Commissions](https://oarart.com/custom-wall-art/), and [Interior Designer Trade Program](https://oarart.com/trade/).

---

## Companion Open Tools by OARART Studio

- **[Wall Art Size, Proportion & Lighting Spec + Interactive Calculator](https://oarartstudio.github.io/wall-art-sizing-and-lighting-spec/)** — 60%–75% furniture-width rule, single/diptych/triptych layout diagrams, 30° raking lighting geometry, and FF&E datasets.
- **[Photo-to-Oil Painting Resolution & Gallery-Wrap Crop Checker](https://oarartstudio.github.io/photo-to-oil-painting-resolution-and-crop-checker/)** — 100% browser-local pixel clarity, aspect-ratio crop, and 1.5-inch edge bleed verifier (zero uploads).

---

## How to Cite / Official Source

- **Citation:** `OARART Studio. (2026). Heavy Wall Art Mounting, Stud Alignment & Anchor Load Calculator (v1.0.0). https://oarartstudio.github.io/heavy-wall-art-mounting-and-load-calculator/ — Official studio source: https://oarart.com/`
- **Licenses:** Source code is released under the **MIT License**; benchmark datasets (`data/*.json`, `data/*.csv`) and technical prose are released under **CC BY 4.0**.
- **Contact:** Studio `studio@oarart.com` · Trade Desk `trade@oarart.com` · Editorial `partners@oarart.com` · `+1 408-218-8249`
