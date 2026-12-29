# Take-apart version

The blue mouse (top rolled by 10°) split into a hollow shell, a screwed floor, 18 separate buttons and a wheel unit. Every button has L-shaped hooks that catch the shell from the inside, so it cannot come out.

![Exploded view](images/03-razobrano.png)
![Assembled](images/01-sobrano.png)
![Hooks seen from below](images/04-zacepy-snizu.png)
![Section through button 5](images/09-razrez-knopka-5.png)
![Section through the wheel](images/12-razrez-koleso.png)

## Files

- `print/`: one STL per part in its printing position, plus three ready plates (`stol-1`, `stol-2`, `stol-3`).
- `print/proba-odna-knopka.stl`: a small test, one button and a piece of the shell. **Print this first.**
- `model/`: the 3D Builds project. The parts in it are meshes, not parametric shapes.

## Planned hardware

| Part | Model | Size source |
|---|---|---|
| 19 switches | Kailh GM 8.0, 3 pins, in hot-swap sockets | Kailh drawing CMI126601D03 |
| Controller | Waveshare Core2350B, 25.4 × 25.4 mm | Waveshare drawing |
| USB-C board | Waveshare adapter with ribbon cable | **guess, 18 × 18 mm** |
| Wheel | 25 mm, for Logitech G PRO X SUPERLIGHT | diameter only, **axle guessed from a photo** |
| Encoder | Kailh, 11 mm high | height only, **the rest is a guess** |

Screws (approximate lengths, countersunk): 5 × M2.5×10, 2 × M2.5×8, 3 × M2.

## Assembly

1. Put buttons 3 to 6, the two front ones and the two edge ones into the main buttons from below.
2. Put the other eight buttons into the shell from the inside.
3. Set each main button from above: tongue under the shell first, then snap the front and the side.
4. Fix the wheel unit, the USB holder and the boards to the floor.
5. Close the floor and screw it on.

## Known limits

- Switches do not fit yet under both front buttons (about 1 mm of travel is missing) and under the button on the rim of the thumb shelf (about 0.4 mm).
- There are no switch mounts yet, except at the wheel. Without switches the small buttons can fall inwards.
- Buttons 3 to 6, the front ones and the edge ones ride on the main buttons, so their switches have to be fixed to the main buttons.
- The USB holder and the wheel unit use guessed sizes. Do not print them before measuring the real parts.
- Some edges are thinner than 1 mm. Strength, snap hooks and real printing have not been checked. Have someone who knows 3D printing look at the files first.
