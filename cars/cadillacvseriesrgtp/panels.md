# Cadillac V-Series.R GTP: panel map (car_id 168, CarPath `cadillacvseriesrgtp`)

Numbering = `islands_map.png` (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 4 | Cabin, roof, engine cover (`cabin`) | 805,771 – 1984,1470 | ✅ | roof up to x ~1274; splits at the fin from x ~1415 |
| 2 | Left flank with rear fender (`side_l`) | 768,1459 – 1904,2036 | ✅ | upright; the shoulder falls away towards the front |
| 3 | Right flank (`side_r`) | 768,204 – 1904,781 | ✅ | upside down, mirror of the left (y' = 2240 - y); the window reaches lower than on the left |
| 7 | Rear corner, fender end and deck up to the fin, left (`rear_l`) | 1777,1375 – 2038,2026 | ✅ | aligned with the flank |
| 8 | Rear corner, right (`rear_r`) | 1777,214 – 2038,864 | ✅ | mirror of the left |
| 5 | Nose and hood (`hood`) | 89,740 – 666,1500 | ✅ | nose = small x, car left = large y; car length ~ 0.9 x + 150 |
| 14 | Hood panel with the number (`hood_panel`) | 418,966 – 596,1273 | ✅ |  |
| 28 | Strip above the windshield (`banner`) | 918,977 – 971,1264 | ✅ |  |
| 18 | Front fender, left (`fender_l`) | 15,1467 – 374,1695 | ✅ | car length = 1.1 x + 341, height = 0.985 y + 360 |
| 17 | Front fender, right (`fender_r`) | 15,545 – 374,773 | ✅ | mirror of the left |
| 9 | Fin, left (`fin_l`) | 12,277 – 651,495 | ✅ | upright; the two sides mirror at y = 277 (top edge) |
| 10 | Fin, right (`fin_r`) | 12,59 – 651,277 | ✅ | rotate 180 |
| 20 | Fin root, left (`fin_root_l`) | 578,287 – 812,544 | ✅ |  |
| 19 | Fin root, right (`fin_root_r`) | 578,10 – 812,268 | ✅ |  |
| 6 | Rear wing, main plane (`wing`) | 8,1875 – 649,2035 | ✅ | needs rotate 180; visible from above y ~1888-1960; the fin splits it at x ~325 |
| 11 | Rear wing, flap (`wing_flap`) | 8,1789 – 649,1868 | ✅ | needs rotate 180; visible y ~1792-1825 |
| 22 | Wing endplate, outer left (`endplate_l`) | 709,10 – 1019,134 | ✅ | drawn upright on its side: top = large x |
| 23 | Wing endplate, outer right (`endplate_r`) | 1672,10 – 1982,134 | ✅ | top = small x |
| 24 | Wing endplate, inner (`endplate_in_a`) | 1028,10 – 1338,134 | ✅ |  |
| 25 | Wing endplate, inner (`endplate_in_b`) | 1352,10 – 1662,134 | ✅ |  |
| 12 | Sloped plate on the rear fender, left (`shoulder_l`) | 884,1419 – 1341,1597 | ✅ | hides a narrow strip of the engine cover at y ~1318 |
| 13 | Sloped plate on the rear fender, right (`shoulder_r`) | 884,643 – 1341,821 | ✅ |  |
| 33 | Mirror, right (`mirror`) | 504,662 – 748,799 | ✅ |  |
| 15, 16, 21, 26, 27, 29, 30, 31, 32, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51 | Not located | see islands.json | ⚠️ | |

Splitter, floor, rear louvers and diffuser showed no test paint.
