# Porsche 911 GT3 R (992): what works, what doesn't

- The front fenders are separate islands. `[sides.*].louver` points at them, so `side_polyline` stripes run from the door onto the fender (offset 57 px along the car, 38 px in height).
- The door handle is at x 1200-1290, y ~1750 (left side): keep text below it.
- From chase-camera height only the underside and the trailing edge of the wing are visible, not the top face.
- Seen from behind, the wing faces are very flat: text there reads better stretched about 1.5-1.9x in height.
- The mirror hides part of the upper front door in a side view (around x 890-1030, y ~1700).
