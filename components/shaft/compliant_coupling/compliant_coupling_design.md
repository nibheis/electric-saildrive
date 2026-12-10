# Compliant two‑half coupling — 9T (Engiro) ⇄ 13T (Yanmar SD25 limiter)

Design and build notes for the compliant coupling that replaces the single double‑spline
shaft when the saildrive axis cannot be registered to the motor housing (see
`build_and_machine_shaft.md` §5.5, case 3).

It joins the **Engiro motor's internal 9T spline** to the **Yanmar SD25 torque limiter's
internal 13T spline** across a **40 mm axial gap**, excluding the splines. Two mirror
halves each carry **one male spline** and a **6‑jaw star flange**; a **TPU spider** sits
between the jaws and absorbs angular, parallel and axial misalignment.

Modelled in **SolidCraft** (not FreeCAD).

---

## 1. Why a jaw/star coupling

- Compact and flat: the whole coupling is **Ø42 × 24 mm** in the 40 mm gap, with a
  continuous, flush Ø42 outer face (no faceted tooth flanks).
- Cheap to make: two simple turned + milled parts (or a single print), and a moulded/
  printed elastomer spider — a well‑understood, low‑part‑count compliant joint.
- The TPU spider is loaded in **compression/shear between the jaws**, which is the
  robust way to use an elastomer (no bond line, no flexing plate to fatigue).
- Symmetric (6 jaws / 12 spider teeth) → inherently balanced at the ~3000 rpm service
  speed.

---

## 2. Parts and files

| Part | SolidCraft | STEP | Material | Qty |
|---|---|---|---|---|
| `Half_9T` | `coupling_half_9T.sc` | `coupling_half_9T.step` | 1.2709 / 17‑4PH H900 (or bar) | 1 |
| `Half_13T` | `coupling_half_13T.sc` | `coupling_half_13T.step` | same as Half_9T | 1 |
| `Spider_TPU` | `coupling_spider.sc` | `coupling_spider.step` | TPU 95A (92A softer) | 1 |

STL exports (`*.stl`) are generated, not versioned — re‑export from the `.sc`/`.step` at
the print/mesh settings you need. All geometry is in mm, Z up.

---

## 3. Geometry (as modelled)

Both halves are modelled in the **same local convention**: male spline on the `z = 0`
end, flange, then jaws on top (`+z`). They are **not** modelled pre‑assembled; see §4 for
how they go together.

Common to both halves:

- Outside diameter **Ø42**, jaw‑band axial length **14 mm**, flange **5 mm**.
- **6 jaws**, each **18°** wide, jaw inner bore **Ø22.4** (r 11.2), jaw tips at r 21.
- The jaw outer faces are a **true Ø42 cylinder**, flush with the flange outer face, so the
  whole outer profile is smooth (built as a Ø42 cylinder with the jaw gaps cut out, not as
  faceted extrusions). Jaw roots carry an **R1.5 fillet** where they meet the flange.
- No fillet is added on the spline side (left for the machinist / to suit the mating bore).

| Feature | Half_9T | Half_13T |
|---|---|---|
| Spline standard | ANSI B92.1 16/32 DP, 30° flat root, class 5 | 30° flat root, class 5, m = 19.05/14 = 1.3607 mm |
| Teeth | 9 | 13 |
| Major (tip) Ø | 15.875 | 18.3 (trimmed) |
| Pitch Ø | 14.2875 | 17.689 |
| Root Ø | 11.1125 | 15.648 |
| Spline length | 20 | 20 |
| Jaw phase | 0°, 60°, … | 30°, 90°, … |
| Bounding box | Ø42 × 39 mm | Ø42 × 39 mm |
| Volume | 14.18 cm³ | 15.70 cm³ |
| Mass (steel 7.8) | ≈111 g | ≈123 g |

Spline dimensions are unchanged from the first model (major/pitch/root and lengths above).

Spider:

| Feature | Value |
|---|---|
| OD across tooth centres | Ø34 (tip r 17) |
| Teeth | 12, each 10° wide |
| Tooth phase | 15°, 45°, … |
| Hub | Ø21 (r 10.5) |
| Thickness (axial) | 14 mm |
| Tooth fillets | R1.5 at roots, R1.0 at tips |
| Bounding box | ≈Ø33.1 × 14 mm |
| Volume | 7.52 cm³ |
| Mass (TPU ~1.2) | ≈9.0 g |

