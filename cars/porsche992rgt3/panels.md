# Porsche 911 GT3 R (992): panel map (car_id 169, CarPath `porsche992rgt3`)

Numbering = `islands_map.png` (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 1 | Roof (`roof`) | 1000,1041 – 1465,1560 | ✅ | rear pillars continue behind it in the same UV band |
| 1 | Left side: door, sill, rear quarter (`side_l`) | 787,1554 – 2018,2022 | ✅ | upright |
| 1 | Right side (`side_r`) | 787,577 – 2020,1046 | ✅ | upside down, mirror of the left (y' = 2600 - y) |
| 1 | Engine lid (`engine_lid`) | 1739,1085 – 2040,1515 | ✅ | reads from behind with rotate 90 |
| 3 | Hood (`hood`) | 190,1017 – 777,1583 | ✅ | nose = small x, car left = large y |
| 6 | Front fender, left (`fender_l`) | 215,1454 – 819,1861 | ✅ | car length = x + 57, height = y + 38 in side px |
| 7 | Front fender, right (`fender_r`) | 215,738 – 819,1146 | ✅ | mirror of the left |
| 5 | Front bumper with corners (`bumper_front`) | 16,801 – 184,1799 | ✅ | the ends wrap around to the wheel arches; smaller x = lower |
| 10 | Windshield banner (`banner`) | 919,1053 – 1022,1546 | ✅ |  |
| 2 | Rear wing (`wing`) | 13,14 – 737,344 | ✅ | y 170-341 = top face (trailing edge y 341), y 17-170 = underside; car left = small x; both read from behind with rotate 0 |
| 4 | Rear bumper with corners (`bumper_rear`) | 790,109 – 2040,372 | ✅ | centreline x = 1415, car left = small x, upright |
| 8 | Rear bumper, lower part (`bumper_rear_low`) | 981,287 – 1848,400 | ✅ | as above; the rear number sits at x 1634-1707, y 304-371 |
| 17 | Ducktail edge (`ducktail_edge`) | 1105,11 – 1724,90 | ✅ |  |
| 27 | Strip under the ducktail edge (`ducktail_strip`) | 1252,68 – 1578,104 | ✅ |  |
| 1 | Wing endplate, outer left (`endplate_l`) | 1538,404 – 1726,518 | ✅ | needs rotate 180 |
| 21 | Wing endplate, outer right (`endplate_r`) | 1547,534 – 1715,631 | ✅ | needs rotate 180 (both endplates do) |
| 23 | Mirror, left (`mirror_l`) | 496,1893 – 713,2003 | ✅ |  |
| 22 | Mirror, right (`mirror_r`) | 496,597 – 714,707 | ✅ |  |
| 16 | Front intake surround (`grille_surround`) | 67,485 – 749,585 | ✅ | small x = car right |
| 9, 11, 12, 13, 14, 15, 18, 19, 20, 24, 25, 26, 28, 29, 30, 31, 32, 33, 34, 35, 36 | Not located | see islands.json | ⚠️ | |

Splitter, diffuser, wing mounts and fender louvers showed no test paint: the template's own texture wins there.
