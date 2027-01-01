# McLaren 720S GT3 EVO: panel map (car_id 188, CarPath `mclaren720sgt3`)

Numbering = `islands_map.png` (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 2 | Left side: door, rear quarter (`side_l`) | 629,1412 – 1660,1955 | ✅ | upright; the front lower part is hidden up to x ~815 by the panel behind the wheel |
| 3 | Right side (`side_r`) | 629,459 – 1660,999 | ✅ | upside down, mirror of the left (y' = 2412 - y) |
| 4 | Cabin: roof and pillars (`cabin`) | 596,770 – 1623,1642 | ✅ | roof panel x ~830-1090 |
| 5 | Engine cover (`engine_cover`) | 1092,1012 – 1652,1398 | ✅ |  |
| 16 | Windshield strip (`banner`) | 714,998 – 817,1414 | ✅ |  |
| 6 | Hood (`hood`) | 140,954 – 539,1458 | ✅ | nose = small x, car left = large y; car length = x + 46 |
| 10 | Panel inside the hood opening (`hood_opening`) | 657,8 – 957,221 | ✅ | upright from the front; visible y ~138-198 |
| 14 | Front fender, left (`fender_l`) | 228,1344 – 604,1688 | ✅ | car length = x + 46, height = y + 62 in side px |
| 15 | Front fender, right (`fender_r`) | 228,723 – 605,1068 | ✅ | mirror of the left |
| 32 | Headlight surround, left (`headlight_l`) | 134,1272 – 364,1559 | ✅ |  |
| 33 | Headlight surround, right (`headlight_r`) | 134,853 – 363,1134 | ✅ |  |
| 17 | Front bumper, left (`bumper_front_l`) | 1603,229 – 2021,410 | ✅ | upright from the front, centreline x = 1519, car right = small x |
| 1 | Front bumper, right (`bumper_front_r`) | 1009,220 – 1301,417 | ✅ | mirror of the left |
| 20 | Splitter, top face (`splitter`) | 80,843 – 293,1569 | ✅ | takes paint |
| 13 | Splitter, lower edge (`splitter_edge`) | 5,789 – 273,1623 | ✅ | takes paint |
| 27 | Panel behind the front wheel, left (`wheel_panel_l`) | 279,1725 – 458,1899 | ✅ | car length = x + 378, height = y + 59 |
| 26 | Panel behind the front wheel, right (`wheel_panel_r`) | 279,513 – 458,687 | ✅ | mirror of the left |
| 31 | Corner behind the rear wheel, left (`corner_l`) | 1574,1736 – 1718,1912 | ✅ | aligned with the side |
| 30 | Corner behind the rear wheel, right (`corner_r`) | 1574,500 – 1718,675 | ✅ | aligned with the side |
| 1 | Ducktail (`ducktail`) | 1665,883 – 1868,1529 | ✅ | aligned with the side |
| 11 | Rear bumper, upper part (`bumper_rear`) | 1165,7 – 1876,169 | ✅ | upright from behind, centreline x = 1520, car left = small x |
| 8 | Rear wing, top face (`wing`) | 8,163 – 653,296 | ✅ | needs rotate 180: trailing edge y = 164, car left = large x |
| 7 | Rear wing, underside (`wing_under`) | 8,9 – 653,151 | ✅ | rotate 0; visible from behind y ~10-75 |
| 43 | Wing endplate, outer left (`endplate_l`) | 311,307 – 453,371 | ✅ | rotate 0, front = small x; bolts at the front, free from x 372 |
| 1 | Wing endplate, outer right (`endplate_r`) | 457,302 – 610,379 | ✅ | rotate 0, front = large x; free up to x 542 |
| 1 | Wing endplate, inner left (`endplate_in_l`) | 157,302 – 307,378 | ✅ |  |
| 44 | Wing endplate, inner right (`endplate_in_r`) | 11,307 – 153,370 | ✅ |  |
| 9, 12, 18, 19, 21, 22, 23, 24, 25, 28, 29, 34, 35, 36, 37, 38, 39, 40, 41, 42, 45 | Not located | see islands.json | ⚠️ | |
