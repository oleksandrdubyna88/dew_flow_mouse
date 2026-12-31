# dew_flow_mouse

Outer form of a right-handed computer mouse with 18 buttons, a wheel, finger shelves and a palm rest. There are no electronics or internals yet: this is a dummy for checking how the hand sits.

**Blue** is the current version: the top is rolled by 10° and the shape was adjusted after holding a print. **Grey** is the older version without the roll. It is kept for reference and no longer changes.

![Thumb side, blue version](images/view.png)
![Nose end of the ring finger hollow, blue version](images/ring_side.png)
![From above, blue version, just before the last smoothing](images/top.png)

## Size

| | |
|---|---|
| Overall, grey | 113.3 × 176.5 × 55.0 mm |
| Overall, blue | 113.3 × 176.6 × 56.8 mm |
| Thumb shelf | 17.7 mm above the table, with a hollow down to about 14.3 mm |
| Ring finger shelf | 11 mm, on blue with a hollow 2.2 mm deep |
| Little finger shelf | 3 mm |
| Bottom edge | 3.5 mm rounding |

The outline on the underside marks where a PMW3389 sensor module should go. The outline on the nose marks the USB socket. Both are shallow grooves only, there are no openings.

## What changed on blue

- The highest point moved 5 mm to the rear, same height.
- One smooth blend runs round the back of the body, in place of the large ramp.
- The palm base has a new outline: up to 12.8 mm wider at the thumb side, up to 5.2 mm narrower at the little finger side.
- The thumb hollow starts right at the groove of the edge button and goes 1 mm deeper into the side wall.
- The three buttons above the thumb are all 16 × 6.45 mm. The thumb edge button is 1 mm wider.
- The ring finger shelf has a hollow, one continuous curve up to the seam.
- The bulge above the little finger is 1 mm higher and 1 mm further out.
- The nose edge of the ring finger hollow is one smooth curve with a 3 mm rounding that fades out towards the seam.
- Folds under the thumb and above the little finger are smoothed. Two ridges behind the thumb buttons are now one shoulder.
- Two thin hidden slits at the rear end of the seam are closed.

## Files

- `print/myshka.stl`: grey version, one closed body, in millimetres, flat side down.
- `print/myshka-naklon-10.stl`: blue version, same format.
- `model/`: the editable design of the grey version (3D Builds project, `*.part.txt` and `main.asm.txt`).
- `images/`: renders.
- [`take_apart/`](take_apart/README.md): the blue version split into separate parts, with hooks on every button. It still has the previous outer form; a rebuild on the new form is in progress.

## Printing

Fits a Prusa CORE One+ bed (250 × 220 mm). Trial slices without supports, on a generic profile, gave about 137 g and 11 h 42 min for blue, 136 g and 11 h 40 min for grey. The slicer warned about long bridging extrusions on earlier versions; the cause has not been found.

## Status

Early prototype. The current blue form has been printed as one piece and fits the hand; the outer form is now final. Known marks: a small pit at the lower rear end of the thumb-side seam, a faint line on the rear slope, slight unevenness beside the thumb edge button, small nicks at the rear corner of the little finger side seam, faint scratches on the ring hollow wall near the nose, and a slightly jagged edge on the thumb texture. The long outer edge of the ring finger shelf is still nearly sharp towards the nose. Strength, thin walls and wheel clearance have not been checked. In these one-piece versions the buttons are shapes only and do not move. Have someone who knows 3D printing look at the model before relying on it.
