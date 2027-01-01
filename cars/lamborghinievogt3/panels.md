# Lamborghini Huracán GT3 EVO: panel map (car_id 133, CarPath `lamborghinievogt3`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 1 | Left side: door, sill, rear quarter (`side_l`) | 710,1692 – 1650,2043 | ✅ | upright |
| 1 | Right side (`side_r`) | 710,714 – 1650,1068 | ✅ | upside down, mirror of the left (y' = 2760 - y) |
| 11 | Front fender, left (`fender_l`) | 217,1545 – 709,1896 | ✅ | car length = x + 23, height = y + 39 |
| 10 | Front fender, right (`fender_r`) | 217,864 – 709,1216 | ✅ | mirror of the left |
| 22 | Corner behind the rear wheel, left (`corner_l`) | 1604,1704 – 1748,1995 | ✅ | aligned with the side |
| 23 | Corner behind the rear wheel, right (`corner_r`) | 1604,766 – 1748,1058 | ✅ | aligned with the side |
| 8 | Rear shoulder, left (`shoulder_l`) | 1298,1540 – 1752,1694 | ✅ | car length ~ x - 55, height ~ y + 6 |
| 9 | Rear shoulder, right (`shoulder_r`) | 1298,1067 – 1751,1220 | ✅ | mirror of the left |
| 28 | Side air intake, left (`intake_l`) | 1131,1636 – 1411,1753 | ✅ | aligned with the side |
| 27 | Side air intake, right (`intake_r`) | 1114,1007 – 1411,1124 | ✅ | aligned with the side |
| 7 | Nose and front wheel arches (`nose`) | 121,983 – 454,1777 | ✅ | car length ~ x + 40 |
| 4 | Hood (`hood`) | 197,1099 – 547,1661 | ✅ | reads from the front with rotate -90; car length = x + 25 to 40 |
| 14 | Front bumper (`bumper_front`) | 12,1478 – 173,1888 | ✅ | reads from the front with rotate -90, higher = larger x; height ~ 2046 - x |
| 13 | Windshield banner (`banner`) | 775,1134 – 848,1628 | ✅ |  |
| 1 | Roof (`roof`) | 851,1106 – 1323,1647 | ✅ | reads from the front with rotate -90; visible x ~875-1270 |
| 12 | Roof hatch (`roof_hatch`) | 1018,1397 – 1231,1579 | ✅ | on the car's left |
| 3 | Engine cover (`engine_cover`) | 1270,1193 – 1774,1568 | ✅ | reads from behind with rotate 90, car left = large y |
| 1 | Rear edge (`rear_edge`) | 1727,1083 – 1879,1677 | ✅ | car length ~ x - 55 |
| 1 | Panel between the tail lights (`rear_panel`) | 1880,1073 – 1952,1697 | ✅ | reads from behind with rotate 90, car left = large y; free x 1884-1950, y 1240-1530 |
| 6 | Rear bumper, upper part (`bumper_rear`) | 711,25 – 1524,159 | ✅ | upright from behind, centreline x = 1117, car left = small x |
| 5 | Rear bumper, lower part (`bumper_rear_low`) | 739,247 – 1495,379 | ✅ | as above |
| 2 | Rear wing, both faces (`wing`) | 12,13 – 682,252 | ✅ | rotate 180 on both faces, car right = small x; the underside is visible at y ~170-256 |
| 42 | Wing endplate, outer left (`endplate_l`) | 541,332 – 678,385 | ✅ | rotate 0, front = small x |
| 40 | Wing endplate, outer right (`endplate_r`) | 395,335 – 532,388 | ✅ | rotate 0, front = large x |
| 41 | Wing endplate, inner (`endplate_in_a`) | 541,270 – 679,323 | ✅ | side not certain |
| 43 | Wing endplate, inner (`endplate_in_b`) | 395,273 – 531,326 | ✅ | side not certain |
| 15, 16, 17, 18, 19, 20, 21, 24, 25, 26, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39 | Not located | see islands.json | ⚠️ | |

Splitter, diffuser, dive planes and wing mounts showed no test paint.
