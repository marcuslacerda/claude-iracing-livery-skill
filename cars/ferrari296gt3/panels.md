# Ferrari 296 GT3: panel map (car_id 173, CarPath `ferrari296gt3`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 3 | Left side: door and sill (`side_l`) | 673,1390 – 1573,1825 | ✅ | upright |
| 2 | Right side (`side_r`) | 675,225 – 1573,659 | ✅ | upside down, mirror of the left (y' = 2048 - y) |
| 15 | Rear quarter, left (`quarter_l`) | 1571,1386 – 1817,1736 | ✅ | aligned with the side, no offset |
| 14 | Rear quarter, right (`quarter_r`) | 1571,314 – 1817,662 | ✅ | mirror of the left |
| 48 | Panel behind the front wheel, left (`wheel_panel_l`) | 612,1568 – 673,1740 | ✅ | car length = x + 139, height = y + 8 |
| 47 | Panel behind the front wheel, right (`wheel_panel_r`) | 612,310 – 673,481 | ✅ | mirror of the left |
| 24 | Front fender, left (`fender_l`) | 408,1285 – 706,1404 | ✅ | car length = x + 100, at the wheel arch height = y + 180 |
| 25 | Front fender, right (`fender_r`) | 408,643 – 706,761 | ✅ | mirror of the left |
| 5 | Hood (`hood`) | 178,723 – 624,1321 | ✅ | nose = small x, car left = large y; car length = x + 100; the windshield frame hides x > 485 |
| 8 | Nose and front bumper (`bumper_front`) | 6,498 – 202,1550 | ✅ | reads from the front with rotate -90, higher = larger x |
| 13 | Splitter, top face (`splitter`) | 1138,15 – 2014,222 | ✅ | takes paint, upright from the front |
| 16 | Windshield banner (`banner`) | 776,788 – 892,1259 | ✅ |  |
| 6 | Roof (`roof`) | 714,705 – 1246,1342 | ✅ | reads from the front with rotate -90; visible x ~868-1250 |
| 12 | B-pillar and end of the roof (`b_pillar`) | 1194,590 – 1457,1457 | ✅ | car length = x + 12 |
| 18 | Engine cover (`engine_cover_a`) | 1337,863 – 1540,1184 | ✅ |  |
| 9 | Engine cover (`engine_cover_b`) | 1414,809 – 1857,1238 | ✅ |  |
| 11 | Deck lid (`deck_lid`) | 1726,783 – 2012,1263 | ✅ |  |
| 10 | Rear bumper (`bumper_rear`) | 28,33 – 890,275 | ✅ | upright from behind, centreline x = 459, car left = small x |
| 33 | Plate panel (`plate_panel`) | 277,1971 – 495,2024 | ✅ |  |
| 7 | Rear wing, both faces (`wing`) | 1405,1823 – 2043,2042 | ✅ | rotate 180 on both faces, car right = small x; top face y < 1932 (trailing edge y = 1815), underside y > 1932 (trailing edge y = 2048) |
| 65 | Wing endplate, outer left (`endplate_l`) | 1803,1594 – 1929,1647 | ✅ | rotate 0, front = small x |
| 66 | Wing endplate, outer right (`endplate_r`) | 1803,401 – 1929,453 | ✅ | rotate 180, front = small x |
| 4, 17, 19, 20, 21, 22, 23, 26, 27, 28, 29, 30, 31, 32, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 67, 68, 69, 70, 71 | Not located | see islands.json | ⚠️ | |

Diffuser and wing mounts showed no test paint.
