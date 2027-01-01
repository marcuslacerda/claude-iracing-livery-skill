# Lamborghini Temerario GT3: panel map (car_id 220, CarPath `lamborghinitemerariogt3`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 7 | Door, left (`side_l`) | 743,1633 – 1304,1957 | ✅ | upright |
| 6 | Door, right (`side_r`) | 743,715 – 1304,1039 | ✅ | upside down, mirror of the left (y' = 2672 - y) |
| 1 | Sill and rear quarter, left (`quarter_l`) | 842,1669 – 1726,2043 | ✅ | car length = x - 95, height = y - 30 |
| 9 | Sill and rear quarter, right (`quarter_r`) | 860,640 – 1728,1002 | ✅ | mirror of the left |
| 35 | Above the rear wheel, left (`corner_l`) | 1726,1672 – 1951,1792 | ✅ | same offset as the quarter |
| 36 | Above the rear wheel, right (`corner_r`) | 1726,880 – 1951,1001 | ✅ | mirror of the left |
| 41 | Behind the rear wheel, left (`corner_low_l`) | 1785,1750 – 1965,1945 | ✅ | same offset as the quarter |
| 40 | Behind the rear wheel, right (`corner_low_r`) | 1786,727 – 1965,922 | ✅ | mirror of the left |
| 47 | Strip behind the front wheel, left (`wheel_panel_l`) | 656,1781 – 753,1982 | ✅ | car length ~ x + 24, height ~ y - 40 |
| 48 | Strip behind the front wheel, right (`wheel_panel_r`) | 656,691 – 753,891 | ✅ | mirror of the left |
| 43 | Front fender, upper part, left (`fender_l`) | 473,1628 – 694,1758 | ✅ | car length ~ x + 36 |
| 42 | Front fender, upper part, right (`fender_r`) | 454,915 – 694,1044 | ✅ | mirror of the left |
| 30 | C-pillar behind the side window, left (`c_pillar_l`) | 360,1763 – 656,1991 | ✅ | drawn far forward: car length = x + 860, height = y - 224 |
| 31 | C-pillar behind the side window, right (`c_pillar_r`) | 360,681 – 656,909 | ✅ | mirror of the left |
| 4 | Hood with the floor of the hood opening (`hood`) | 114,990 – 531,1683 | ✅ | reads from the front with rotate -90; car length = x + 55 to 70 |
| 14 | Front bumper, left (`bumper_front_l`) | 668,32 – 1146,241 | ✅ | upright from the front, centreline x = 580 |
| 13 | Front bumper, right (`bumper_front_r`) | 13,32 – 491,241 | ✅ | car right = small x |
| 12 | Splitter (`splitter`) | 10,915 – 336,1758 | ✅ | takes paint; reads from the front with rotate -90 |
| 16 | Windshield banner (`banner`) | 720,505 – 1218,613 | ✅ | upright from the front |
| 2 | Roof with A-pillars (`roof`) | 695,973 – 1417,1699 | ✅ | visible x ~980-1390 |
| 26 | End of the roof (`roof_end`) | 1389,1128 – 1490,1544 | ✅ | reads from behind with rotate 90, car left = large y |
| 20 | Panel beside the engine cover, left (`engine_side_l`) | 1408,1517 – 1728,1675 | ✅ | reads from behind with rotate 90, car left = large y |
| 19 | Panel beside the engine cover, right (`engine_side_r`) | 1408,997 – 1728,1156 | ✅ | reads from behind with rotate 90, car left = large y |
| 8 | Engine cover (`engine_cover`) | 482,1110 – 869,1563 | ✅ | reads from behind with rotate 90, car left = large y; drawn 973 px too far forward |
| 5 | Deck lid (`deck_lid`) | 1722,1010 – 2036,1662 | ✅ | reads from behind with rotate 90, car left = large y |
| 32 | Rear end, upper part (`rear_upper`) | 1253,10 – 1902,74 | ✅ | upright from behind, centreline x = 1580 |
| 15 | Rear bumper (`bumper_rear`) | 1233,86 – 1926,292 | ✅ | upright from behind, car left = small x; lip below the rain light y 257-285 |
| 3 | Rear wing, both faces (`wing`) | 9,327 – 708,599 | ✅ | rotate 0 on both faces, car left = small x; top face trailing edge y = 608, underside trailing edge y = 318 (visible y ~318-370) |
| 59 | Wing endplate, outer left (`endplate_l`) | 822,317 – 971,372 | ✅ | rotate 0, front = small x |
| 58 | Wing endplate, outer right (`endplate_r`) | 980,317 – 1129,372 | ✅ | rotate 0, front = large x |
| 61 | Wing endplate, inner (`endplate_in_a`) | 822,255 – 971,310 | ✅ |  |
| 60 | Wing endplate, inner (`endplate_in_b`) | 980,255 – 1129,310 | ✅ |  |
| 10, 11, 17, 18, 21, 22, 23, 24, 25, 27, 28, 29, 33, 34, 37, 38, 39, 44, 45, 46, 49, 50, 51, 52, 53, 54, 55, 56, 57, 62 | Not located | see islands.json | ⚠️ | |

Diffuser, wing mounts, headlights and rear grilles showed no test paint. Splitter and dive planes take paint.
