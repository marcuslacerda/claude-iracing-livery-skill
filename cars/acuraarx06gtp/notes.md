# Acura ARX-06 GTP: what works, what doesn't

- No `wing_centre` zone: the fin splits the wing in the middle, so use `wing_ends` (starters skip the wing wordmark).
- The rear fenders are separate islands next to the flank. `[sides.*].louver` points at them (25 px along the car, 13 px in height); stripes at the default height pass below them.
- The flank is drawn a little flatter than it is on the car (about 0.8x in height), the islands around it are not.
- On the rear deck stay between y 1350 and 1490: the fender hides what is further out, and art bends upwards towards the fin.
- Wing, endplates and canards are carbon in the template but take paint.
