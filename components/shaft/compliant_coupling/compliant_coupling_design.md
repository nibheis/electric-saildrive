# Compliant two‑half coupling — 9T (Engiro) ⇄ 13T (Yanmar SD25 limiter)

Design of the compliant coupling that replaces the single double‑spline shaft when the
saildrive axis cannot be registered to the motor housing. It joins the **Engiro motor's
internal 9T spline** to the **Yanmar SD25 torque limiter's internal 13T spline** across a
**40 mm axial gap** (excluding the splines).

The coupling has three parts: two steel halves, each with **one male spline** and a **6‑jaw
star flange**, and a **TPU spider** between the jaws that absorbs angular, parallel and
axial misalignment. Each flange carries **12 small retaining lips** so the spider cannot
leave the assembly.

Modelled in SolidCraft. All dimensions in mm, Z up. Build and machining:
`../build_and_machine_shaft.md`.

---

## 1. Parts and files

| Part | SolidCraft | STEP | Role |
|---|---|---|---|
| `Half_9T` | `coupling_half_9T.sc` | `coupling_half_9T.step` | motor side, 9T male spline |
| `Half_13T` | `coupling_half_13T.sc` | `coupling_half_13T.step` | limiter side, 13T male spline |
| `Spider_TPU` | `coupling_spider.sc` | `coupling_spider.step` | TPU star, compliance element |

Assembly: `compliant_coupling.scasm`; images `compliant_coupling_assembly.png` (assembled)
and `compliant_coupling_assembly_open.png` (open/exploded).

---

## 2. Geometry

Both halves use the same local convention: male spline at the `z = 0` end, the flange at the
spline root, then the jaws on `+z`. They are **not** modelled pre‑assembled; §3 covers
assembly.

### Common to both halves

- Outside diameter **Ø42**, jaw‑band axial length **14 mm**, flange **5 mm**.
- **6 jaws**, each **18°** wide; jaw inner bore **Ø22.4** (r 11.2); jaw tips at r 21.
- The jaw outer faces are a **true Ø42 cylinder**, flush and continuous with the flange outer
  face; the gaps between the jaws are cut from that cylinder, so the outer profile is
  smooth.
- Jaw roots carry an **R0.5** fillet; the flange outer edge is blended.
- Each flange face has **12 retaining lips** (0.4 mm high) at the 15°/45°/… combined‑gap
  centres, where the spider teeth sit. They sit in the end relief of the spider teeth and
  keep the spider from walking out.
- **Spline lead‑in cones** are modelled on the tips.

### Halves

| Feature | Half_9T | Half_13T |
|---|---|---|
| Spline standard | ANSI B92.1 16/32 DP, 30° flat root, class 5 | 30° flat root, class 5, m = 19.05/14 = 1.3607 |
| Teeth | 9 | 13 |
| Major (tip) Ø | 15.875 | 18.3 |
| Pitch Ø | 14.2875 | 17.689 |
| Root Ø | 11.1125 | 15.648 |
| Spline length (modelled) | 40 mm (fully exposed) | 25 mm (20 mm exposed; the flange covers the last 5 mm) |
| Jaw phase | 0°, 60°, … | 30°, 90°, … |
| Bounding box | Ø42 × 59 mm | Ø42 × 39 mm |
| Volume | 17.66 cm³ | 16.38 cm³ |

Spline dimension derivations: `../spline_ENGIRO_9T/spline_male_9T_16-32_class5.md` and
`../spline_SD25_13T/spline_male_13T_m1.36_class5.md`.

### Spider

| Feature | Value |
|---|---|
| Outer diameter | **Ø42 at the tooth tips (r 21)**, flush with the jaw OD |
| Teeth | 12, each 10° wide |
| Tooth phase | 15°, 45°, … |
| Hub / tooth root | Ø22.4 (matches the jaw bore) |
| Central hole | Ø10 through, with R4 lead‑in at each face (Ø18 opening at the surface) |
| Thickness (axial) | **15 mm** (1 mm thicker than the 14 mm jaws) |
| Fillets | R0.5 at the tooth roots and edges; R4 at the central‑hole lead‑ins |
| Bounding box | ≈Ø41.2 × 15 mm (the 12‑tooth star; the tip radius is 21) |
| Volume | 9.40 cm³ |

---

## 3. How the three parts mesh (assembly)