Spline dimension derivations are in `spline_male_9T_16-32_class5.md` and
`spline_male_13T_m1.36_class5.md`.

---

## 4. How the three parts mesh (assembly)

- Combined jaws: Half_9T at 0°/60°/… and Half_13T at 30°/90°/… give **one jaw every 30°**.
  The **12 gaps** are centred at 15°/45°/…, each **12° usable width** where a through spider
  tooth clears both halves at once.
- Spider teeth (10° wide) sit in those gaps → **≈1° clearance each side** (≈0.25 mm at the
  r ≈ 14–16 mm contact band). This clearance and the TPU compression are the compliance.

Assembly:

1. Slide **Half_9T** male spline into the motor's internal 9T spline; its jaws face into
   the 40 mm gap.
2. Lay the **spider** on the 9T jaws (teeth drop into the 12 gaps).
3. Turn **Half_13T 180° about a horizontal diameter** (so its jaws face the other way) and
   slide its male spline into the limiter. Its 30° jaw offset — present after the flip —
   makes its jaws fall into the 9T gaps and the spider teeth line up automatically.

Axial stack inside the 40 mm gap: **flange 5 + jaw/spider band 14 + flange 5 = 24 mm**,
leaving ≈8 mm each side as axial placement/clearance allowance (the halves are located on
their shafts, not by butting the housings). The **20 mm splines protrude outside the gap**
into each machine's internal spline.

There is **no central pilot**: the involute splines and the spider self‑centre under
torque, and the spider hub floats freely in the Ø22.4 jaw bore. Add **0.5 × 30–45°
lead‑in chamfers** to spline tips and jaw tips at manufacture (not modelled).

---

## 5. Materials and processes

**Halves** — two options:

- **1.2709 (maraging, DMLS + age 480–500 °C / 6 h, HIP, grind splines to class 5)** —
  maximum strength margin. Build/machine plan in `build_and_machine_shaft.md` §6.
- **17‑4PH H900** — better corrosion resistance and cheaper; adequate margin (see §6).

For a **one‑off of this simple shape**, turning the body + milling the jaws and spline from
**bar** (1.2709/300M/17‑4PH/4340 bar, then heat‑treat and grind) is usually **cheaper and
stronger than metal printing**. Print only if you want to avoid 5‑axis spline milling.

Corrosion: 1.2709 has essentially **no Cr** → not marine‑resistant; use electroless‑Ni or
DLC/hard‑chrome on exposed faces, marine spline grease in the coupling, and seal the
cavity. 17‑4PH is the drop‑in choice if a coating is unwanted.

**Spider** — **TPU 95A** (use **92A** if more compliance / lower shock load is wanted).
SLS/MJF TPU is ideal; FDM TPU works with a direct‑drive printer, slow. Print teeth solid
(100 % infill at the teeth) so they behave as a moulded part.

---

## 6. Strength and compliance (estimates)

Sizing torque used: motor **Tmax = 94 N·m** (10 s peak); nominal 34 N·m. The maximum torque
at the limiter is **96.7 N·m** in the diesel line (3YM30AE 78 N·m × 1.24 clutch, upstream of
the limiter) and **94 N·m** in the electric line (motor direct, no clutch). A **max slip of
100 N·m** is proposed: it clears both cases (+3.4 % over diesel, +6.4 % over the motor) and
keeps the SD25 at the duty it was rated for. The coupling is sized at the 94 N·m motor peak,
so it is never pushed past its own prime mover.

Spider bearing pressure, `p = T / (η·N·rc·h·L)` with η ≈ 0.75 sharing, N = 12 loaded
faces, rc ≈ 14.1 mm, contact height h ≈ 17 − 11.2 = 5.8 mm, **L = 14 mm**:

- Nominal p ≈ **9 MPa** at 94 N·m; shock/one‑sided loading ≈ **13–18 MPa**. (The 14 mm jaw
  is shorter than the first model's 18 mm, so pressure rises ~1.3×, but the contact radius
  is unchanged — the Ø42 growth is in the flange, not the contact band. Still comfortable
  for TPU.)
- TPU 95A tolerates this with margin at the small strains involved; this is the
  comfortable regime for a jaw‑coupling spider.

