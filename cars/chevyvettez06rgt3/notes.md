# Chevrolet Corvette Z06 GT3.R: what works, what doesn't

- The rear quarter is drawn 237 px too far back. `[sides.*].louver` points at it, so `side_polyline` stripes continue on it. A nose-to-tail fade shows a step at that seam unless the shift is added.
- The front fender has its own offset (89 px along the car); side art needs a second pass for it.
- On the left the rear edge of the door is easy to hit: end text at x ~1210.
- Offsets were measured on the right side and mirrored; the left side matched in the sim.