- **Jaws:** Half_9T at 0°/60°/… and Half_13T at 30°/90°/… give **one jaw every 30°**. The
  **12 gaps** are centred at 15°/45°/…, with a **12° usable width** where a through spider
  tooth clears both halves at once.
- **Spider:** its 10° teeth sit in those gaps with **≈1° clearance each side**. This
  clearance and the TPU compression provide the compliance. The contact band runs from the
  Ø22.4 hub out to the jaw OD (r ≈ 11.2–21 mm).
- The **12 retaining lips** on each flange sit in the end relief of the spider teeth and
  keep the spider from walking out.

Assembly sequence:

1. Slide **Half_9T**'s male spline into the motor's internal 9T spline; its jaws face into
   the 40 mm gap.
2. Lay the **spider** on the 9T flange face (its teeth drop into the 9T gaps).
3. Turn **Half_13T 180° about a horizontal diameter** and slide its male spline into the
   limiter. The 30° jaw offset then makes its jaws fall into the 9T gaps and the spider
   teeth line up.

### Axial stack and the 1 mm end clearance

Axial stack inside the 40 mm gap: **flange 5 + spider 15 + flange 5 = 25 mm**, leaving
≈7.5 mm each side as axial placement/clearance allowance (the halves are located on their
shafts, not by butting the housings).

The spider is **15 mm** and the jaws **14 mm**, so with the spider bearing on both flange
faces the **two flange faces sit 15 mm apart** and **each jaw tip stops 1 mm short of the
opposite flange**. The elastomer — not the metal jaws — is therefore the axial spacer: under
angular misalignment or thermal growth the jaws never bottom on metal, cannot fret, and push
no axial load into the bearings.

The spider hub (Ø22.4) matches the jaw bore; its central hole is Ø10. There is **no separate
metal pilot**: the involute splines centre each half on its shaft, and the spider hub is a
light fit in the two jaw bores.

---

## 4. Loads and rating

- **Torque basis:** motor peak **Tmax = 94 N·m** (nominal 34 N·m). Maximum torque at the
  limiter is **96.7 N·m** in the diesel line (3YM30AE 78 N·m × 1.24 clutch) and **94 N·m**
  in the electric line (motor direct). A **limiter max slip of 100 N·m** covers both; the
  coupling is sized at the 94 N·m motor peak.
- **Spider bearing pressure** `p = T/(η·N·rc·h·L)`, with η ≈ 0.75, N = 12 loaded teeth,
  rc ≈ 16.1 mm, h ≈ 9.8 mm, L = 14 mm: **≈4.7 MPa at 94 N·m**, ≈7–10 MPa on shock.
- **Jaw root bending:** ≈350 MPa at 94 N·m (order of magnitude).
- **9T spline** is the strength‑critical feature: root Ø11.11 → **τ ≈ 349 MPa** at 94 N·m.

Material choice and the allowable stresses are in `../build_and_machine_shaft.md`.

**Compliance (order of magnitude):** the spider absorbs ≈0.3 mm radial and ≈0.5° angular
misalignment before metal‑to‑metal jaw contact — enough to cover the ≈0.1–0.3 mm /
≈0.1–0.5° alignment uncertainty.

---

## 5. Clearances / fits

- **Splines:** class 5; lead‑in cones are modelled on the spline tips (see the STEP files).
- **Jaw ↔ spider:** ≈1° per flank; spider tips at r 21, flush with the jaw OD (same Ø42
  outer radius); spider hub Ø22.4 matches the jaw bore; central hole Ø10.
- **Axial:** 25 mm stack in the 40 mm gap (≈7.5 mm each side); spider 15 mm = jaw band
  14 mm **+ 1 mm end clearance**, so each jaw tip sits 1 mm from the opposite flange.

The spider thickness should match the **actual installed flange gap** (snug, at most a light
~0.1–0.3 mm interference), with the jaws 1 mm shorter, so the end clearance is guaranteed.
If the installed gap is smaller the spider is pre‑compressed and pushes the shafts apart; if
larger it floats. Watch TPU creep/set over life so the 1 mm does not close up; the spider
tooth ends are rounded (R0.5) so the 1 mm overhang cannot squirm or catch.

---

## 6. Build, materials and machining

All build‑related information — material selection, heat treatment, DMLS vs. bar stock,
corrosion protection, machining, inspection and assembly procedures — is in
`../build_and_machine_shaft.md`.
