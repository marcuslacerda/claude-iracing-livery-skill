# Acura ARX-06 GTP: panel map (car_id 170, CarPath `acuraarx06gtp`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 1 | Left flank (`side_l`) | 784,1433 – 1585,1836 | ✅ | upright; flat on top, edge at y ~1660 |
| 2 | Right flank (`side_r`) | 794,329 – 1576,722 | ✅ | upside down, mirror of the left (y' = 2160 - y) |
| 8 | Rear fender, outer face, left (`fender_rear_l`) | 1320,1533 – 1870,1683 | ✅ | continues the flank, drawn 25 px further back |
| 7 | Rear fender, outer face, right (`fender_rear_r`) | 1320,475 – 1870,626 | ✅ | mirror of the left |
| 1 | Corner behind the rear wheel, left (`corner_l`) | 1837,1531 – 2014,1816 | ✅ |  |
| 18 | Corner behind the rear wheel, right (`corner_r`) | 1840,352 – 2010,617 | ✅ | mirror of the left |
| 14 | Panel behind the front wheel, left (`wheel_panel_l`) | 526,1653 – 897,1783 | ✅ | carries the number; car length ~ x + 275 |
| 15 | Panel behind the front wheel, right (`wheel_panel_r`) | 526,376 – 897,507 | ✅ | mirror of the left |
| 16 | Front fender, outer face, left (`fender_low_l`) | 32,1526 – 502,1779 | ✅ | car length ~ 0.9 x + 250 |
| 17 | Front fender, outer face, right (`fender_low_r`) | 32,379 – 502,633 | ✅ | mirror of the left |
| 30 | Front fender, rear part, left (`fender_l`) | 470,1545 – 736,1656 | ✅ |  |
| 31 | Front fender, rear part, right (`fender_r`) | 468,503 – 736,613 | ✅ | mirror of the left |
| 1 | Nose, top of the front fenders, splitter (`nose`) | 18,640 – 606,1519 | ✅ | nose = small x, car left = large y; the splitter is the part up to x ~165 |
| 9 | Band across the nose between the headlights (`nose_band`) | 15,187 – 617,366 | ✅ | upright from the front with rotate 180, car right = large x, centreline x ~316 |
| 4 | Hood ahead of the windshield (`hood`) | 379,874 – 691,1284 | ✅ | reads from the front with rotate -90 |
| 35 | Windshield banner (`banner`) | 768,929 – 813,1230 | ✅ |  |
| 1 | Roof and cabin (`cabin`) | 820,796 – 1068,1363 | ✅ |  |
| 1 | Roof scoop (`roof_scoop`) | 49,0 – 379,216 | ✅ |  |
| 1 | Engine cover and fin, left (`engine_cover_l`) | 1118,1079 – 1906,1506 | ✅ | upright; fin y 1080 to ~1230, the slope below it |
| 1 | Engine cover and fin, right (`engine_cover_r`) | 1118,653 – 1905,1079 | ✅ | rotate 180 |
| 1 | End of the fin, left (`fin_end_l`) | 1853,1080 – 2047,1326 | ✅ |  |
| 1 | End of the fin, right (`fin_end_r`) | 1853,831 – 2047,1079 | ✅ | mirror of the left |
| 13 | Rear deck, left (`deck_l`) | 1799,1298 – 2024,1548 | ✅ | reads from behind with rotate 90, car left = large y; the fender hides y > ~1495, towards the fin (y < ~1390) the panel rises |
| 12 | Rear deck, right (`deck_r`) | 1799,611 – 2024,860 | ✅ | mirror of the left |
| 19 | Top of the rear fender, left (`fender_top_l`) | 1485,1782 – 2028,1927 | ✅ | x runs backwards: large x = front |
| 1 | Top of the rear fender, right (`fender_top_r`) | 1535,232 – 2036,373 | ✅ | x runs backwards: large x = front |
| 11 | Inner wall of the rear fender, left (`fender_in_l`) | 1534,1927 – 2025,2026 | ✅ |  |
| 10 | Inner wall of the rear fender, right (`fender_in_r`) | 1534,134 – 2024,232 | ✅ |  |
| 3 | Rear wing, main plane (`wing`) | 198,1825 – 883,1970 | ✅ | rotate 0 from behind, car left = small x; visible y ~1890-1969; mounts at x ~440 and ~650, fin at x ~541 |
| 1 | Rear wing, flap (`wing_flap`) | 189,1971 – 891,2040 | ✅ | needs rotate 180 |
| 24 | Wing endplate, outer left (`endplate_l`) | 389,15 – 517,188 | ✅ | rotate 0, top = small y; a grip sits at y ~92-105 |
| 25 | Wing endplate, outer right (`endplate_r`) | 782,15 – 910,187 | ✅ | rotate 0, as the left one |
| 22 | Wing endplate, inner (`endplate_in_a`) | 518,15 – 649,188 | ✅ | side not certain |
| 23 | Wing endplate, inner (`endplate_in_b`) | 650,15 – 781,187 | ✅ | side not certain |
| 5, 6, 20, 21, 26, 27, 28, 29, 32, 33, 34, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47 | Not located | see islands.json | ⚠️ | |

Diffuser and rear louvers showed no test paint. Splitter and canards take paint.
