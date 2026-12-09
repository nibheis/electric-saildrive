# Build & machine the shaft — spline adapter, DMLS 1.2709, strength check and process plan

Design/production note for the adapter that joins the **Engiro 205W-04013-ABC**
motor (internal 9T spline) to the **Yanmar SD25 torque limiter** (internal 13T
spline). It records the load case, the strength check of the two splines, the
choice between a single double-spline shaft and two coupling halves, the
misalignment / coupling architecture, and the additive-manufacturing (DMLS) and
post-treatment plan for **1.2709** maraging steel.

Companion documents:

- `spline_male_9T_16-32_class5.md` — 9T male profile (motor side)
- `spline_male_13T_m1.36_class5.md` — 13T male profile (Yanmar SD25 side)
- `spline_male_13T_m1.25_class5.md` — earlier 13T draft, reference only

> **Status:** engineering estimate. The load-sharing, engagement length, material
> properties and (especially) the fatigue, corrosion and alignment behaviour are based
> on stated assumptions — see *Assumptions to verify*. Confirm the powder supplier's
> datasheet, the torque-limiter slip setting, and the leg-to-housing alignment before
> release.

---

## 1. Interfaces and input data

### 1.1 Motor — Engiro 205W-04013-ABC (from the datasheet)

| Quantity | Value |
|---|---|
| Nominal torque `Tnom` (S1) | **34 Nm** (12 kW @ 3270 rpm) |
| Peak torque `Tmax` (S2, **10 s**) | **94 Nm** (20 kW) |
| Max speed (motor, free) | 8000 rpm — **not reached in service** |
| Service max (saildrive-limited) | **≈2983 rpm** (= 1400 rpm prop × 2.13 reduction) |
| Pole pairs | 4 |
| Shaft option | **H1 – hollow shaft, internal spline ANSI B92.1 9T 16/32 DP 30° (hardened)** |
| Mass | ~28 kg |

The manual (205W Manual V01.10 §5.5.6) states the internal spline is **hardened**, is
intended for an SAE-A / ANSI 16-4 shaft, and that **splines must not be exposed to
lateral or axial forces** — those must be taken by the compliant coupling / torque
limiter, not the spline.

### 1.2 Splines being made (our male parts)

