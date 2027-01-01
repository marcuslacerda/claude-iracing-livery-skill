# Ford Mustang GT3: what works, what doesn't

- The front fenders are separate islands. `[sides.*].louver` points at them, so `side_polyline` stripes run from the door onto the fender (offset 323 px along the car, 72 px in height).
- The front fender and the panel behind the wheel hide everything on the side island ahead of x ~830: no stickers there.
- No wordmark on the rear bumper: the deck lid hides its middle up to x ~1899. Use `deck_drop`.
- Splitter, sills, wing and rear apron are carbon in the template but take paint.
