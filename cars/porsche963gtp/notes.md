# Porsche 963 GTP: what works, what doesn't

- No `wing_centre` zone: the fin splits the wing in the middle, so use `wing_ends` (starters skip the wing wordmark).
- A wordmark fits better on the fin than on the flank, which has a round opening on the left side.
- The right fin is not a mirrored copy of the left one but drawn on its side, hence rotate -90.
- The panel behind the front wheel is a separate island. `[sides.*].louver` points at it (offset 366 px along the car, 320 px in height).
- The heat shields at the exhaust stay bare metal. From low behind, the flap hides the lowest few px of wing art.
