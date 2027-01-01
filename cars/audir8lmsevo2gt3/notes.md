# Audi R8 LMS GT3 EVO II: what works, what doesn't

- Door and rear quarter are two islands without an offset. `[sides.*].louver` points at the quarter, so `side_polyline` stripes continue on it.
- The front fenders belong to the hood island; side art does not carry over onto them.
- No wordmark on the rear bumper: only y ~508-531 is visible and larger text is cut off. Use `deck_lid`.
