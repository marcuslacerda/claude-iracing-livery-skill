# McLaren 720S GT3 EVO: what works, what doesn't

- The front fenders are separate islands. `[sides.*].louver` points at them, so `side_polyline` stripes run from the door onto the fender (offset 46 px along the car, 62 px in height).
- An LED panel sits on the door at x 1305-1385, y 1762-1824 (left): end door art ahead of it.
- From the front three-quarter view the panel behind the wheel hides the door up to x ~850.
- Art inside the hood opening was not visible from normal camera angles.
- The rear bumper has folds: keep text on the upper part below y ~73.
- The carbon the template's `Car Mandatory` layer shows on the doors does not appear in the sim.