| | 9T (motor side) | 13T (Yanmar SD25 side) |
|---|---|---|
| Standard | ANSI B92.1 16/32 DP, 30°, flat root | ISO 4156 (metric), m = 1.3607, 30°, flat root |
| Teeth `z` | 9 | 13 |
| Module `m` | 1.5875 mm (`25.4/16`) | 1.3607 mm (`19.05/14`) |
| Pitch Ø `m·z` | 14.2875 mm | 17.689 mm |
| Major Ø | 15.875 mm | 18.30 mm (trimmed from 3/4" = 19.05) |
| Minor / root Ø | 11.1125 mm | 15.648 mm |
| Form Ø | 12.5984 mm | — |
| Tooth thickness at pitch | 2.4579 mm (class 5 max) | 1.755 mm (thinned, equal lands) |
| Spline length (design) | **50 mm** | shaft length |

### 1.3 Environment / duty / mounting

- Marine saildrive; **salt-water** environment around the boat, though the splines sit
  in a greased coupling cavity.
- Reversing and fluctuating propeller torque → **fatigue** is a design driver, not just
  static torque.
- **Speed:** the motor is capable of 8000 rpm, but the SD25 leg has a **2.13:1
  reduction** and the prop is limited to **1400 rpm**, so the adapter and splines run at
  **≤ ~2983 rpm**. Treat **~3000 rpm** — not 8000 — as the dynamic design speed.
- A **torque limiter** is in series on the Yanmar SD25 side; if its slip setting is below
  94 Nm, the adapter sees at most that value.
- **Mounting / alignment reality:** there is **no single machined housing spanning both
  the motor and the leg.** The saildrive leg is bolted **through the hull** (2×15 mm
  marine plywood + epoxy + fibreglass inside and outside) into an inner housing that also
  **centres the motor**. The motor axis is therefore defined by that housing, but the
  leg's shaft axis is set **across a compliant, moisture/thermal/creep-unstable hull
  sandwich**. A small, slowly drifting misalignment must be assumed — see §5.

---

## 2. Load case and assumptions

Design torque for the strength check:

- **Peak:** `Tmax = 94 Nm` (10 s) — used for static checks.
- **Continuous:** `Tnom = 34 Nm` — used for fatigue-relevant stress levels.
- **Design speed:** **~3000 rpm** (saildrive-limited, §1.1) — not the motor's 8000 rpm
  free maximum.
- **To be confirmed:** the torque-limiter slip torque. If it is, say, 60–70 Nm, use
  min(94 Nm, limiter + margin) for the peak envelope.

Assumptions (conservative unless noted):

1. Torsion carried by the **root (minor) circle only** — teeth ignored (lower bound).
   A second figure "incl. teeth" uses an equivalent Ø = `Dmin + 0.3·(Dmaj − Dmin)`.
2. Tooth shear and flank pressure use the **full 50 mm** male length and a **0.5
   load-sharing factor** (only about half the teeth in contact at once) as the
   pessimistic case.
3. Material 1.2709 **after ageing**: `Rp0.2 ≈ 1800 MPa`, `Rm ≈ 2000 MPa`,
   shear yield `τy = Rp0.2/√3 ≈ 1040 MPa`, hardness 50–54 HRC (typical for DMLS
   18Ni300 / 1.2709; confirm supplier).
4. Engagement length of the mating hubs: the 9T male is 50 mm; a typical SAE-A hub
   engages ~15–20 mm. Strength is governed by root torsion (independent of length),
   so this only affects the already-tiny shear/flank figures.

Useful relations:

    Ft   = T / r_pitch
    τ_root = 16·T / (π·Dmin³)            (solid core, conservative)
    τ_shear,tooth = Ft / (z · t_pitch · L · sharing)
    p_flank ≈ Ft / (z · L · h),   h = (Dmaj − Dmin)/2

---

## 3. Strength check at 94 Nm

| Check | 9T (16/32) | 13T (m1.36) |
|---|---|---|
| Pitch radius `r` | 7.144 mm | 8.845 mm |
| Tangential force `Ft` @94 Nm | 13.16 kN | 10.63 kN |
| Torsion `τ_root` (core only, conservative) | **349 MPa** | 125 MPa |
| Torsion `τ` incl. teeth (equiv. Ø) | ≈243 MPa | ≈108 MPa |
| `τ_root` @ continuous 34 Nm | 126 MPa | 45 MPa |
| Tooth shear @94, L=50 mm (0.5 sharing) | ≈24 MPa | ≈19 MPa |
| Tooth shear @94, L=20 mm (0.5 sharing) | ≈59 MPa | ≈47 MPa |
| Nominal flank pressure @94, L=50 mm | ≈12 MPa | ≈12 MPa |
| **Static SF (root torsion vs τy)** | **≈3.0** (≈4.3 incl. teeth) | ≈8.3 |
| SF @ continuous vs τy | ≈8.2 | ≈23 |

**Reading:** the **9T side is the weak link** — its root Ø11.11 mm gives ≈2.8× the
torsional stress of the 13T (root Ø15.65 mm). Even with the pessimistic "core only,
ignore teeth" model, the 9T has **≈3× static margin at the 10 s, 94 Nm peak** and ≈8×
at continuous torque. Tooth shear and flank pressure are negligible (<60 MPa). Static
torque is **not** the limiting factor.

The body between the two splines is ≥ Ø18.3 mm, so its torsional stress at 94 Nm is
only ≈78 MPa — trivial.

---

## 4. What actually limits the part

Because static strength is ample, the design is governed by these three, all tied to
DMLS 1.2709:

1. **Fatigue at the sharp flat root.** Both profiles currently use `root_fillet = 0`.
   Under reversing/fluctuating torque that is a stress raiser, worsened by DMLS surface
   roughness and any residual porosity. This is the main reason for the root radius,
   HIP and shot peening below.
2. **Tolerance.** Class-5 spline tolerances are tens of µm; DMLS holds ≈±0.1–0.2 mm and
   Ra 6–12 µm. **The spline flanks must be machined/ground** — print with stock, do not
   print the splines to final size.
3. **Corrosion.** 1.2709 (X3NiCoMoTi18-9-5, ≈18Ni300) contains **essentially no
   chromium** and is **not** corrosion-resistant; it rusts in a marine environment.
   Protect it (electroless Ni, DLC/hard-chrome, marine grease) or use a stainless DMLS
   grade (see §7).

Also, per the motor manual: keep **lateral and axial loads off the splines** — the
compliant coupling / torque limiter must take them (which is exactly the alignment
question in §5).

### 4.1 Root radius that is safe to add

On the 9T male the active involute ends at the form Ø12.598 (r 6.299 mm) and the hub
tips reach in to Ø12.700 (r 6.350 mm), while the male root is Ø11.1125 (r 5.556 mm).
So a **root radius up to ≈0.5 mm** can be added without touching the active flank or
the hub tips (theoretical limit ~0.7 mm, keep margin). On the 13T use a modest
**0.2–0.3 mm** radius and verify against the actual Yanmar hub. A radius here is a
large fatigue improvement at zero cost to the fit.

---

## 5. Design choice, misalignment and the coupling architecture

The adapter sits between **two independently-located axes with no single rigid housing
spanning both** (§1.3), so misalignment is part of the design brief, not an afterthought.

**Recommended: a single shaft with two male splines** (9T one end, 13T the other),
**provided it is allowed to float** on both splines. If a compliant element is available
or the alignment cannot be held, see §5.5.

- No bolted/driven joint to fret or loosen, no backlash or imbalance stack-up, and a
  continuous torque path.
- The middle is comfortably sized (≥Ø18.3, τ≈78 MPa).
- Two separate coupling halves only make sense if the part must be split for assembly,
  or if the **compliant/torque-limiting element sits between the halves** — then the
  interface is the misalignment joint and the two-half design is the right one. Bolting
  two rigid halves together is *worse* than a single shaft (same stiffness plus an extra
  fretting joint).

### 5.1 The alignment reality

- The motor is centred on the inner housing (spigot/bore), but the **saildrive leg's axis
  is set across the hull sandwich** the leg's bolts clamp. That path is compliant and
  humidity/thermal/creep-unstable → expect **≈0.1–0.3 mm radial offset and ≈0.1–0.5°
  angular**, slowly drifting.
- Splines are **not** a misalignment joint, and the motor manual forbids lateral loads on
  them. An involute spline tolerates only a little angular error by clearance
  (`atan(c/L_eng)` ≈ 0.14° for 0.05 mm over a 20 mm engagement) before edge contact →
  fretting.
- An involute spline **self-centres under torque**, so the clearance orbit is mostly
  suppressed when transmitting load; the float/rattle appears at low/no torque.

### 5.2 How the three architectures behave

| | Direct double-male shaft | Two halves, **rigidly** bolted | Two halves with a **compliant** interface |
|---|---|---|---|
| Misalignment | one rigid body; floats within spline clearance, else bends and loads the bearings | worst: same rigidity + extra joint (over-constraint, fretting) | best: absorbs offset/angle explicitly |
| Use when | alignment can be held, or shaft long enough to float | never, for misalignment | alignment uncertain, or limiter sits between halves |

A rigid shaft's radial reaction is very sensitive to length (∝ δ/L³), so **maximise the
distance between the two spline engagement zones**:

| offset δ | L = 80 mm | L = 120 mm |
|---|---|---|
| 0.05 mm | 1150 N | 340 N |
| 0.10 mm | 2300 N | 680 N |
| 0.20 mm | 4590 N | 1360 N |

(built-in / deflected-shaft estimate, d = 18 mm, E = 190 GPa; these loads land on the
motor's front bearing, whose allowable radial load at ~3000 rpm is in manual Fig. 20/21.)

### 5.3 Can the torque limiter's play absorb it?

Partly — and it is what Yanmar's own shaft relies on. With clearance at **both** splines
the adapter behaves as a **floating shaft**, self-aligning to a line between the two
axes. That is adequate for **static assembly misalignment**.

But "play" is **backlash, not a spring**: it does not centre anything, it is consumed
before torque is transmitted (reversing shock), and once loaded the spline self-centring
takes over. At the **service speed (~3000 rpm)** the resulting orbit force is small —
1.5–2.5 kg at 0.1–0.3 mm eccentricity gives only **≈15–75 N** (vs 100–500 N at 8000 rpm)
— so vibration is not a problem here, but it is still **wear of the very clearance you
depend on**. Treat the play as the assembly-tolerance accommodation, not the dynamic one.

### 5.4 Ball bearing around the torque limiter — verdict

A steady bearing (inner race on the limiter, outer in the housing) would radially locate
the limiter and take radial load off the splines and the motor bearing. **But in this
hull-mounted arrangement it is not recommended as a misalignment fix:**

- It fixes the limiter axis to the **motor housing**, while the saildrive leg's axis moves
  with the **hull**. The bearing would then fight the saildrive's own bearings —
  over-constraint, extra bearing loads, reduced life.
- At **~3000 rpm** the orbit it would remove is only ≈15–75 N — a marginal benefit.
- A plain deep-groove bearing tolerates only ≈0.03–0.17° before it is unnecessarily
  loaded — the same order as the error you are trying to fix. It would have to be a
  **self-aligning** bearing (self-aligning ball ~2–5°, spherical roller ~0.5–2°).

It becomes reasonable **only after** the leg is given a precision register to the same
housing (§5.5), i.e. once there is a real common reference — and even then the benefit at
3000 rpm is small.

### 5.5 Practical recommendation

1. **Create a common reference without a monolithic housing:** add a machined
   **register/spigot** between the saildrive leg and the inner housing so the hull only
   clamps and does not define alignment; keep centring the motor on the same housing.
   Then dial-indicate the spline axes to ≤ ~0.05 mm / ≤ ~0.1°.
2. **Keep the adapter a floating double-spline shaft**, as **long/slender between the
   splines as packaging allows** (≥ ~100–120 mm if possible), greased, with generous
   lead-in chamfers. This plus the limiter's play absorbs slight misalignment without
   forcing the motor bearing.
3. **If the leg cannot be registered** (alignment unknown/drifting), do not rely on a
   rigid shaft or on play alone — use an explicit **compliant interface** (elastomeric /
   flex-disc coupling). That is exactly the case where the **two-half design with a
   compliant joint wins** over the single shaft.
4. **Check the motor bearing** radial load at ~3000 rpm against manual Fig. 20/21, and do
   a run-up vibration check.

---

## 6. DMLS 1.2709 — build and machine plan

Sequence (soft-state machining before ageing; final grinding after):

| # | Step | Details / why |
|---|---|---|
| 1 | **Design for AM** | Add stock: **0.3–0.5 mm** on spline flanks and bearing diameters, **+1–2 mm** on datum faces. Add the **root radius** (§4.1). Round/relieve non-functional sharp internal corners (powder removal, stress). |
| 2 | **Build orientation** | Shaft axis **vertical (Z up)** → axisymmetric, teeth loaded in-plane (better ductility), minimal support. Support overhangs at shoulders/plate. |
| 3 | **Stress relief** | Before cutting from the plate, per powder supplier (maraging is usually printed martensitic; light stress relief in the ~600 °C class). |
| 4 | **HIP** | Hot isostatic pressing (~1000–1180 °C, ~100–150 MPa) to close porosity — **do this for a rotating, fatigue-loaded part**; large gain in fatigue life and ductility. |
| 5 | **Remove supports / cut from plate** | — |
| 6 | **Rough machine (soft state)** | As-built is ≈32–38 HRC, machinable. Turn bearing seats, mill spline flanks to near-final with the root radius. |
| 7 | **Age harden** | **480–500 °C, ~6 h**, air cool → ≈50–54 HRC, `Rp0.2 ≈1800 MPa`. Small, predictable distortion — leave grinding allowance. |
| 8 | **Finish grind** | Grind spline flanks and bearing diameters **after ageing** to class-5 tolerance, **Ra ≤ 1.6 µm**. |
| 9 | **Shot peen** | Peen spline roots/fillets and shoulder transitions (compressive residual stress). Pick Almen intensity with the supplier; **do not over-peen the small 9T teeth**. |
| 10 | **Corrosion protection** | Electroless nickel (25–50 µm) or DLC/hard-chrome on exposed surfaces; marine spline grease in the coupling; seal the cavity. |

Notes:

- **Do the bulk of machining before ageing**, not after — at 50+ HRC the part is hard to
  cut; only the final grind is done post-ageing.
- **HIP is strongly recommended** for this part (rotating, reversing, fatigue). It adds
  cost/lead time but is the difference between "as-built DMLS fatigue" and a
  trustworthy driveshaft.
- Verify all temperatures/times against the **actual powder supplier's** datasheet
  (EOS MS1 / 1.2709 / 18Ni300 differ slightly).

---

## 7. Material alternative

**17-4PH (1.4542) DMLS** is the pragmatic marine choice if corrosion resistance
matters more than ultimate strength:

- Aged (H900) `Rp0.2 ≈ 1000–1100 MPa` → 9T static SF ≈1.6 (root torsion) at 94 Nm peak
  (≈4 at continuous) — acceptable for a 10 s peak, thinner than 1.2709.
- Much better corrosion resistance (still passivate; not fully seawater-immune).
- Machines and heat-treats conventionally.

Keep **1.2709** only if you need maximum strength and will coat it properly. Duplex
2205 is corrosion-excellent but too weak here (τ at 94 Nm sits at its limit).

---

## 8. Assumptions to verify before release

1. **Torque-limiter slip setting** — governs the real peak envelope; use it if < 94 Nm.
2. **Mating hub engagement lengths** (9T in the motor, 13T in the Yanmar limiter) —
   affects only the already-low shear/flank numbers, but confirm for the record.
3. **Material properties** — take `Rp0.2`, fatigue data and heat-treat from the powder
   supplier's datasheet, not generic tables.
4. **Fatigue life** — not quantified here; needs a torque spectrum or at least the
   limiter setting plus a mean/alternating split. Reversing torque should be treated as
   R ≈ −1 for the alternating component.
5. **13T tooth thinning** — the thinned tooth (1.755 mm at pitch) slightly lowers the 13T
   margin, but it is still ≈2.8× lower stress than the 9T, so the conclusion holds.
6. **Corrosion** — decide 1.2709 + coating vs 17-4PH early; it drives the process chain.
7. **Housing / leg alignment** — measure radial and angular runout of the spline axes;
   prefer a machined register between leg and housing (§5.5). This decides whether a
   rigid shaft is acceptable or a compliant interface is needed.
8. **Design speed** — **~3000 rpm** service (saildrive-limited, §1.1); the 8000 rpm figure
   is the motor's free maximum and is *not* a service condition.
9. **Motor-bearing allowable radial load** at ~3000 rpm (manual Fig. 20/21) vs the
   misalignment reaction in §5.2.

---

## 9. References

- Engiro `ENGIRO_Datasheet_205W_04013_ABC_V010_02.pdf` — torque/power/speed, shaft H.
- Engiro `205W_Manual_V01_10.pdf` §5.5.6 (H1 internal 9T spline), §5.5.5 (G1 13T
  option), lateral/axial-load warning, allowable bearing-load figures.
- `spline_male_9T_16-32_class5.md`, `spline_male_13T_m1.36_class5.md` — profile data.
