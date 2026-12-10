# Saildrive leg

This is the part between the motor and the propeller, sitting befow the hull, in the water.

1. It takes care of reducing the motor speed (2.13:1 ratio)
1. It offers a standard spline for the propeller
1. It keeps the water out...
1. ... and the oil inside

The selected saildrive leg (Yanmar SD25) comes with a torque limitor (part 29), placed on top of the input shaft.
This is where the mechanical coupling with the motor is happening.

Note that we only use the lower part of the SD25 saildrive assembly. The top part has the gearbox (Forward/Reverse) for diesel engines - which is not needed.

<img src="./SD25_lower_unit.png" style="width: 50%; height: 50%">

## The lower assembly

Yanmar provides `.step` files for most engine/saildrive, usually showing the external envelop of their products. From Yanmar SDe15 `.step` file, we were able to extract most parts of the SD25 lower assembly (yes, Yanmar SDe15 uses the SD25 lower assembly, the `.step` files comfirm that; the reduction ratio 2.13:1 also matches) :

<img src="./SDe15.jpg" style="width: 50%; height: 50%">

Extracted SD15 aluminium leg:

<img src="./SD25_lower_assembly.png" style="width: 50%; height: 50%">

What is important here is the bolt pattern :
- All bolts are M10.
- All holes are ø 11.00 mm and located 65.00 mm from the center (shaft)
- Port and starboard holes are 22.5° above and 22.5° below horizontal axis.
- Front and back holes are 25° right and 25° left of the vertical axis.

Note:
- the saildrive top plate is 13.00 mm thick and Yanmar shows 2.00 mm thick washers (M10, OD ø16.00 mm)