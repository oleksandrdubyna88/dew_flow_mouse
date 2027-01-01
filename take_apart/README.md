# Take-apart version

The final blue form split into a hollow shell, a nose piece, a screwed floor, two rigid main buttons, a wheel unit and 16 small buttons. The small buttons are printed from TPU 95A in three pieces, each group on one shared skirt.

**Not printed yet.** All forces and clearances below are calculated. Print the small tests first.

![Assembled](images/assembled.png)
![Exploded view](images/exploded.png)
![The ten-button TPU piece](images/tpu_top_set.png)
![Inside, floor removed](images/inside.png)
![Section through the thumb edge button, pressed from above and from the side](images/section_thumb_edge.png)

## How it works

- **Main buttons:** only the middle belt moves. Each plate sits on thin leaves fixed with an M2 screw under the belt behind it, so the small buttons around it are not meant to move with it.
- **Small buttons:** the skirt is wider than the window, so a button cannot come out. Each has a hole for a piece of 1.75 mm PLA filament that pushes the switch. Trim the filament to set the travel.
- **Three edge buttons** have two switches each, for a press from above and from the side.
- **Switches:** 22 Kailh GM 8.0, 3 pins, in plug-in sockets.
- **Screws:** M2, 3 to 6 mm, in heat-set inserts (3.0 mm holes).

## Files

- `tests/`: small test prints. `holes` (insert and socket sizes), `thumb_set_tpu` (one TPU set), `main_button` (one main button with pieces of shell, nose and floor).
- `print/`: one STL per part, in its printing position.
- `model/`: the 3D Builds project. The parts are meshes, not parametric shapes.
- `ASSEMBLY_RU.txt`: assembly order, filament lengths, switch positions and screws, in Russian. Its print plates (`stol-*`) are not in this repository.

## Calculated click force, main buttons

Assumes a click at 0.45 mm of plunger travel. Distance is measured back from the first point at the nose.

| Distance | Force |
|---|---|
| 3 mm | 61-65 gf |
| 9 mm | 76-81 gf |
| 15 mm | 101-108 gf |
| 18 mm | 122-137 gf |
| 21 mm | 155-159 gf in the middle; 175-422 gf at the edges, one edge does not click |

## Known limits

- The edge button on the index finger side clicks from the side at 6 of 9 points, the front one on that side at 7 of 9.
- Gaps beside the three edge buttons are about 1 to 2.5 mm (including the original groove), because those buttons move sideways. The skirt shows in places.
- A hard press (250 gf) on the index main button touches the skirt of its neighbour.
- The stops against hard presses use an assumed switch travel; the maker's total travel was not found.
- **Do not print the floor yet.** The seat and opening for the PMW3389 sensor are provisional, and so is the USB-C holder. Wheel axle and encoder sizes are guesses.
- Use PETG for the main buttons of a finished mouse. PLA leaves may creep.
- Hole sizes will change after the hole test. Strength and fatigue have not been checked. Have someone who knows 3D printing look at the files first.
