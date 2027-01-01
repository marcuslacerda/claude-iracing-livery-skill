# Aston Martin Valkyrie: panel map (car_id 212, CarPath `amvalkyriegtp`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 2 | Shoulder and rear fender, left (`side_l`) | 285,1332 – 1693,1917 | ✅ | upright; the shoulder (y 1560-1735) tilts upwards and looks ~0.4x as high from the side |
| 2 | Shoulder and rear fender, right (`side_r`) | 285,748 – 1693,1331 | ✅ | upside down, mirror of the left (y' = 2664 - y) |
| 8 | Side pod, left (`sidepod_l`) | 840,1895 – 1641,2039 | ✅ | car length = x - 15 |
| 7 | Side pod, right (`sidepod_r`) | 840,626 – 1641,771 | ✅ | mirror of the left |
| 14 | Front fender behind the wheel, left (`wheel_panel_l`) | 458,1729 – 854,2033 | ✅ | curves inwards between y 1805 and 1900 |
| 15 | Front fender behind the wheel, right (`wheel_panel_r`) | 458,634 – 854,937 | ✅ | mirror of the left |
| 19 | Front fender ahead of the wheel, left (`fender_l`) | 46,1727 – 463,1974 | ✅ |  |
| 20 | Front fender ahead of the wheel, right (`fender_r`) | 46,692 – 463,939 | ✅ | mirror of the left |
| 4 | Nose, hood, top of the front fenders (`hood`) | 8,950 – 464,1716 | ✅ | reads from the front with rotate -90, centreline y = 1332 |
| 28 | Top of the front fender, rear part, left (`fender_top_l`) | 445,1584 – 684,1711 | ✅ |  |
| 29 | Top of the front fender, rear part, right (`fender_top_r`) | 445,955 – 683,1082 | ✅ | mirror of the left |
| 36 | Wheel arch behind the rear wheel, left (`corner_l`) | 1678,1685 – 1842,1786 | ✅ | aligned with the shoulder |
| 37 | Wheel arch behind the rear wheel, right (`corner_r`) | 1677,880 – 1842,982 | ✅ | mirror of the left |
| 21 | Windshield banner (`banner`) | 708,1142 – 789,1524 | ✅ |  |
| 3 | Roof, cabin, engine cover (`roof`) | 8,134 – 983,601 | ✅ | roof x 9-335; centreline y = 367, car right = small y |
| 16 | Roof scoop (`roof_scoop`) | 1208,1221 – 1633,1444 | ✅ |  |
| 12 | Fin, left (`fin_l`) | 1016,376 – 1585,563 | ✅ | upright; the two sides mirror at y = 367 (top edge); car length = 0.9 x + 306 |
| 13 | Fin, right (`fin_r`) | 1016,172 – 1585,359 | ✅ | rotate 180 |
| 17 | Rear deck, left (`deck_l`) | 1594,1356 – 1840,1654 | ✅ | reads from behind with rotate 90, car left = large y |
| 18 | Rear deck, right (`deck_r`) | 1594,1011 – 1840,1309 | ✅ | mirror of the left, not checked on its own |
| 5 | Rear wing, main plane (`wing`) | 1854,959 – 2039,1707 | ✅ | reads from behind with rotate 90, car left = large y; visible from above x 1935-2038; fin at y 1332, inner mounts at y ~1125 and ~1539 |
| 6 | Rear wing, flap (`wing_flap`) | 7,11 – 752,105 | ✅ | car right = large x; top face y 50-104, underside y 12-50 |
| 10 | Wing endplate, outer left (`endplate_l`) | 1531,476 – 1780,885 | ✅ | rotate 0, front = small x; carbon below y ~700 |
| 9 | Wing endplate, outer right (`endplate_r`) | 1791,476 – 2040,884 | ✅ | rotate 0, front = large x |
| 11, 22, 23, 24, 25, 26, 27, 30, 31, 32, 33, 34, 35, 38, 39, 40, 41, 42 | Not located | see islands.json | ⚠️ | |

Splitter, floor, inner endplates, wing mounts, roof fins and diffuser showed no test paint.
