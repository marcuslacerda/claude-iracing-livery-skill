# Ferrari 296 GT3: what works, what doesn't

- The start number sits on the rear flank (x 1338-1425), not on the door; there is none at the back.
- Side and rear quarter are two islands without an offset. `[sides.*].louver` points at the quarter, so `side_polyline` stripes continue on it.
- The wing endplates are small: `min_island_area` is 4000 here so that they get a number.
- The template's number boards are part of the `Car decal` layer.
