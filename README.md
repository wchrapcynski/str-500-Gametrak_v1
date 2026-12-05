# Gametrak V1 String Controller Mount

<img width="1301" height="878" alt="image" src="https://github.com/user-attachments/assets/f7cc749d-19a8-40e2-920b-76dfe7d30076" />

A 3D-printable mounting plate for using **Gametrak V1** hardware with **[STR-500 String Sampler](https://github.com/yannseznec/STR500-stringSampler)** by Yann Seznec, a granular string sampler built on the Daisy Seed.

That project was designed around the **Gametrak V2**. This plate adapts it to the V1 by mounting two parts taken from a V1 controller: the **string pull mechanism** and the **string winder**. The plate also has mounts for a PCB.

> **Note:** This plate does **not** fit inside the enclosure from the [STR-500](https://github.com/yannseznec/STR500-stringSampler). It's intended for use with that project, but you'll need your own way to house it.

The part was originally designed in Tinkercad and rebuilt in **FreeCAD 1.1** as a fully parametric model, so it can be modified easily.

## Status: work in progress

- ✅ The Gametrak V1 string pull mech and string winder both mount and fit.
- ⏳ Not yet tested in use.
- ⏳ PCB bracket not yet designed. The PCB will sit in a separate bracket that bolts to the two PCB mounts (brass inserts) on the plate.

## Files

| File | Use |
|---|---|
| `string_controller_mount.FCStd` | FreeCAD source (parametric, editable) |
| `string_controller_mount.step` | STEP solid for other CAD programs (Fusion, Onshape, SolidWorks, etc.) |
| `string_controller_mount.stl` | Ready-to-slice mesh |

## Overview

- **Plate:** 110 × 180 × 3 mm
- **Overall height:** 40.5 mm
- **Units:** millimeters. The origin is at the plate's front-left bottom corner.

| Feature | Qty | Size | Purpose |
|---|---|---|---|
| Plate mounting holes | 6 | Ø3.2 through | Mounting the plate |
| PCB mounts | 2 | Ø8 bosses, 4 mm tall, Ø4.5 through-holes | Brass heat-set inserts for the PCB |
| String pull mech – short posts | 2 | Ø4.5, 14 mm tall, Ø2 × 7 mm holes | Holds the string pull mech |
| String pull mech – tall posts | 2 | Ø4.5, 37.5 mm tall, Ø2 × 10.5 mm holes, one gusset each | Holds the string pull mech |
| String winder – posts | 3 | Ø5, 20 mm tall, Ø2 × 10 mm holes, two gussets each | Holds the string winder |
| String winder – large post | 1 | Ø10 base stepping to Ø8, 20 mm tall, Ø2 × 10 mm hole | Holds the string winder |

Post heights are measured from the top of the plate.

## Printing

- Print flat, with the plate on the bed. Supports aren't needed: the gussets slope up from the plate, so nothing overhangs.
- Press the brass inserts into the PCB mounts with a soldering iron. The holes go through the plate, which gives displaced plastic somewhere to go.

## Modifying in FreeCAD

Everything is in a single Part Design **Body**. The tree is grouped by function: **Plate**, **PCB mounts**, **String pull mech** and **String winder**. Each feature's name includes its diameter, and each feature has a matching sketch with the same name.

- **Moving a post:** edit its sketch. Post positions are set with Horizontal and Vertical Dimensions measured from the origin.
- **Changing heights:** edit the Pad length. Pads start from the XY plane (Z = 0), so the length is the height to the top of the post, including the 3 mm plate.
- **Gussets:** these are triangles sketched on datum planes, one for each row of posts ("Gusset plane – …"), and padded 4.5 mm symmetric to the plane. If you move a post, move its gusset triangle and datum plane to match.
- **Hole depths:** set on each hole Pocket. The tall-post holes are cut after the gussets, so the gussets don't fill them.

Built with FreeCAD 1.1.3.

## License

This design is open source hardware, released under the **CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S v2)**.

You may use, modify, make and distribute it. If you distribute a modified version, you must release its source (for example the FreeCAD file) under the same license.

Full license text: https://ohwr.org/cern_ohl_s_v2.txt
