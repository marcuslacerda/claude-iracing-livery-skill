# Audi R8 LMS GT3 EVO II: panel map (car_id 176, CarPath `audir8lmsevo2gt3`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 1 | Door, left (`side_l`) | 656,1650 – 1183,1958 | ✅ | upright |
| 6 | Door, right (`side_r`) | 665,651 – 1183,949 | ✅ | upside down, mirror of the left (y' = 2608 - y) |
| 4 | Sill and rear quarter, left (`quarter_l`) | 666,1531 – 1770,2026 | ✅ | aligned with the door, no offset |
| 5 | Sill and rear quarter, right (`quarter_r`) | 666,583 – 1770,1076 | ✅ | mirror of the left |
| 2 | Hood with the front fenders (`hood`) | 15,868 – 556,1740 | ✅ | nose = small x, car left = large y; car length = x + 105 to 120, at the wheel arch height = y + 65 |
| 10 | Front bumper, left and middle (`bumper_front_l`) | 325,292 – 980,464 | ✅ | upright from the front, centreline x = 501 |
| 14 | Front bumper, right (`bumper_front_r`) | 21,294 – 371,440 | ✅ | car right = small x |
| 19 | Front bumper, middle (`bumper_front_mid`) | 323,367 – 678,453 | ✅ |  |
| 25 | Corner ahead of the front wheel, left (`front_corner_l`) | 531,115 – 690,238 | ✅ | upright |
| 26 | Corner ahead of the front wheel, right (`front_corner_r`) | 14,115 – 172,238 | ✅ | rotate 0 too |
| 15 | Splitter (`splitter`) | 21,454 – 981,535 | ✅ | takes paint, upright from the front |
| 22 | Splitter, front edge (`splitter_edge`) | 17,545 – 1054,570 | ✅ | takes paint |
| 17 | Windshield banner (`banner`) | 700,1081 – 756,1527 | ✅ | reads from the front with rotate -90 |
| 3 | Roof with A-pillars (`roof`) | 589,963 – 1225,1637 | ✅ | visible x ~756-1230 |
| 8 | Engine cover frame and deck lid (`engine_cover`) | 1237,1086 – 1750,1523 | ✅ | reads from behind with rotate 90, car left = large y |
| 13 | Rear lip (`rear_lip`) | 1736,1074 – 1860,1534 | ✅ | reads from behind with rotate 90, car left = large y |
| 21 | Panel between the tail lights (`rear_panel`) | 1859,1087 – 1928,1521 | ✅ | reads from behind with rotate 90, car left = large y |
| 12 | Frame above the exhausts (`exhaust_frame`) | 1937,954 – 2032,1653 | ✅ | reads from behind with rotate 90, car left = large y |
| 11 | Rear bumper (`bumper_rear`) | 1120,454 – 1833,557 | ✅ | upright from behind, car left = small x; only y ~508-531 is visible |
| 9 | Rear wing, top face (`wing`) | 1334,24 – 2017,205 | ✅ | rotate 0 from behind, car left = small x, trailing edge y = 205 |
| 7 | Rear wing, underside (`wing_under`) | 1327,212 – 2025,415 | ✅ | rotate 0 from behind, trailing edge y = 210 |
| 31 | Wing endplate, outer left (`endplate_l`) | 1006,363 – 1158,439 | ✅ | rotate 0, front = small x |
| 29 | Wing endplate, outer right (`endplate_r`) | 1159,270 – 1310,346 | ✅ | rotate 0, front = large x |
| 32 | Wing endplate, inner (`endplate_in_a`) | 1159,363 – 1311,439 | ✅ |  |
| 30 | Wing endplate, inner (`endplate_in_b`) | 1006,271 – 1158,346 | ✅ |  |
| 1 | Corner behind the rear wheel, left (`corner_l`) | 1651,1766 – 1805,1971 | ✅ | aligned with the side, height = y + 15 to 30 |
| 28 | Corner behind the rear wheel, right (`corner_r`) | 1659,646 – 1786,833 | ✅ | mirror of the left |
| 16, 18, 20, 23, 24, 27, 33, 34, 35, 36, 37, 38, 39, 40 | Not located | see islands.json | ⚠️ | |

Diffuser, wing mounts, hood scoop, headlights and tail lights showed no test paint.
