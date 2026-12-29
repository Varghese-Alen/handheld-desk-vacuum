# DV-1 Desk Vacuum: Build and Test Guide

Stage 1 prototype, 23 December 2026

> **You would be building the first one.** DV-1 is designed and checked in simulation. Build one part at a time and test each step.

![Parts of DV-1](../media/parts-labelled-light.webp)

## 1. Safety first

- Lithium cells can catch fire. Use genuine cells, a protection board (BMS) and a fuse. Have a battery shop spot-weld the pack. Never solder on a cell.
- Charge only with a **12.6 V lithium charger**. A plain 12 V adapter is not a charger. Do not leave it alone while charging.
- Never vacuum liquids, hot ash, metal grinding dust, or fine hazardous dust.
- Do not use it on open or powered circuit boards. Moving dust makes static.
- If the mouth is blocked or the sound changes, let go of the trigger. The blower needs moving air to stay cool.
- Someone with electrical experience should check the wiring before the first power-up.

## 2. Measure before you print

Buy these first. If a size is different, change the 3D model before printing.

| Part | Size used in the design (mm) |
|---|---|
| Blower body | 65.8 across, 37.5 long |
| Blower air inlet | 20.8 across |
| Blower outlet pipe | 17 outside, 22.4 from the centre line |
| Blower screw holes | 3 holes of 2 mm on a 56.8 circle |
| Battery pack, 3 cells | 39.9 across or less, 66 long or less |
| Protection board | 18 x 60 x 3 or less |
| Charging socket | 8 mm hole, 15 mm or less behind the panel |
| O-rings | 70 x 2 |

The blower screw holes are drawn at 45, 165 and 285 degrees. This angle is a guess. Turn the blower so its outlet points down into the handle, mark the holes, and drill them.

## 3. Print

Planned printer: Bambu Lab P1S, 0.4 mm nozzle, 0.2 mm layers. All parts fit.

| Part | Material | How to place it | Supports |
|---|---|---|---|
| P01 Nozzle | PETG | Standing on the round tube | Yes, under the collar |
| P02 Swirl cap | PETG | Closed end down | No |
| P03 Clear bin | Clear PETG | Front face down | No |
| P04 Cyclone core | PETG, 0.16 mm | Flat rear flange down | Yes, on the outside. **Never inside the cyclones** |
| P05 Outlet plate | PETG | Flat plate down, tubes up | Yes, under the plate edge |
| P06F Filter frame | PETG | Side with the two bars down | No |
| P07 Blower seal | TPU 95A | Flat | No |
| P08 Front ring | PETG | Flat | No |
| P09L, P09R Body halves | PETG, 4 walls | Split face down | Yes, in the barrel |
| P10 Rear cap | PETG | Outside face down | No |
| P11 Base cap | PETG | Outside face down | No |
| P12 Trigger | PETG | On its side | Yes |

- Print P03 and a spare O-ring joint first. The seal is the most important fit.
- Look through each cyclone. All nine must be open and smooth. Remove every string.
- P06, the filter: print the frame (P06F) and glue pleated filter media into it. Seal the paper all the way round. Folds are 13 mm deep and 3.4 mm apart. A cut-down vacuum cleaner filter also works if the area is close to 0.024 m².

## 4. Put it together

1. Push the nozzle into the front of the bin from outside.
2. Push the swirl cap on the nozzle tube from inside the bin. Fix it with two M2 x 6 screws.
3. Put two O-rings in the grooves of the cyclone core. Use a little silicone grease.
4. Screw the outlet plate on the back of the core with three M2.5 x 8 screws. Each tube goes into the middle of a cyclone. Seal the edge with a thin line of silicone.
5. Put the third O-ring on the outlet plate.
6. Put the blower seal on the blower's inlet side.
7. Lay the blower and seal in the left body half, outlet pointing down into the handle. Fix it with the M2 screws.
8. Put in the battery pack with the protection board beside it, the driver board behind the blower, and the microswitch behind the trigger.
9. Wire it as in part 5. Test it on the bench before closing.
10. Put a line of silicone on the split face in front of the blower. Air leaks here steal suction.
11. Close the right half. Fix it with two M3 x 16 screws from the right side.
12. Slide on the front ring, rear cap and base cap. Fix the caps with M2.5 x 6 screws.
13. Slide the filter in from the front. Its back edge rests on a 1 mm foam ring.
14. Push the cyclone part into the body and turn it until it stops.
15. Push the bin on and turn it until it stops.

> The microswitch has no printed holder yet. Fix it with epoxy after you find the right position. A holder should be added after the first fit check.

## 5. Wiring

![Wiring diagram](../media/wiring-light.svg)

| From | To |
|---|---|
| Battery pack B+ | 10 A fuse close to the pack, then protection board B+ |
| Battery pack B-, B1, B2 | Protection board, same names |
| Protection board P+ | Driver board + |
| Protection board P- | Driver board - |
| Charging socket + and - | Protection board P+ and P- |
| Microswitch | On/off or speed input of the driver |

- Check the driver's own drawing. The names differ between versions.
- The switch must control the driver's signal input. It must not carry the motor current.
- Do not run the vacuum while it is charging.

## 6. Test, in this order

Stop if a test fails. Change one thing at a time.

| Test | What to do | Pass |
|---|---|---|
| 1. Battery | Charge the pack alone, then measure each cell | All cells within 0.05 V, 4.20 V or less |
| 2. Blower alone | Run on the bench 1 minute | Current 5 A or less, no smell, no scraping |
| 3. Leaks | Close the mouth with a finger for 2 seconds, listen at each joint | No hiss |
| 4. Suction | Water-filled U-tube on the mouth, 2 seconds | 5 kPa (51 cm of water) or more |
| 5. Air speed | Small wind meter or bag-filling time | 11 m³/h or more (a 10 litre bag in 3.2 s or less) |
| 6. Pick-up | 5 g each of sand, rice, crumbs, paper bits on a desk | 95 % by weight in 3 passes |
| 7. Separation | 20 g of baking soda (it does not burn). Weigh the filter before and after | 5 % or less reaches the filter |
| 8. Heat | Run 10 minutes, mouth open | Handle and blower below 60 °C |
| 9. Run time | Full battery until it stops | 20 minutes or more |
| 10. Noise | Phone sound meter, 1 m away | Write it down. Expect about 70 dB(A) or more |

These limits are our own targets, not an official standard. Wear a dust mask for test 7.

### Results

| Date | Test | Result | Pass? | What to change |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

## 7. Use and care

- Hold the nozzle down at about 40 degrees, so the slanted mouth sits flat.
- Empty the bin before dust reaches the slotted ring. Twist the bin, pull it off, and tip it out. The small dust ring empties at the same time.
- Clean the filter once a month: twist off the cyclone part and tap the filter outside.
- Wash only the bin, nozzle and cyclone core. Let them dry for a full day.
