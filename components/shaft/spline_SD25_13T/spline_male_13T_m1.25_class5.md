# Creating the splined shaft — Yanmar SD25 torque-limiter side, 13T, m1.25, 30°, flat root, side fit, class 5

Procedure to create the **male (external)** spline of the second coupling, on the
torque-limiter (Yanmar SD25) side, with the built-in SolidCraft feature
`model/create/shaft spline` (command `shaft_spline.insert`) as a **new shaft**:
`make = shaft`, **no face selected**, `length` = shaft length.

This mirrors the 9-tooth procedure in `spline_male_9T_16-32_class5.md`. Unlike the
9T spline (SAE A, fully standardised), **Yanmar publishes no drawing or dimensions
for this spline**, so the module and fit below are an engineering best match derived
from the two diameters that could be measured. The reasoning is recorded so the
guess can be checked and corrected later.

## Input data (measured on the Yanmar side)

| Quantity | Value | Reliability |
|---|---|---|
| Number of teeth | 13 | counted |
| Major (tip) Ø | 18.3 mm | from the raw shaft Ø; tips left at bar diameter |
| Flat-root (minor) Ø | 15.8 mm | measured |
| Pressure angle | 30° (assumed) | common; not verified |
| Root | flat, no fillet | as measured |
| Standard / drawing | none published by Yanmar | — |

The tips are described as "probably trimmed for easier fitment", so **Ø18.3 is an
actual, reduced tip**, not necessarily the basic tip of a standard spline.

## Choosing the standard — decisions and rationale

The 9T spline uses a **16/32 DP, 30°, flat-root, side-fit** involute (ANSI B92.1).
For 13 teeth that pitch is far too coarse: a 13T 16/32 spline is Ø22.2 major /
Ø18.5 minor, both well above the measured Ø18.3 / Ø15.8. A finer pitch is required,
which rules out the 16/32 family and points to a **metric module (ISO 4156 / JIS B 1603)
or a 20/40 DP** spline.

**Module.** For a 30° involute the pitch circle must lie between root and tip, so
`15.8 < m·z < 18.3`, i.e. **m between 1.215 and 1.408 mm**. The standard module series
(ISO 4156: 0.5, 0.75, 1, 1.25, 1.5, …) leaves **only m = 1.25 mm** in that window
(m = 1.5 gives pitch Ø19.5 > tip Ø18.3, which is impossible). The usual first guess
`m ≈ major/(z+1) = 18.3/14 = 1.31 mm` also lands closest to 1.25. So:

- **m = 1.25 mm** (equivalent to ≈20.3 DP; nearest ANSI pair is 20/40).

**Tip and root.** With m = 1.25 the standard 30° flat-root proportions
(addendum 0.5·m, dedendum 0.75·m) give major Ø17.5 and minor Ø14.4 — **not** the
measured Ø18.3 / Ø15.8. The measured pair is (a) about 0.8 mm further out on the tip
and (b) about 1.4 mm shallower on the root. Their **tooth depth is 2.5 mm**, versus
3.125 mm for a standard m1.25 profile, i.e. the real spline is **reduced-depth / shallow**
(a stub form), consistent with the "trimmed" note. The two measured diameters are
therefore reproduced **exactly**, independently of the standard, by setting the
addendum and dedendum coefficients:

- addendum `a = (18.3/1.25 − 13)/2 = 0.82` → major = 1.25·(13 + 2·0.82) = **Ø18.30**
- dedendum `d = (13 − 15.8/1.25)/2 = 0.18` → minor = 1.25·(13 − 2·0.18) = **Ø15.80**

`profile_shift` stays 0 so the tooth flanks remain the plain 30° module-1.25 involute
on the Ø16.25 pitch circle. **Note this puts the pitch circle close to the root** —
that is a direct consequence of the measured shallow root and is the main assumption
to verify (see *Open items*).

**Pressure angle.** 30° kept: standard for involute splines, and the only angle for
which the module inference above is valid.

