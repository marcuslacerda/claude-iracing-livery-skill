# BMW M4 GT3: panel map (car_id 132, CarPath `bmwm4gt3`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 2 | Whole left side with rear quarter (`side_l`) | 679,1498 – 1907,2012 | ✅ | upright |
| 1 | Whole right side (`side_r`) | 751,600 – 1917,1122 | ✅ | upside down, mirror of the left (y' = 2620 - y) |
| 1 | Front fender, left (`fender_l`) | 313,1572 – 840,1720 | ✅ | car length = x + 15, height = y + 77 |
| 13 | Front fender, right (`fender_r`) | 319,909 – 831,1042 | ✅ | mirror of the left |
| 22 | Strip behind the front wheel, left (`wheel_panel_l`) | 508,1722 – 666,1882 | ✅ | car length = x + 116, height = y + 58 |
| 21 | Strip behind the front wheel, right (`wheel_panel_r`) | 500,714 – 659,875 | ✅ | mirror of the left |
| 1 | Corner behind the rear wheel, left (`corner_l`) | 1693,1718 – 1961,2025 | ✅ | car length = x + 22, height = y |
| 11 | Corner behind the rear wheel, right (`corner_r`) | 1704,606 – 1954,894 | ✅ | mirror of the left |
| 3 | Hood (`hood`) | 246,1012 – 796,1608 | ✅ | nose = small x, car left = large y |
| 7 | Hood scoop (`hood_scoop_a`) | 619,14 – 959,306 | ✅ |  |
| 6 | Hood scoop (`hood_scoop_b`) | 1017,303 – 1358,596 | ✅ |  |
| 5 | Front bumper (`bumper_front`) | 14,861 – 248,1758 | ✅ | reads from the front with rotate -90, higher = larger x |
| 9 | Windshield banner (`banner`) | 896,1091 – 1002,1529 | ✅ | reads from the front with rotate -90 |
| 4 | Roof (`roof`) | 1003,1109 – 1523,1511 | ✅ | reads from the front with rotate -90 |
| 8 | Deck lid (`deck_lid`) | 1510,1090 – 1700,1531 | ✅ | reads from behind with rotate 90, car left = large y |
| 19 | Rear edge (`rear_edge`) | 1710,1086 – 1784,1534 | ✅ | reads from behind with rotate 90, car left = large y; camera at y ~1262, badge at y 1310 |
| 14 | Tailgate, plate panel (`tailgate`) | 1795,1103 – 1889,1516 | ✅ | reads from behind with rotate 90, car left = large y |
| 10 | Rear bumper (`bumper_rear`) | 1839,1044 – 1989,1576 | ✅ | reads from behind with rotate 90, car left = large y; flat between the folds at x 1904 and 1937 |
| 1 | Rear wing, both faces (`wing`) | 1378,293 – 2044,601 | ✅ | rotate 180 on both faces, car right = small x; top face trailing edge y = 308, underside trailing edge y = 597 (visible y ~515-597) |
| 31 | Wing endplate, outer left (`endplate_l`) | 1489,210 – 1642,304 | ✅ | rotate 0, front = small x |
| 32 | Wing endplate, outer right (`endplate_r`) | 1657,206 – 1810,300 | ✅ | rotate 180, front = small x |
| 40 | Wing endplate, inner left (`endplate_in_l`) | 385,1413 – 528,1496 | ✅ | front = large x |
| 41 | Wing endplate, inner right (`endplate_in_r`) | 384,1124 – 527,1207 | ✅ | front = large x |
| 12, 15, 16, 17, 18, 20, 23, 24, 25, 26, 27, 28, 29, 30, 33, 34, 35, 36, 37, 38, 39, 42, 43, 44, 45, 46, 47, 48, 49, 50 | Not located | see islands.json | ⚠️ | |

Splitter, diffuser, wing mounts and rear window showed no test paint.
