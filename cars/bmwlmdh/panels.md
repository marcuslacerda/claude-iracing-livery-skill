# BMW M Hybrid V8: panel map (car_id 159, CarPath `bmwlmdh`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 1 | Left flank with side pod top and rear fender (`side_l`) | 788,1430 – 1908,1888 | ✅ | upright; above y ~1735 the panel tilts to horizontal |
| 1 | Right flank (`side_r`) | 788,350 – 1908,808 | ✅ | upside down, mirror of the left (y' = 2240 - y) |
| 23 | Rear corner, left (`corner_l`) | 1876,1715 – 2025,1902 | ✅ | aligned with the flank |
| 24 | Rear corner, right (`corner_r`) | 1876,338 – 2025,524 | ✅ | mirror of the left |
| 27 | Panel behind the front wheel, left (`wheel_panel_l`) | 628,1435 – 765,1722 | ✅ | car length = x + 129, height = y + 152 |
| 26 | Panel behind the front wheel, right (`wheel_panel_r`) | 628,518 – 765,804 | ✅ | mirror of the left |
| 46 | Front wheel arch, left (`wheel_arch_l`) | 400,1420 – 675,1574 | ✅ | car length = x + 133, height = y + 160 |
| 47 | Front wheel arch, right (`wheel_arch_r`) | 400,665 – 675,820 | ✅ | mirror of the left |
| 21 | Front corner, left (`fender_l`) | 94,1557 – 444,1764 | ✅ | car length = 0.73 x + 252, height = y + 145 |
| 20 | Front corner, right (`fender_r`) | 94,476 – 444,682 | ✅ | mirror of the left |
| 25 | Nose edge (`nose`) | 101,741 – 358,1499 | ✅ |  |
| 2 | Hood (`hood`) | 171,731 – 657,1508 | ✅ | reads from the front with rotate -90; car length ~ 0.8 x + 277 |
| 9 | Panel ahead of the windshield (`hood_panel`) | 428,973 – 589,1267 | ✅ | carries the hood number |
| 30 | Kidney surround, left (`kidney_l`) | 78,1138 – 161,1370 | ✅ |  |
| 31 | Kidney surround, right (`kidney_r`) | 78,869 – 161,1101 | ✅ |  |
| 32 | Windshield banner (`banner`) | 918,977 – 971,1264 | ✅ |  |
| 1 | Cabin, roof, engine cover (`cabin`) | 787,821 – 1995,1442 | ✅ | car length = 0.81 x + 158, height = 0.87 y + 512; the right window reaches lower |
| 6 | Roof scoop (`roof_scoop`) | 1644,981 – 1988,1260 | ✅ |  |
| 12 | Rear deck, left (`deck_l`) | 1838,1383 – 2035,1609 | ✅ | reads from behind with rotate 90, car left = large y |
| 11 | Rear deck, right (`deck_r`) | 1838,631 – 2035,857 | ✅ | mirror of the left |
| 8 | Top of the rear fender, left (`fender_top_l`) | 847,1882 – 1319,2034 | ✅ | outer edge = large y |
| 7 | Top of the rear fender, right (`fender_top_r`) | 847,207 – 1319,358 | ✅ | mirror of the left |
| 14 | Inner wall of the rear fender, left (`fender_in_l`) | 1455,1915 – 1909,2003 | ✅ |  |
| 15 | Inner wall of the rear fender, right (`fender_in_r`) | 1455,237 – 1909,324 | ✅ |  |
| 3 | Fin, both sides (`fin`) | 79,56 – 648,472 | ✅ | folds at y = 264: left side below it upright, right side above it rotate 180 |
| 1 | End of the fin (`fin_end`) | 578,18 – 819,512 | ✅ | as the fin |
| 4 | Rear wing, main plane (`wing`) | 141,1799 – 802,1956 | ✅ | rotate 0 from behind, car left = small x; visible y ~1885-1926; mounts at x ~302 and ~640, fin at x ~470 |
| 5 | Rear wing, flap (`wing_flap`) | 141,1957 – 802,2038 | ✅ | rotate 0 from behind |
| 19 | Wing endplate, outer left (`endplate_l`) | 1110,69 – 1326,192 | ✅ | drawn on its side: top = large x, rear = large y |
| 18 | Wing endplate, outer right (`endplate_r`) | 1815,68 – 2031,191 | ✅ | top = small x, rear = large y |
| 17 | Wing endplate, inner left (`endplate_in_l`) | 1578,77 – 1798,200 | ✅ | derived from its shape |
| 16 | Wing endplate, inner right (`endplate_in_r`) | 1343,76 – 1563,199 | ✅ | derived from its shape |
| 42 | Mirror, left (`mirror_l`) | 701,1124 – 796,1301 | ✅ |  |
| 41 | Mirror, right (`mirror_r`) | 701,939 – 796,1116 | ✅ |  |
| 10, 13, 22, 28, 29, 33, 34, 35, 36, 37, 38, 39, 40, 43, 44, 45, 48, 49, 50, 51, 52 | Not located | see islands.json | ⚠️ | |

Splitter, floor, diffuser, wheel arch edges and the ducts beside the fin showed no test paint.
