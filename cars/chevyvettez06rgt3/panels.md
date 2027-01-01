# Chevrolet Corvette Z06 GT3.R: panel map (car_id 184, CarPath `chevyvettez06rgt3`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 5 | Door, left (`side_l`) | 655,1624 – 1729,1958 | ✅ | upright |
| 4 | Door, right (`side_r`) | 655,759 – 1729,1093 | ✅ | upside down, mirror of the left (y' = 2716 - y) |
| 6 | Sill and rear quarter, left (`quarter_l`) | 896,1679 – 1959,2037 | ✅ | car length = x - 237, height = y - 35 |
| 1 | Sill and rear quarter, right (`quarter_r`) | 889,678 – 1951,1047 | ✅ | mirror of the left |
| 32 | Corner behind the rear wheel, left (`corner_l`) | 1867,1682 – 2024,1942 | ✅ | same offset as the quarter |
| 31 | Corner behind the rear wheel, right (`corner_r`) | 1867,776 – 2025,1036 | ✅ | mirror of the left |
| 14 | Front fender with the strip behind the wheel, left (`fender_l`) | 220,1528 – 642,1900 | ✅ | car length = x + 89, height = y |
| 13 | Front fender, right (`fender_r`) | 220,817 – 642,1190 | ✅ | mirror of the left |
| 21 | Corner ahead of the front wheel, left (`front_corner_l`) | 167,1765 – 521,1938 | ✅ | car length = x - 110, height = y + 45 |
| 23 | Corner ahead of the front wheel, right (`front_corner_r`) | 276,780 – 521,952 | ✅ | mirror of the left |
| 10 | Nose and front of the hood (`nose`) | 12,952 – 328,1765 | ✅ | reads from the front with rotate -90; badge x ~79-116, seam x ~150 |
| 11 | Hood (`hood`) | 148,1073 – 540,1645 | ✅ | reads from the front with rotate -90; car length = x + 80 |
| 12 | Panel inside the hood opening (`hood_opening`) | 316,1190 – 600,1528 | ✅ | reads from the front with rotate -90 |
| 16 | Splitter (`splitter`) | 48,242 – 762,430 | ✅ | takes paint; upright from the front, centreline x = 408 |
| 18 | Windshield banner (`banner`) | 771,1129 – 834,1589 | ✅ | reads from the front with rotate -90 |
| 3 | Roof with A-pillars (`roof`) | 663,1026 – 1252,1691 | ✅ | visible x ~872-1265 |
| 2 | Engine cover and deck lid (`engine_cover`) | 1229,1028 – 1818,1690 | ✅ | reads from behind with rotate 90, car left = large y |
| 30 | Rear edge (`rear_edge`) | 1728,1055 – 1856,1663 | ✅ | reads from behind with rotate 90, car left = large y |
| 7 | Rear bumper (`bumper_rear`) | 1149,8 – 2012,369 | ✅ | upright from behind, centreline x = 1580, car left = small x |
| 25 | Plate panel (`plate_panel`) | 1448,202 – 1714,321 | ✅ | upright from behind |
| 20 | Panel above the exhausts (`exhaust_panel`) | 1858,1116 – 1951,1601 | ✅ | reads from behind with rotate 90, car left = large y |
| 9 | Rear wing, top face (`wing`) | 718,487 – 1374,628 | ✅ | rotate 180, car right = small x, trailing edge y = 478 |
| 8 | Rear wing, underside (`wing_under`) | 1382,483 – 2038,634 | ✅ | rotate 0 from behind, car left = small x, trailing edge y = 478 |
| 45 | Wing endplate, outer left (`endplate_l`) | 976,96 – 1128,173 | ✅ | rotate 0, front = small x |
| 48 | Wing endplate, outer right (`endplate_r`) | 812,8 – 964,84 | ✅ | rotate 0, front = large x |
| 46 | Wing endplate, inner (`endplate_in_a`) | 812,96 – 964,173 | ✅ |  |
| 47 | Wing endplate, inner (`endplate_in_b`) | 976,8 – 1128,84 | ✅ |  |
| 1 | Mirror, left (`mirror_l`) | 1695,1790 – 1896,1904 | ✅ |  |
| 1 | Mirror, right (`mirror_r`) | 1695,813 – 1896,927 | ✅ |  |
| 15, 17, 19, 22, 24, 26, 27, 28, 29, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 49 | Not located | see islands.json | ⚠️ | |

Diffuser and headlights showed no test paint. Splitter, dive planes and wing mounts take paint.
