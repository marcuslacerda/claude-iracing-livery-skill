# Porsche 963 GTP: panel map (car_id 174, CarPath `porsche963gtp`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 7 | Left flank with rear fender (`side_l`) | 1213,1765 – 1896,2019 | ✅ | upright; round opening at (1427, 1912), visible to y ~2003 |
| 6 | Right flank (`side_r`) | 1213,196 – 1896,450 | ✅ | upside down, mirror of the left (y' = 2216 - y); no opening on this side |
| 1 | Panel behind the front wheel, left (`wheel_panel_l`) | 385,1474 – 686,1677 | ✅ | carries number and LED number; car length ~ x + 366, height ~ y + 320 |
| 1 | Panel behind the front wheel, right (`wheel_panel_r`) | 385,537 – 686,740 | ✅ | mirror of the left |
| 24 | Air duct ahead of the flank, left (`duct_l`) | 823,1854 – 1225,2037 | ✅ | aligned with the flank |
| 25 | Air duct ahead of the flank, right (`duct_r`) | 823,178 – 1225,361 | ✅ | mirror of the left |
| 33 | Front corner below the headlight, left (`fender_low_l`) | 266,1336 – 378,1615 | ✅ | turned by 90 degrees: bottom = small x, rear = large y |
| 32 | Front corner below the headlight, right (`fender_low_r`) | 266,600 – 378,879 | ✅ | mirror of the left |
| 2 | Nose, hood, front fenders (`hood`) | 299,687 – 848,1527 | ✅ | reads from the front with rotate -90, centreline y = 1108 |
| 1 | Panel ahead of the windshield (`hood_panel`) | 617,921 – 908,1294 | ✅ |  |
| 26 | Front fender, rear part, left (`fender_l`) | 779,1293 – 1097,1484 | ✅ | car length ~ x - 73 to 87 |
| 27 | Front fender, rear part, right (`fender_r`) | 779,731 – 1097,922 | ✅ | mirror of the left |
| 20 | Windshield banner (`banner`) | 943,883 – 1045,1332 | ✅ |  |
| 1 | Cabin, roof, engine cover (`cabin`) | 1043,807 – 2044,1407 | ✅ | scoop from x ~1390 |
| 37 | Roof scoop (`roof_scoop`) | 1861,983 – 1989,1232 | ✅ |  |
| 5 | Deck beside the cabin, left (`deck_side_l`) | 1108,1507 – 1791,1790 | ✅ | car length ~ x + 108 to 122 |
| 4 | Deck beside the cabin, right (`deck_side_r`) | 1108,424 – 1791,708 | ✅ | mirror of the left |
| 13 | Rear deck, left (`deck_l`) | 1710,1486 – 1907,1739 | ✅ | reads from behind with rotate 90, car left = large y |
| 14 | Rear deck, right (`deck_r`) | 1710,475 – 1907,729 | ✅ | mirror of the left |
| 17 | Top of the rear fender, left (`fender_top_l`) | 1022,1438 – 1552,1569 | ✅ | car length ~ x + 365 |
| 18 | Top of the rear fender, right (`fender_top_r`) | 1022,646 – 1552,777 | ✅ | mirror of the left |
| 9 | Fin, left (`fin_l`) | 11,7 – 469,239 | ✅ | upright |
| 8 | Fin, right (`fin_r`) | 24,351 – 256,810 | ✅ | drawn upright on its side: left fin (x, y) is at (263 - y, 822 - x), reads with rotate -90 |
| 31 | End of the fin, left (`fin_end_l`) | 469,6 – 646,252 | ✅ |  |
| 30 | End of the fin, right (`fin_end_r`) | 10,176 – 257,353 | ✅ | as the right fin |
| 3 | Rear wing, main plane (`wing`) | 12,1384 – 169,2038 | ✅ | reads from behind with rotate 90, car left = large y; visible from above x 93-169; mounts at y ~1575, 1718, 1855, fin at y 1711 |
| 12 | Rear wing, flap (`wing_flap`) | 178,1384 – 253,2038 | ✅ | reads from behind with rotate 90, car left = large y; visible from above x 179-219 |
| 16 | Wing endplate, outer left (`endplate_l`) | 1853,1628 – 2036,2000 | ✅ | upright; a grip sits at (1977, 1704) |
| 15 | Wing endplate, outer right (`endplate_r`) | 1853,214 – 2036,587 | ✅ | rotate 180 |
| 39 | Wing endplate, inner left (`endplate_in_l`) | 1518,61 – 1716,183 | ✅ | bottom = large x |
| 40 | Wing endplate, inner right (`endplate_in_r`) | 1305,61 – 1504,183 | ✅ | bottom = small x |
| 10, 11, 19, 21, 22, 23, 28, 29, 34, 35, 36, 38, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58 | Not located | see islands.json | ⚠️ | |

Splitter, floor, diffuser and the exhaust heat shields showed no test paint.