Jaw root bending, `σ = F·L/(2·w_t²)`, F ≈ 1080 N per jaw, w_t = rc·18° ≈ 4.5 mm, **L = 14 mm**:

- σ ≈ **365 MPa** at 94 N·m (the shorter jaw lowers the bending moment). Safe in **1.2709**
  (Rp0.2 ≈ 1800 MPa → SF ≈ 4.9); OK in **17‑4PH H900** (Rp0.2 ≈ 1170 MPa → SF ≈ 3.2 at the
  10 s peak; fine at nominal).

Splines: the **9T is the strength‑critical feature** (root Ø11.11 → τ ≈ 349 MPa at
94 N·m, SF ≈ 3 in 1.2709); the 13T is larger and less critical.

Compliance (order of magnitude): the 10° spider teeth in shear/compression absorb
**≈0.3 mm radial** and **≈0.5° angular** misalignment before metal‑to‑metal jaw contact —
enough to cover the ≈0.1–0.3 mm / ≈0.1–0.5° alignment uncertainty in
`build_and_machine_shaft.md` §5.1.

---

## 7. Clearances / fits

- Splines: **class 5** per the spline procedure docs; spline lead‑in chamfers 0.5 × 30–45°.
- Jaw ↔ spider: ≈1° (≈0.25 mm) per flank; spider tip r 17 vs jaw OD r 21 (**≈4 mm**
  radial clearance); spider hub Ø21 vs jaw bore Ø22.4 (**0.7 mm**).
- Axial: **24 mm** stack in the 40 mm gap (≈8 mm each side); spider thickness = jaw band
  (14 mm) so it is located by the two flange faces.

---

## 8. Open items (confirm before cutting metal)

1. **Limiter slip torque** — 100 N·m max proposed (see §6); confirm the actual limiter
   setting and band (holds ≥ ~100, slips ~110–115 N·m).
2. **Mating internal‑spline engagement depth** — 20 mm male assumed; confirm the motor
   H1 9T bore depth and the limiter 13T bore depth.
3. **Axial retention of each half** — no central bolt modelled. Provide retention
   (threaded centre / bolt to the mating shaft, circlip, or reuse the original retaining
   hardware); needs the mating shaft details.
4. **13T internal spline dimensions** — Yanmar does not publish them; the 3/4″ OD model
   (§3) is an inference to verify against the actual limiter.
5. **Dynamic balance** — symmetric by design; verify at ~3000 rpm on the finished parts.
6. **Corrosion decision** — 17‑4PH vs 1.2709 + coating.

---

## 9. Verification (SolidCraft measurements)

- Half_9T: major Ø15.875, root Ø11.1125; bbox **Ø42 × 39 mm**; **14.18 cm³**; R1.5 jaw roots.
- Half_13T: major Ø18.3, pitch Ø17.689, root Ø15.648; bbox **Ø42 × 39 mm**; **15.70 cm³**;
  R1.5 jaw roots.
- Spider_TPU: tip r 17 (Ø34 at tooth centres), hub Ø21, 12 teeth × 10°, **14 mm** thick,
  R1.5 roots / R1.0 tips; bbox **≈Ø33.1 × 14 mm**; **7.52 cm³**.

All three STEP files were re‑imported into a clean document and measured to match the
numbers above, confirming the exported geometry (the round‑trip is the check that no stale
tab was saved).

---

## Revision

- **2025‑12‑09** — First SolidCraft model: Half_9T, Half_13T, Spider_TPU; STEP exported;
  geometry and strengths as above. Open items §8 outstanding.
- **2026‑12‑09** — Redesign to fit the Ø42 torque‑limiter envelope: flange **8 → 5 mm**,
  jaw band **18 → 14 mm**, OD **Ø36 → Ø42**; jaw outer faces rebuilt as a **true Ø42
  cylinder** (removes the faceted tooth flanks), **R1.5** jaw‑root fillets on both halves,
  spider thinned **18 → 14 mm** with **R1.5** root / **R1.0** tip fillets. Stack in the
  40 mm gap now **24 mm**. Volumes: Half_9T 14.18 cm³, Half_13T 15.70 cm³, spider 7.52 cm³.
  All three STEPs re‑imported and measured to the above.
