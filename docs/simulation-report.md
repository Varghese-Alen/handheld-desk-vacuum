# Simulation report

All results here are calculated. Nothing has been measured on a real machine yet.

## Tools

| Job | Software |
|---|---|
| 3D model | Creo Parametric |
| Sizing | MATLAB |
| Airflow and dust | Ansys Fluent 2026 R1 |
| Strength | Ansys Mechanical APDL 2026 R1 |
| Mesh | Gmsh |
| Pictures and videos | ParaView and Blender |
| Wiring | KiCad |

## 1. Airflow from the desk to the bin

![Air speed through the nozzle and bin](../media/front-speed-light.webp)

The mouth is held 1.5 mm above a desk. Air flow is 14.3 m³/h.

The first run showed that the swirl cap wasted the most suction. So I made its two openings larger and solved it again.

| Swirl cap | Openings | Pressure loss | Spin in the bin |
|---|---|---|---|
| First | 8 x 13 mm | 1920 Pa | 5.0 m/s |
| Now | 10 x 15 mm | 1680 Pa | 5.0 m/s |

- The loss fell by about 12 %, and the air still spins as fast in the bin.
- The openings are 44 % larger, so I had hoped for more. Much of the loss comes from turning the air, not from the size of the opening.
- The answer moves by up to 5 % because the swirl never fully settles. The table shows the average of the last 200 steps. The two ranges do not overlap.
- The air clings to the upper side of the nozzle. A gentler angle there could help.

<a href="../media/openings-before-after-light.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="../media/openings-before-after-anim-dark.webp"><img src="../media/openings-before-after-anim-light.webp" alt="Air through the front, first openings on top and larger ones below"></picture></a>

First openings on top, larger ones below. Shown 40 times slower than real.

## 2. One small cyclone

![Airflow lines in one cyclone](../media/cyclone-lines-light.webp)

![Pressure in one cyclone](../media/cyclone-pressure-light.webp)

<a href="../media/cyclone-air-light.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="../media/cyclone-air-anim-dark.webp"><img src="../media/cyclone-air-anim-light.webp" alt="Air spinning inside one cyclone"></picture></a>

The moving air is shown 40 times slower than real.

| Mesh | Cells | Pressure loss |
|---|---|---|
| Coarse | 45 thousand | 773 Pa |
| Fine | 111 thousand | 782 Pa |

The two meshes agree within about 1 %. The loss includes the speed of the air as it leaves the cyclone.

## 3. Which dust stays

![Dust kept by one cyclone](../media/dust-capture-light.svg)

I followed 896 grains of each size through the solved air (472 on the coarse mesh). A grain counts as kept if it does not leave through the outlet.

- Half of the grains are kept at about 2.5 thousandths of a millimetre on the fine mesh, and 2.2 on the coarse one. So read it as "between 2 and 3".
- The formula had said 0.66. **It was too kind.**
- Grains of 4 and larger stay. Very fine dust gets through, so the filter is needed.
- Some large grains were still circling at the wall when the run stopped. They are counted as kept.
- The small rise below 1 comes from the way random air movement is modelled. I do not rely on it.

## 4. What it changed

![Where the suction goes](../media/sizing-light.webp)

| Part | First guess | Fluent, first cap | Fluent, larger openings |
|---|---|---|---|
| Nozzle | 660 Pa | 838 Pa | 879 Pa |
| Swirl cap and bin | 566 Pa | 1065 Pa | 861 Pa |
| Nine small cyclones | 1417 Pa | 761 Pa | 798 Pa |
| Total for the machine | 3339 Pa | 3357 Pa | 3249 Pa |
| Air flow | 14.3 m³/h | 14.2 m³/h | 14.5 m³/h |

My two first errors nearly cancelled. The new cap gives about 2 % more air. That is small, but it costs nothing.

The nozzle and cyclones use a little more now, only because more air flows through them.

## 5. Strength

![Stress in the body](../media/stress-body-light.webp)

![Stress in the clear bin](../media/stress-bin-light.webp)

| Body, bend drawn 10 times larger | Clear bin, bend drawn 100 times larger |
|---|---|
| <a href="../media/body-bending-light.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="../media/body-bending-anim-dark.webp"><img src="../media/body-bending-anim-light.webp" alt="The body bending under a push"></picture></a> | <a href="../media/bin-squeezed-light.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="../media/bin-squeezed-anim-dark.webp"><img src="../media/bin-squeezed-anim-light.webp" alt="The clear bin pulled inward by the vacuum"></picture></a> |

| Part and load | Mesh points | Highest stress | Movement |
|---|---|---|---|
| Body, 30 N push on the nozzle tip | 85,614 | 9.6 MPa | 1.69 mm |
| Same | 101,815 | 9.7 MPa | 1.70 mm |
| Clear bin, mouth fully blocked | 27,485 | 1.07 MPa | 0.087 mm |
| Same, finer around the hole | 77,113 | 1.09 MPa | 0.086 mm |

Printed PETG often breaks somewhere above 25 MPa between layers. That is a general figure, not a test of this part.

**One spot has no reliable number.** The table leaves out the first 7 mm at the front of the body, where the load is put on in a simple way. A sharp corner of the twist lock there reads 7.5 MPa on one mesh and 18 MPa on the other. I will watch it on the first print.

## Limits

- The air was solved as steady. Real swirl moves all the time.
- Walls are smooth and there are no leaks. Printed parts are rougher.
- The nozzle and bin were solved on one mesh only.
- One cyclone was solved, not all nine together.
- Dust grains are round, do not stick together and bounce off walls perfectly.
- The blower curve was read by eye from the maker's chart.
- Drops, heat, vibration and wear were not checked.

The result tables are in the `simulation` folder.
