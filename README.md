# Mini Machine Vise: CAD, drawings and CNC programs

Course project for Computer-Aided Manufacturing (MEC 313 / M1471), Benha Faculty of Engineering, Fall 2026.

A 0 to 40 mm machine vise: six machined parts in aluminium 6061-T6 and five standard screws, modelled in SolidWorks, drawn to ISO 2768-m, and programmed by hand in Fanuc ISO for the EMCO Concept Mill 105 and the EMCO Concept Turn 60.

![Assembly](cad/renders/Assembly_Iso_v3.png)

## What is in the repository

| Folder | Contents |
| --- | --- |
| `cad/` | The six SolidWorks parts, the assembly, the standard fasteners, the design specification and the renders |
| `drawings/` | Seven-sheet drawing set to ISO 2768-m: the assembly and one sheet per part |
| `gcode/` | Twelve hand-written Fanuc programs, one file per part setup |

## The vise

| Part | Size (mm) | Machine |
| --- | --- | --- |
| Base plate | 90 x 74 x 10, blind slot 57 x 10 x 5 | Mill 105 |
| Fixed jaw | 14 x 34 x 48 | Mill 105 |
| Front screw block | 14 x 26 x 48, internal M10 x 1.5 | Mill 105 |
| Movable jaw | 14 x 34 x 48, guide tongue 10 x 9.6 x 4 | Mill 105 |
| Lead screw | 16 dia x 84, M10 x 1.5 thread, 6 dia cross hole | Turn 60, then Mill 105 |
| Handle bar | 6 dia x 42 | Turn 60 |

Clamping stroke 0 to 40 mm. The assembly weighs 368.54 g, of which the six machined parts are 341.77 g and the fasteners 26.77 g.

Three details that took the work:

- The movable jaw carries an integral tongue that rides in a blind slot in the base plate, so the jaw cannot lift or twist under clamping load. Side clearance is 0.2 mm per side and the tongue has 1 mm below it.
- The lead screw both pushes and pulls the jaw. A 6 x 4.4 mm groove near the nose takes an M4 set screw through the top of the jaw, which locks the shoulders without stopping the screw from turning.
- The handle clears the bench in every position. At full stroke with the handle vertical it sits 4 mm in front of the base plate, and its lowest point is 3 mm above the table. The assembly file carries the proof.

![Handle clearance](cad/renders/Proof_Closed_VerticalHandle_90deg.png)

## The programs

Twelve programs, Fanuc ISO, written by hand. Each file is one setup.

| File | Part and setup |
| --- | --- |
| `01_Base_Plate_O0001.nc` | Base plate: face, outside profile, holes |
| `02_Fixed_Jaw_Setup1_O0002.nc` | Fixed jaw, first setup |
| `02_Fixed_Jaw_Setup2_Groove_O0012.nc` | Fixed jaw, flipped, gripping groove |
| `03_Front_Screw_Block_Setup1_O0003.nc` | Front screw block, first setup |
| `03_Front_Screw_Block_Setup2_Thread_O0013.nc` | Front screw block, M10 x 1.5 thread |
| `04_Movable_Jaw_Setup1_Tongue_O0004.nc` | Movable jaw, tongue and body |
| `04_Movable_Jaw_Setup2_TopM4_O0014.nc` | Movable jaw, top M4 hole |
| `04_Movable_Jaw_Setup3A_NoseBore_O0024.nc` | Movable jaw, nose bore |
| `04_Movable_Jaw_Setup3B_Groove_O0034.nc` | Movable jaw, gripping groove |
| `05_Lead_Screw_Setup1_Turning_O0005.nc` | Lead screw, turning |
| `05_Lead_Screw_Setup2_CrossHole_O0015.nc` | Lead screw, cross hole |
| `06_Handle_Bar_Turning_O0006.nc` | Handle bar, turning |

They follow the conventions of the course lab sheets: a G90 G21 G17 G54 setting block, tool change as T.. M6, profiles with G41 D1 and G40, drilling with G81 or G83 closed by G80, lathe roughing and finishing with G71 and G70, threading with G76, spindle clamp G50 and constant surface speed G96.

## Video

[CAM verification of the six parts](https://drive.google.com/file/d/1bY6cfzu5G-rThpn8tVNtUHXMp40m8-wy/view?usp=sharing): each program is run in SwanSoft and in SolidWorks CAM, with the G-code on screen and the toolpath cutting the stock.

## Drawings

Seven sheets, ISO 2768-m general tolerances: sheet 1 is the assembly with the parts list, sheets 2 to 7 are the base plate, fixed jaw, front screw block, movable jaw, lead screw and handle bar.

## Author

Amr Ahmed Hafez, Mechatronics Engineering, Benha Faculty of Engineering.

## License

MIT, see `LICENSE`.
