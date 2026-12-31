# Handheld desk vacuum cleaner

A small cordless vacuum for crumbs, dust and eraser bits on a desk. Most parts are 3D printed. The blower, cells and boards are ones you can buy.

**[Project page](https://varghese-alen.github.io/#/project/handheld-desk-vacuum) · [Build and test guide](docs/build-and-test-guide.md) · [Simulation report](docs/simulation-report.md) · [Download](https://github.com/Varghese-Alen/handheld-desk-vacuum/archive/refs/heads/main.zip)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/hero-dark.webp">
  <img src="media/hero-light.webp" alt="Desk vacuum with a black nozzle, clear bin, plum cyclones and almond body">
</picture>

**Status: designed and simulated, first build is next.** Every number below is calculated.

## What this project shows

- **Product design:** a shape that follows the air path and keeps the engineering visible.
- **Airflow simulation:** the nozzle, bin and cyclone solved in Ansys Fluent, with dust grains followed through the air.
- **Strength simulation:** the body and the clear bin solved in Ansys Mechanical APDL on two meshes each.
- **Redesign:** the simulation showed where my first formulas were wrong, so I changed the front of the machine and solved it again.

## At a glance

| | |
|---|---|
| Size | 261 mm long, 209 mm tall |
| Weight | about 630 g with battery |
| Air flow | about 14.5 m³/h |
| Air speed at the mouth | about 25 m/s |
| Running time | about 30 minutes |
| Cleaning stages | clear bin, nine small cyclones, pleated filter |

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/section-dark.webp">
  <img src="media/section-light.webp" alt="Cut view of the vacuum">
</picture>

1. Fast air at the thin mouth lifts the dirt.
2. The air turns in the clear bin. Crumbs stay there.
3. Nine small cyclones take out finer dust.
4. A pleated filter catches the rest.

## What the simulation showed

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/cyclone-lines-dark.webp">
  <img src="media/cyclone-lines-light.webp" alt="Airflow lines spinning inside one cyclone, solved in Ansys Fluent">
</picture>

| Air inside one cyclone | Before and after the larger openings |
|---|---|
| <a href="media/cyclone-air-light.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="media/cyclone-air-anim-dark.webp"><img src="media/cyclone-air-anim-light.webp" alt="Air spinning inside one cyclone"></picture></a> | <a href="media/openings-before-after-light.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="media/openings-before-after-anim-dark.webp"><img src="media/openings-before-after-anim-light.webp" alt="Air through the front with small and larger openings"></picture></a> |

The scale shows the speed. The air is shown 40 times slower than real. Click a clip for the full video.

| 3 kg push on the nozzle | Mouth fully blocked |
|---|---|
| <a href="media/body-bending-light.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="media/body-bending-anim-dark.webp"><img src="media/body-bending-anim-light.webp" alt="The body bending under a push"></picture></a> | <a href="media/bin-squeezed-light.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="media/bin-squeezed-anim-dark.webp"><img src="media/bin-squeezed-anim-light.webp" alt="The clear bin pulled inward by the vacuum"></picture></a> |

The scale shows the stress. The bend is drawn 10 times larger for the body and 100 times larger for the bin.

### The numbers, and why they matter

| Result | Number | Why it matters |
|---|---|---|
| Suction wasted in the front | 1920 Pa before, 1680 Pa now | What the machine wastes inside cannot lift dirt from the desk |
| Air flow | 14.2 m³/h before, 14.5 m³/h now | More air at the same blower power. The gain is small, but it costs nothing |
| Top air speed in a cyclone | over 25 m/s | Faster spin pushes dust harder to the wall |
| Dust size where half is caught | about 2.5 µm, the formula said 0.7 | Dust caught here does not clog the filter |
| Nozzle tip under a 3 kg push | moves 1.7 mm | If parts bend too much, the seals open and suction is lost |
| Highest stress in the body | 9.7 MPa | Printed PETG often breaks somewhere above 25 MPa. That is a general figure |
| Clear bin with the mouth blocked | moves 0.09 mm | Shows the bin can take the full pull of the blower |

- The small cyclones waste about half the suction the first formula predicted.
- The front of the machine wasted more than expected, mostly at the swirl cap.
- I made the two openings of the swirl cap larger and solved it again. The front now wastes about 12 % less, and the air in the bin spins just as fast.
- Dust of 4 thousandths of a millimetre and larger stays in the cyclone. The finest dust needs the filter.

More pictures, tables and limits are in the [simulation report](docs/simulation-report.md).

## Software used

| Software | Used for |
|---|---|
| Creo Parametric | 3D model |
| MATLAB | Sizes, blower and battery |
| Gmsh | Mesh for the simulations |
| Ansys Fluent | Airflow and dust |
| Ansys Mechanical APDL | Strength |
| ParaView and Blender | Pictures and videos of the results |
| KiCad | Wiring |

## Files

Start with [Getting Started](Getting%20Started.md).

| Folder | What is inside |
|---|---|
| `cad/step` | Every part and the full assembly |
| `cad/stl` | Print files in millimetres |
| `docs` | Build and test guide, simulation report, design study, shopping list |
| `simulation` | Result tables |
| `media` | Pictures, simulation videos and the wiring diagram |

## Safety

Lithium cells can catch fire. Use genuine cells, a protection board, a fuse and a 12.6 V lithium charger. Do not vacuum liquids, hot ash, metal dust or hazardous dust. You build and use it at your own risk.

## Known limits

- Printed cyclones will be rougher than the smooth ones in the simulation.
- The handle is 44.6 mm thick, which is large for small hands.
- The trigger switch has no printed holder yet.
- The blower is not quiet. Its maker states 70 to 73 dB(A).

## Licence and credit

[CERN-OHL-P-2.0](LICENSE.txt). You may use, change and sell it if you keep the [notices](NOTICE.md).

The look was inspired by Dyson. This project is not made, approved or supported by Dyson. No patent search has been done.

Designed by [Alen Mammen Varghese](https://varghese-alen.github.io).
