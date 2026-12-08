# Creating the splined shaft — Yanmar SD25 torque-limiter side, 13T, m1.36 (3/4" OD), 30°, flat root, side fit, class 5

Procedure to create the **male (external)** spline of the second coupling, on the
torque-limiter (Yanmar SD25) side, with the built-in SolidCraft feature
`model/create/shaft spline` (command `shaft_spline.insert`) as a **new shaft**:
`make = shaft`, **no face selected**, `length` = shaft length.

This mirrors the 9-tooth procedure in `spline_male_9T_16-32_class5.md`. Unlike the
9T spline (SAE A, fully standardised), **Yanmar publishes no drawing or dimensions
for this spline**, so the module and fit below are an engineering best match derived
from the three facts that could be established: 13 teeth, a Ø15.8 flat root, and a
tip trimmed to Ø18.3 from a **3/4" (Ø19.05) original outside diameter**. The
reasoning is recorded so the guess can be checked and corrected later.

> This supersedes an earlier draft that assumed m = 1.25. The 3/4" original OD is a
> much better fit to the measurements — see *Choosing the standard* — and it removes
> the "shallow root" problem the m1.25 draft had to work around.

## Input data (measured on the Yanmar side)

| Quantity | Value | Reliability |
|---|---|---|
| Number of teeth | 13 | counted |
| Original major (tip) Ø | **19.05 mm (3/4")** | stated; tips then turned down |
| Major (tip) Ø as found | 18.3 mm | trimmed 0.375 mm/side for easy fitment |
| Flat-root (minor) Ø | 15.8 mm | measured |
| Pressure angle | 30° (assumed) | common; not verified |
| Root | flat, no fillet | as measured |
| Standard / drawing | none published by Yanmar | — |

The tips are described as "probably trimmed for easier fitment", so **Ø18.3 is an
actual, reduced tip**; the basic tip of the original spline was the 3/4" bar, Ø19.05.

## Choosing the standard — decisions and rationale

The 9T spline uses a **16/32 DP, 30°, flat-root, side-fit** involute (ANSI B92.1).
For 13 teeth that pitch is far too coarse: a 13T 16/32 spline is Ø22.2 major /
Ø18.5 minor, both well above the measured Ø18.3 / Ø15.8. A finer pitch is required.

**The 3/4" clue fixes the module.** For a 30° flat-root involute the standard major
diameter is `D_ee = m·(z + 1)`. With the original tip at the 3/4" bar diameter:

    m = 19.05 / (13 + 1) = 19.05 / 14 = 1.3607 mm   (≈ 18.67 DP)

This is the single most convincing reading, for two independent reasons:

1. **Trimming is only physical if the standard tip exceeds Ø18.3.** With m = 1.25 the
   standard tip is `1.25·14 = Ø17.5`, *smaller* than the measured 18.3 — you cannot
   "trim down" to 18.3 from 17.5. With m = 1.3607 the standard tip is exactly Ø19.05
   and the measured 18.3 is a clean 0.375 mm/side reduction. This rules out m = 1.25.
2. **The measured root is a standard root at this module.** Standard 30° flat-root
   minor is `D_ie = m·(z − 1.5)`:

   | Root formula | Value at m = 1.3607 |
   |---|---|
   | ISO 4156, flat root: m·(z − 1.5) | **Ø15.648** |
   | ANSI B92.1 style: m·(z − 1.35) | Ø15.852 |
   | **Measured** | **Ø15.8** |

   The measured Ø15.8 sits right between the two standard values — it is an ordinary
   standard minor, not the ≈1.4 mm-shallow "anomaly" the m1.25 draft had to fake with
   addendum 0.82 / dedendum 0.18.

So the real spline is a plain 30° flat-root involute of **module ≈1.36**, cut on 3/4"
bar, with the tips later turned down to 18.3. Equivalent pitch DP is **≈18.67**, which
is **not a preferred module** and **not a catalogue SAE size** (SAE puts 13 teeth at
Ø0.875" 16/32 or Ø1.75" 8/16) — so this is a bespoke/proprietary size needing a
dedicated hob or cutter. That is the price of a geometry that explains all the data.

**Tip and root for the model.** To reproduce the male that is known to fit the hub,
model the **trimmed tip Ø18.3** and a **standard root Ø15.648** (0.15 mm deeper than
the measured 15.8 — safer clearance for the hub tips, and does not touch the working
flanks). Relative to the pitch circle Ø17.689:

- addendum `a = (18.3/1.3607 − 13)/2 = 0.2244` → major = 1.3607·(13 + 2·0.2244) = **Ø18.30**
- dedendum `d = 0.75` (standard) → minor = 1.3607·(13 − 2·0.75) = **Ø15.648**

`profile_shift` stays 0 so the flanks are the plain 30° module-1.36 involute on the
Ø17.689 pitch circle. (The original untrimmed spline is simply addendum 0.5, major
Ø19.05 — see the last alternative.)

**Pressure angle.** 30° kept: standard for involute splines, and the 3/4"-major
relation `D_ee = m(z+1)` used above is the 30° flat-root form.

**Fit class.** This is a coupling joint, separated from both machines by a TPU element,
so it must assemble easily and tolerate a little misalignment; the TPU provides the
compliance. **ISO 4156 class 5** is used as the manufacturing tolerance grade — the
general-purpose machine-tool class, matching the 9T spline — giving a total
tooth-thickness band `(T+λ) = 0.073 mm` at pitch Ø17.689 (class 4 tighter, classes 6–7
looser).

## Choice of thinning — equal tip and root lands

The tooth on the observed Yanmar shaft looks close to constant-width: the flat on top
of a tooth (tip land) and the flat at the bottom of the gap (root land) are about the
same length. A **positive thinning thins the tooth** (wider gap, narrower tip); a
negative thinning thickens it.

On the corrected, deeper profile the basic tooth is already **tip-heavy** once the tip
is trimmed: at `thinning = 0` the tip land is 1.83 mm but the root gap is only 1.10 mm.
So — the opposite of the earlier m1.25 draft — here we must **thin** the tooth
(positive) to equalise the lands, not thicken it.

With m = 1.3607, z = 13, 30° (pitch R = 8.8447, base R = 7.6597, tip R = 9.15, root
R = 7.8241) the involute gives the tooth arc thickness at any radius R:

    s(R) = 2R·[ s_pitch/(2·R_pitch) + inv(30°) − inv(α(R)) ],   cos α(R) = R_base/R

with `s_pitch = π·m/2 − thinning`. The tip land is `s(tip)`; the root land is the gap
`2π·R_root/z − s(root)`. Setting them equal:

| Thinning | Tip land | Root land |
|---|---|---|
| 0 (basic) | 1.829 | 1.096 |
| +0.25 | 1.570 | 1.317 |
| **+0.382 (equal lands)** | **1.434** | **1.434** |

So use **`thinning = +0.382 mm`** (≈ +0.38). This makes the tooth **1.755 mm thick at
the pitch circle** (vs 2.137 basic) and reproduces the observed near-constant width.
A positive thinning is a **deliberately loose tooth**, which is consistent with the
same "easy fitment" intent that led to trimming the tips.

> If a tighter, more conventional mesh is preferred, use `thinning ≈ 0.05` instead
> (tooth 2.087 mm) and accept a tip-heavy land (1.78 mm tip vs 1.14 mm root). Build a
> test piece and choose between the two from how it fits the real hub.

## Parameters for `shaft_spline.insert`

Values are entered with a decimal point; every field also accepts the exact expression
shown. Fields marked *default* can be left as they are.

| Field | Value | Exact expression | Note |
|---|---|---|---|
| `type` | `involute` | — | metric 30° involute |
| `teeth` | `13` | — | |
| `module` | `1.3607` mm | `19.05/14` | from the 3/4" (Ø19.05) major; ≈18.67 DP; not a preferred module |
| **`addendum`** | **`0.2244`** | `(18.3*14/19.05 - 13)/2` | **not the 0.5 default** → trims tip to Ø18.30 |
| **`dedendum`** | **`0.75`** | `0.75` | standard 30° flat root → minor Ø15.648 (≈ measured 15.8) |
| `pressure_angle` | `30` | — | |
| `profile_shift` | `0` | — | plain involute on the Ø17.689 pitch circle |
| **`root_fillet`** | **`0`** | — | flat root, sharp corners (as measured) |
| `tip_clearance` | `0` | — | no effect on the shaft tip; only sets the hub root |
| `form_clearance` | `0` | — | no effect on the shaft; cF = 0.1·m = 0.136 mm applies to the hub only |
| **`thinning`** | **`0.382`** mm | `0.382` | **positive = thinner tooth** → equal tip/root lands; see its section |
| `side_clearance` | `0` | — | no effect on the shaft; see the hub note |
| `hub_addendum` | `0.5` | — | *default*; used only if a hub is made |
| `make` | `shaft` | — | male external spline |
| `length` | shaft length | — | no effect on the profile |
| `end_chamfer` | *(empty)* | — | lead-in chamfer is a separate choice for assembly |

## Tooth thickness and the mating hub

The basic tooth thickness at the pitch circle is `π·m/2 = 2.137 mm`, but the thinning
above sets the actual nominal thickness:

**s_pitch = 2.137 − 0.382 = 1.755 mm**

with tip land = root land = **1.434 mm** and pitch space `π·m − s_pitch = 4.275 −
1.755 = 2.519 mm`. The class-5 manufacturing band `(T+λ) = 0.073 mm` applies around
this nominal, i.e. the tooth may be made between **1.682 and 1.755 mm** (thinning
0.455 to 0.382).

For completeness, `thinning` is common to both members and `side_clearance` adds play
at the pitch circle: hub space = `π·m/2 − thinning + side_clearance = 1.755 +
side_clearance`. For a male-only part leave `side_clearance = 0`; when the mating
internal spline is cut, set `side_clearance` to the desired extra backlash (e.g.
0.02–0.05 mm for this TPU coupling). The positive `thinning` already provides a loose
fit on its own.

## Expected dimensions (to check on the model)

| Check | Expected |
|---|---|
| Major Ø (trimmed model) | 18.300 (uncut original = 19.050) |
| Minor Ø (standard root) | 15.648 (measured 15.8) |
| Pitch Ø (m·z) | 17.689 |
| Base Ø (D·cos30°) | 15.319 |
| Circular pitch (π·m) | 4.2748 |
| Basic tooth thickness | 2.1374 |
| Nominal tooth thickness (thinning 0.382) | 1.755 |
| Tip land (arc, at Ø18.3) | 1.434 |
| Root land (arc, at Ø15.648) | 1.434 |
| Tooth depth (major − minor) | 2.652 |
| Diametral pitch (25.4/m) | 18.67 |

The profile is 13-fold symmetric. The section area and bounding box depend on the
phase of the teeth; the outer envelope is Ø18.3.

## Open items to verify before cutting metal

1. **Module comes from the 3/4" original OD.** `m = 19.05/14 = 1.3607` is not a
   preferred module and 18.67 DP is not a catalogue SAE size, so a **dedicated cutter
   is required**. The safest check is a **test fit** (3D print or soft jaw) against the
   real Yanmar hub. Measuring the hub's space width, or the male's tooth thickness at a
   known radius, would pin the pitch exactly.
2. **Tip is modelled trimmed (Ø18.3).** This reproduces the male known to fit. If full
   flank engagement is wanted and the hub allows it, model the untrimmed spline instead
   (addendum 0.5 → Ø19.05; see the last alternative), then turn down only if it binds.
3. **Root is standard Ø15.648**, 0.15 mm deeper than the measured 15.8 — this is the
   safe choice (clearance for the hub tips, working flanks unaffected). Keep it.
4. **Pressure angle 30° assumed.** A 37.5° hub would not mesh; verify if possible.
5. **Loose tooth.** A positive thinning of 0.382 gives a 1.755 mm tooth (basic is
   2.137 mm) — a deliberately loose fit that matches the observed constant-width male
   and the "easy fitment" intent. If the real hub proves tight, this is already the
   loose option; if a firmer mesh is wanted, reduce toward `thinning = 0.05`. The
   class-5 band above is a manufacturing tolerance on the nominal, not a backlash
   allowance.

## Alternative: untrimmed standard spline (major Ø19.05)

The original, before the tips were turned down. Deeper, full flanks, standard
proportions:

| Field | Untrimmed value |
|---|---|
| `addendum` | `0.5` → major = 1.3607·(13 + 1) = **Ø19.050** |
| `dedendum` | `0.75` → minor = **Ø15.648** (unchanged) |
| `thinning` | as above (`0.382` for equal lands; `≈0.14` gives equal lands on the untrimmed tip) |

Use only if the hub is found to accept Ø19.05; otherwise the trimmed Ø18.3 above is the
proven fit.

## Alternative: m = 1.25 (the earlier draft — not recommended)

Kept only for reference. It matches the measured envelope **only by enlarging the tip
above standard** (addendum 0.82 → Ø18.3, whereas a standard m1.25 tip is Ø17.5), which
contradicts the "trimmed" evidence, and it needs an implausible negative thinning
(−0.47, a 24 %-oversize tooth) to fake constant width. It is physically inconsistent
with the 3/4" original OD, so prefer the m = 1.3607 model above.
