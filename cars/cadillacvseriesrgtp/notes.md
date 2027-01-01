# Cadillac V-Series.R GTP: what works, what doesn't

- No `wing_centre` zone: the fin splits the wing in the middle, so use `wing_ends` (starters skip the wing wordmark).
- The front fender is scaled (1.1x) against the flank, so stripes do not carry over by a plain shift; `side_polyline` stops at the flank.
- The right flank is not a free mirror of the left: the shoulder falls away towards the front, so tall art near the front edge disappears over it.
- Wing and endplates are carbon in the template but take paint.