**Fit class.** This is a coupling joint, separated from both machines by a TPU element,
so it must assemble easily and tolerate a little misalignment; the TPU provides the
compliance. **ISO 4156 class 5** is kept as the manufacturing tolerance grade — the
general-purpose machine-tool class, matching the 9T spline — giving a total
tooth-thickness band `(T+λ) = 0.070 mm` at pitch Ø16.25 (class 4 is tighter, classes
6–7 looser).

However, the **nominal tooth thickness is not taken from the basic thickness plus a
fit allowance**. This spline is non-standard and shallow, and the observed Yanmar tooth
is much wider than a basic involute, so the thickness is set geometrically by the
negative thinning derived in the next section. Class 5 then applies as the
manufacturing band around that nominal.

## Choice of thinning — equal tip and root lands

The tooth on the observed Yanmar shaft looks close to constant-width: the flat on top
of a tooth (tip land) and the flat at the bottom of the gap (root land) are about the
same length. A positive thinning thins the tooth and makes the tip land shorter than
the root land; a **negative thinning thickens the tooth**, widening the tip land and
narrowing the root land until the two match.

With m = 1.25, z = 13, 30° (pitch R = 8.125, base R = 7.0365, tip R = 9.15, root
R = 7.90) the involute gives the tooth arc thickness at any radius R:

    s(R) = 2R·[ s_pitch/(2·R_pitch) + inv(30°) − inv(α(R)) ],   cos α(R) = R_base/R

with `s_pitch = π·m/2 − thinning`. The tip land is `s(tip)`; the root land is the gap
`2π·R_root/z − s(root)`. Setting them equal:

| Thinning | Tip land | Root land |
|---|---|---|
| −0.25 mm (trial) | 0.956 | 1.425 |
| **−0.473 mm (equal lands)** | **1.207** | **1.207** |

So use **`thinning = -0.473 mm`** (≈ −0.47). This makes the tooth **2.437 mm thick at
the pitch circle** (vs 1.964 basic), which reproduces the observed near-constant width.
(If you instead want the two flats to subtend the *same angle* in the end view, use
−0.558 mm; equal arc length is the more natural reading of "same length".)

## Parameters for `shaft_spline.insert`

Values are entered with a decimal point; every field also accepts the exact expression
shown. Fields marked *default* can be left as they are.

| Field | Value | Exact expression | Note |
|---|---|---|---|
| `type` | `involute` | — | metric 30° involute |
| `teeth` | `13` | — | |
| `module` | `1.25` mm | `1.25` | ISO 4156 preferred module (≈20.3 DP); see rationale |
| **`addendum`** | **`0.82`** | `(18.3/1.25 - 13)/2` | **not the 0.5 default** → major Ø18.30 |
| **`dedendum`** | **`0.18`** | `(13 - 15.8/1.25)/2` | **not the 0.85 default** → minor Ø15.80 (shallow, as measured) |
| `pressure_angle` | `30` | — | |
| `profile_shift` | `0` | — | plain involute on the Ø16.25 pitch circle |
| **`root_fillet`** | **`0`** | — | flat root, sharp corners (as measured) |
| `tip_clearance` | `0` | — | no effect on the shaft tip; only sets the hub root |
| `form_clearance` | `0` | — | no effect on the shaft; cF = 0.1·m = 0.125 mm applies to the hub only |
| **`thinning`** | **`-0.473`** mm | `-0.473` | **negative thickens the tooth** → equal tip/root lands; see its section |
| `side_clearance` | `0` | — | no effect on the shaft; see the hub note |
| `hub_addendum` | `0.5` | — | *default*; used only if a hub is made |
| `make` | `shaft` | — | male external spline |
| `length` | shaft length | — | no effect on the profile |
| `end_chamfer` | *(empty)* | — | lead-in chamfer is a separate choice for assembly |

## Tooth thickness and the mating hub

The basic tooth thickness at the pitch circle is `π·m/2 = 1.9635 mm`, but the geometric
thinning above sets the actual nominal thickness:

