# Handheld Desk Vacuum

A small cordless vacuum for crumbs, dust and eraser bits on a desk. Most parts are 3D printed. The blower, cells and boards are ones you can buy.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/hero-dark.webp">
  <img src="media/hero-light.webp" alt="Desk vacuum with a black nozzle, clear bin, plum cyclones and almond body">
</picture>

**Status: digital prototype.** The design is checked by simulation. Nobody has built it yet, so every number below is calculated.

## What this project shows

- **Product design:** a shape that follows the air path and keeps the engineering visible.
- **Airflow simulation:** the nozzle, bin and cyclone solved in Ansys Fluent, with dust grains followed through the air.
- **Strength simulation:** the body and the clear bin solved in Ansys Mechanical APDL on two meshes each.
- **Honest iteration:** the first formulas were compared with the simulation, and one part was redesigned.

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
| [![Air spinning inside one cyclone](media/cyclone-air-anim.webp)](media/cyclone-air.mp4) | [![Air through the front with small and larger openings](media/openings-before-after-anim.webp)](media/openings-before-after.mp4) |

Bright means fast. The air is shown 40 times slower than real. Click a clip for the full video.

| 3 kg push on the nozzle | Mouth fully blocked |
|---|---|
| [![The body bending under a push](media/body-bending-anim.webp)](media/body-bending.mp4) | [![The clear bin pulled inward by the vacuum](media/bin-squeezed-anim.webp)](media/bin-squeezed.mp4) |

Bright areas carry the most load. The bend is drawn 10 times larger for the body and 100 times larger for the bin.

- The small cyclones waste about half the suction the first formula predicted.
- The front of the machine wasted more than expected, mostly at the swirl cap.
- I made the two openings of the swirl cap larger and solved it again. The front now wastes about 12 % less, and the air in the bin spins just as fast.
- Dust of 4 thousandths of a millimetre and larger stays in the cyclone. The finest dust needs the filter.

More pictures, tables and limits are in the [simulation report](docs/simulation-report.md).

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

Designed by [Alen Mammen Varghese](https://varghese-alen.github.io). Read the story on [my site](https://varghese-alen.github.io/#/project/handheld-desk-vacuum).
