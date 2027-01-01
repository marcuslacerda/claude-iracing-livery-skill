# Aston Martin Vantage GT3 EVO: panel map (car_id 206, CarPath `amvantageevogt3`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 2 | Left side: door and rear quarter (`side_l`) | 517,1467 – 1844,1960 | ✅ | upright |
| 3 | Right side (`side_r`) | 517,561 – 1844,1054 | ✅ | upside down, mirror of the left (y' = 2520 - y) |
| 1 | Sill, left (`sill_l`) | 592,1932 – 1398,2045 | ✅ | car length = x - 45, height = y - 65 |
| 10 | Sill, right (`sill_r`) | 601,483 – 1403,590 | ✅ | mirror of the left |
| 18 | Front fender behind the louvers, left (`fender_l`) | 284,1558 – 723,1684 | ✅ | car length = x + 70, height = y + 60 |
| 19 | Front fender behind the louvers, right (`fender_r`) | 284,837 – 723,963 | ✅ | mirror of the left |
| 23 | Strip behind the front wheel, left (`wheel_panel_l`) | 1423,1828 – 1670,2033 | ✅ | car length = x - 925, height = y - 125 |
| 22 | Strip behind the front wheel, right (`wheel_panel_r`) | 1424,488 – 1670,693 | ✅ | mirror of the left |
| 44 | Corner behind the rear wheel, left (`corner_l`) | 625,1368 – 786,1575 | ⚠️ | placed by colour and symmetry only |
| 43 | Corner behind the rear wheel, right (`corner_r`) | 625,944 – 786,1153 | ⚠️ | placed by colour and symmetry only |
| 5 | Hood (`hood`) | 52,941 – 671,1580 | ✅ | nose = small x, car left = large y; car length = x + 65 to 70 |
| 13 | Hood opening, left (`hood_vent_l`) | 137,1683 – 580,2037 | ✅ |  |
| 12 | Hood opening, right (`hood_vent_r`) | 137,483 – 580,837 | ✅ |  |
| 7 | Front bumper with headlight surrounds (`bumper_front`) | 12,24 – 1074,350 | ✅ | upright from the front, centreline x = 543, car right = small x |
| 9 | Panel in the grille opening (`grille_floor`) | 1058,140 – 1451,353 | ✅ | upright from the front |
| 15 | Splitter (`splitter`) | 9,842 – 240,1679 | ✅ | takes paint; reads from the front with rotate -90 |
| 17 | Windshield banner (`banner`) | 892,1010 – 973,1511 | ✅ | reads from the front with rotate -90 |
| 6 | Roof with A-pillars (`roof`) | 720,896 – 1390,1625 | ✅ | visible x ~995-1377 |
| 21 | Frame below the rear window (`rear_window_frame`) | 1549,1089 – 1695,1432 | ✅ | reads from behind with rotate 90, car left = large y |
| 1 | Deck lid (`deck_lid`) | 1591,1022 – 1855,1498 | ✅ | reads from behind with rotate 90, car left = large y |
| 42 | Edge below the tail lights (`rear_edge`) | 1399,1078 – 1436,1442 | ✅ | reads from behind with rotate 90, car left = large y |
| 8 | Rear bumper (`bumper_rear`) | 1839,792 – 2040,1729 | ✅ | reads from behind with rotate 90, car left = large y, lower = larger x |
| 4 | Rear wing, both faces (`wing`) | 1698,11 – 2034,735 | ✅ | drawn across the template: rotate -90 on both faces, car left = small y; top face x ~1690 (trailing edge) to 1866, underside x ~1900-2045 (trailing edge) |
| 26 | Wing endplate, outer left (`endplate_l`) | 1584,10 – 1686,176 | ✅ | rotate -90, front = small y, top = large x |
| 27 | Wing endplate, outer right (`endplate_r`) | 189,371 – 355,470 | ✅ | rotate 0, front = large x |
| 25 | Wing endplate, inner (`endplate_in_a`) | 1587,183 – 1686,349 | ✅ |  |
| 28 | Wing endplate, inner (`endplate_in_b`) | 16,371 – 182,469 | ✅ |  |
| 35 | Mirror, left (`mirror_l`) | 1918,1899 – 2041,2018 | ✅ |  |
| 36 | Mirror, right (`mirror_r`) | 1689,1899 – 1813,2018 | ✅ |  |
| 11, 14, 16, 20, 24, 29, 30, 31, 32, 33, 34, 37, 38, 39, 40, 41, 45, 46, 47 | Not located | see islands.json | ⚠️ | |

Diffuser, wing mounts, dive planes and headlights showed no test paint.
