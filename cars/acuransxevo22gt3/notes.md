# Acura NSX GT3 EVO 22: what works, what doesn't

- Door and rear quarter are two islands without an offset. `[sides.*].louver` points at the quarter, so `side_polyline` stripes continue on it.
- The front fenders belong to the hood island; side art does not carry over onto them.
- iRacing prints small marks (an "E" and a triangle) next to the windshield on the hood, around x 489-505, y 1049-1063 and mirrored: keep the spec map flat there.
