# Acura NSX GT3 EVO 22: panel map (car_id 194, CarPath `acuransxevo22gt3`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 1 | Left side: door and sill (`side_l`) | 648,1678 – 1391,2041 | ✅ | upright |
| 1 | Right side: door and sill (`side_r`) | 648,560 – 1391,922 | ✅ | upside down, mirror of the left (y' = 2600 - y) |
| 4 | Rear quarter with C- and A-pillar, left (`quarter_l`) | 645,1500 – 1787,1937 | ✅ | aligned with the door, no offset |
| 3 | Rear quarter with C- and A-pillar, right (`quarter_r`) | 645,665 – 1787,1101 | ✅ | mirror of the left |
| 2 | Hood with the front fenders (`hood`) | 78,886 – 643,1716 | ✅ | nose = small x, car left = large y; car length = x + 40, at the wheel arch height = y + 138 |
| 12 | Panel inside the hood opening (`hood_opening`) | 501,1161 – 724,1441 | ✅ | reads from the front with rotate -90; the hood edge hides its lower end |
| 6 | Front bumper (`bumper_front`) | 13,325 – 1118,540 | ✅ | upright from the front, centreline x = 565, car right = small x |
| 15 | Splitter (`splitter`) | 14,913 – 273,1689 | ✅ | takes paint |
| 13 | Windshield banner (`banner`) | 471,10 – 918,113 | ✅ | upright from the front |
| 5 | Roof (`roof`) | 890,1090 – 1223,1511 | ✅ | visible x ~894-1222 |
| 11 | Rear window frame (`rear_window_frame`) | 1228,1107 – 1580,1495 | ✅ |  |
| 10 | Deck lid (`deck_lid`) | 1549,1115 – 1854,1486 | ✅ | reads from behind with rotate 90, car left = large y |
| 9 | Rear end (`bumper_rear`) | 1854,848 – 2038,1753 | ✅ | reads from behind with rotate 90, car left = large y, lower = larger x |
| 8 | Rear wing, top face (`wing`) | 1349,399 – 2034,549 | ✅ | rotate 0 from behind, car left = small x, trailing edge y = 555 |
| 7 | Rear wing, underside (`wing_under`) | 1348,220 – 2035,383 | ✅ | rotate 0 from behind, visible y ~212-290 |
| 49 | Wing endplate, outer left (`endplate_l`) | 678,128 – 842,185 | ✅ | rotate 0, front = small x |
| 45 | Wing endplate, outer right (`endplate_r`) | 1138,421 – 1301,478 | ✅ | rotate 0, front = large x |
| 46 | Wing endplate, inner (`endplate_in_a`) | 1138,352 – 1301,409 | ✅ | only seen at an angle |
| 47 | Wing endplate, inner (`endplate_in_b`) | 1138,491 – 1302,547 | ✅ | only seen at an angle |
| 51 | Strip behind the front wheel, left (`wheel_panel_l`) | 482,1804 – 610,2033 | ✅ | car length = x + 86, height = y |
| 52 | Strip behind the front wheel, right (`wheel_panel_r`) | 483,569 – 610,797 | ✅ | mirror of the left |
| 19 | Corner behind the rear wheel, left (`corner_l`) | 1783,1801 – 1948,2035 | ✅ | car length ~ x - 175, height ~ y - 80 |
| 20 | Corner behind the rear wheel, right (`corner_r`) | 1783,567 – 1948,800 | ✅ | mirror of the left |
| 14, 16, 17, 18, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 48, 50, 53, 54 | Not located | see islands.json | ⚠️ | |

Diffuser and wing mounts showed no test paint.
