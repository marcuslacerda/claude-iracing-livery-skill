# Aston Martin Vantage GT3 EVO: what works, what doesn't

- The wing lies across the template: art needs rotate -90 on both faces. The right endplate is upright, the left one is not.
- The front fenders are separate islands. `[sides.*].louver` points at them (offset 70 px along the car, 60 px in height); stripes at the default height pass below them.
- Side art is stretched about 1.15x in height on the template compared with the car.
- The spec layers of this template are named `Roughness/Paint` and `Clearcoat/Clearcoat` instead of `Base Paint`; the engine knows both.
