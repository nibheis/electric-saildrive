# Spline/Shaft adaptor

This part makes the mechanical connection between the Engiro motor (internal spline shaft) and the torque limiter (internal spline shaft).

## Splines types

### Engiro internal spline
From the specifications:
```
ANSI B92.1 9T 16/32 DP, 30°, flat root, side fit, class 5
```

### Yanmar SD25 input shaft
The torque limiter sits on top of the SD25 vertical shaft. Yanmar does not provide any information on the spline caracteristics.

Here is our best estimate.

The module and fit below are an engineering best match derived from the three facts that could be established: 13 teeth, a Ø15.8 flat root, and a tip trimmed to Ø18.3 from a 3/4” (Ø19.05) original outside diameter.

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


We also did another estimation with m=1.25, which provides basicaly the same spline aspect, but requires negative thinning and other non-standard tricks.

## Perfect alignment motor/saildrive

In case the alignment between the motor and the saildrive's input shaft is garanteed to be perfect at installation and garanteed to stay perfect while functionning, the coupling does not need to have compliance - it can be a simple single shaft with one spline on each end.



<img src="./solid_adaptor_shaft/spline_adaptor_yanmarSD25_Engiro.png" style="width: 50%; height: 50%">

## When a compliant coupling is required

This compliant coupling assembly is designed to sit between the Engiro motor (9T spline) and the SD25 torque limiter (13T):

<img src="./compliant_coupling/compliant_coupling_assembly_open.png" style="width: 45%; height: 45%">
<img src="./compliant_coupling/compliant_coupling_assembly.png" style="width: 45%; height: 45%">