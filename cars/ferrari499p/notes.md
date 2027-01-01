# Ferrari 499P: what works, what doesn't

- Two rear wings: `wing_centre` lies on the lower one, `wing_left` and `wing_right` on the upper one, where mounts and fin leave only ~95 px between them.
- The front fenders are separate islands. `[sides.*].louver` points at them (offset 137 px along the car, 127 px in height).
- No zone on the rear deck: its trailing edge hides everything but a small strip beside the fin.
- On the right side of the fin the edge of the roof scoop hides art ahead of x ~1605.
- The template's windshield banner is part of the `Car Decal` layer. Its base spec layers are called `Body`.