**s_pitch = 1.9635 − (−0.473) = 2.437 mm**

with tip land = root land = **1.207 mm** and pitch space `π·m − s_pitch = 3.927 −
2.437 = 1.490 mm`. The class-5 manufacturing band `(T+λ) = 0.070 mm` applies around
this nominal, i.e. the tooth may be made between **2.367 and 2.437 mm**.

For completeness, `thinning` is common to both members and `side_clearance` adds play
at the pitch circle: hub space = `π·m/2 − thinning + side_clearance = 2.437 +
side_clearance`. For a male-only part leave `side_clearance = 0`; when the mating
internal spline is cut, set `side_clearance` to the desired backlash (e.g. 0.02–0.05 mm
for this TPU coupling).

## Expected dimensions (to check on the model)

| Check | Expected |
|---|---|
| Major Ø | 18.300 |
| Minor Ø | 15.800 |
| Pitch Ø (m·z) | 16.250 |
| Base Ø (D·cos30°) | 14.073 |
| Circular pitch (π·m) | 3.9270 |
| Tooth thickness at pitch (nominal) | 2.437 |
| Tip land (arc, at Ø18.3) | 1.207 |
| Root land (arc, at Ø15.8) | 1.207 |
| Tooth depth (major−minor) | 2.500 |

The profile is 13-fold symmetric. The section area and bounding box depend on the
phase of the teeth; the outer envelope is Ø18.3.

## Open items to verify before cutting metal

1. **The pitch circle is inferred, not measured.** The measured tip/root alone do not
   fix the module; `m = 1.25` is the only standard module compatible with the measured
   envelope and matches the `major/(z+1)` first guess. The safest check is a **test
   fit** (3D print or soft jaw) against the real Yanmar hub. If the hub can be measured,
   its tooth thickness at a known radius pins the module exactly.
2. **Shallow root.** A standard m1.25 root would be ≈Ø14.4; the measured Ø15.8 is
   ≈1.4 mm shallower. The parameters above reproduce the measured Ø15.8. If the real
   mating hub is *deeper* than Ø15.8, the teeth will interfere — in that case deepen
   the root (see the alternative below) rather than keep the measured value.
3. **Reduced tip.** Ø18.3 may be a trimmed tip. It is used as given; if the hub root
   is tighter, lower `addendum` accordingly (e.g. `0.78` → Ø18.2).
4. **Pressure angle.** 30° assumed. A 37.5° hub would not mesh; verify if possible.
5. **Oversize tooth.** The negative thinning gives a 2.437 mm tooth at the pitch circle
   (basic is 1.964 mm). That is deliberate — it reproduces the observed male — but it
   means this is **not a controlled-clearance standard fit**: the mating internal spline
   must have correspondingly wide spaces. Confirm against the real hub before cutting;
   the class-5 band above is a manufacturing tolerance on the nominal, not a backlash
   allowance.

## Alternative: standard-depth profile

If the mating hub turns out to be a full-depth m1.25 spline (root ≈Ø14.4), drop the
assumption that Ø15.8 is the root and use the standard proportions instead, keeping
only the measured tip:

| Field | Standard-depth value |
|---|---|
| `addendum` | `0.5` (major default Ø17.5; raise to `0.82` if Ø18.3 must be kept) |
| `dedendum` | `1.0` → minor = 1.25·(13 − 2·1.0) = **Ø13.75** (safely below Ø14.4, stronger teeth) |

This gives a deeper, stronger root and more clearance for the hub tips; it simply no
longer reproduces the measured Ø15.8.

## Non-standard module alternative

If a matching hob/cutter at a non-standard module is acceptable and the true pitch is
suspected to be the mid-envelope, **m ≈ 1.31 mm** (pitch ≈Ø17.05) makes the tooth
symmetric about the measured tip/root (addendum = dedendum ≈ 0.48). Use only if a
measurement of the mating hub supports it; `m = 1.25` is preferred for tooling.
