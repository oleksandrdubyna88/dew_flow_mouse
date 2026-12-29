# dew_flow_mouse

Outer form of a right-handed computer mouse with 18 buttons, a wheel, finger shelves and a palm rest. There are no electronics or internals yet: this is a dummy for checking how the hand sits.

There are two versions. **Grey** is the main one. **Blue** is the same mouse with the top rolled by 10°.

![Both versions](images/compare.png)
![Thumb side, blue version](images/view.png)
![Top view, blue version](images/top.png)

## Size

| | |
|---|---|
| Overall, grey | 113.3 × 176.5 × 55.0 mm |
| Overall, blue | 113.3 × 176.5 × 56.8 mm |
| Thumb shelf | 17.7 mm above the table, with a hollow down to about 14.3 mm |
| Ring finger shelf | 11 mm |
| Little finger shelf | 3 mm |
| Bottom edge | 3.5 mm rounding |

The outline on the underside marks where a PMW3389 sensor module should go. The outline on the nose marks the USB socket. Both are shallow grooves only, there are no openings.

## Files

- `print/myshka.stl`: grey version, one closed body, in millimetres, flat side down.
- `print/myshka-naklon-10.stl`: blue version, same format.
- `model/`: the editable design of the grey version (3D Builds project, `*.part.txt` and `main.asm.txt`).
- `images/`: renders.
- [`take_apart/`](take_apart/README.md): the blue version split into separate parts, with hooks on every button.

## Printing

Fits a Prusa CORE One+ bed (250 × 220 mm). Trial slices without supports, on a generic profile, gave about 136 g and 11 h 40 min for each. The slicer warns about long bridging extrusions on both; the cause has not been found.

## Status

Early prototype. This version has not been test printed, and strength, thin walls and wheel clearance have not been checked. In these one-piece versions the buttons are shapes only and do not move. Have someone who knows 3D printing look at the model before relying on it.
