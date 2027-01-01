# BMW M4 GT3: what works, what doesn't

- The front fenders are separate islands. `[sides.*].louver` points at them (offset 15 px along the car, 77 px in height); stripes at the default height pass below them.
- The mirror hides the upper door up to x ~970 when seen from above.
- The spec layers of this template are named `metal/BG` and `rough/BG` instead of `Base Paint`; the engine knows both.
