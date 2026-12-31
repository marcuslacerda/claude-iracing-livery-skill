# Mercedes-AMG GT3 2020: panel map (car_id 156, CarPath `mercedesamgevogt3`)

Numbering = `islands_map.png` (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 3 | Whole left side incl. front fender and sill (`side_l`) | 83,1599 – 1596,2039 | ✅ | upright |
| 2 | Whole right side (`side_r`) | 83,617 – 1596,1056 | ✅ | upside down, mirror of the left (y' = 2656 - y) |
| 4 | Hood (`hood`) | 10,1045 – 656,1610 | ✅ | nose = small x, car left = large y |
| 24 | Hood scoop wall (`hood_scoop`) | 117,1206 – 272,1449 | ✅ |  |
| 18 | Windshield banner (`banner`) | 742,1080 – 824,1574 | ✅ |  |
| 7 | Roof (`roof`) | 833,1124 – 1216,1530 | ✅ |  |
| 9 | Roof frame and rear pillars (`roof_frame`) | 715,983 – 1503,1671 | ✅ |  |
| 10 | Deck lid (`deck_lid`) | 1487,1118 – 1723,1537 | ✅ | car length = x - 64 |
| 8 | Front bumper (`bumper_front`) | 706,12 – 1655,312 | ✅ | upright from the front, centreline x = 1180, car right = small x |
| 6 | Rear bumper (`bumper_rear`) | 9,335 – 1082,601 | ✅ | upright from behind, centreline x = 546, car left = small x; fold at y 448, visible to y ~494 |
| 5 | Rear wing (`wing`) | 11,8 – 691,321 | ✅ | y 170-308 = top face, y 0-95 = underside seen from behind; car left = small x; both rotate 0 |
| 33 | Wing endplate, outer left (`endplate_l`) | 1670,110 – 1838,196 | ✅ | rotate 0, front = small x |
| 32 | Wing endplate, outer right (`endplate_r`) | 1858,110 – 2026,196 | ✅ | rotate 0, front = large x |
| 31 | Wing endplate, inner (`endplate_in_a`) | 1857,14 – 2028,103 | ✅ |  |
| 30 | Wing endplate, inner (`endplate_in_b`) | 1668,14 – 1839,103 | ✅ |  |
| 12 | Recess behind the front wheel, left (`wheel_panel_l`) | 1505,1697 – 1788,2040 | ✅ | car length = x - 1163, height = y + 25 |
| 11 | Recess behind the front wheel, right (`wheel_panel_r`) | 1505,614 – 1788,958 | ✅ | mirror of the left |
| 15 | Corner behind the rear wheel, left (`corner_l`) | 1685,1486 – 2019,1955 | ✅ | car length = x - 315, height = y + 389 |
| 16 | Corner behind the rear wheel, right (`corner_r`) | 1684,700 – 2019,1169 | ✅ | mirror of the left |
| 20 | Lower rear frame, left (`rear_frame_l`) | 1848,798 – 2030,1294 | ✅ | swapped: drawn on the RIGHT half of the template |
| 19 | Lower rear frame, right (`rear_frame_r`) | 1848,1360 – 2030,1856 | ✅ | swapped: drawn on the LEFT half of the template |
| 13, 14, 17, 21, 22, 23, 25, 26, 27, 28, 29, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49 | Not located | see islands.json | ⚠️ | |

Dive planes, diffuser, wing mounts and the rear window frame showed no test paint; the splitter only partly.
