# Ferrari 499P: panel map (car_id 196, CarPath `ferrari499p`)

Numbering = `islands_map.png`, written by `paint.py prepare` to the workspace (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 1 | Catch-all | whole canvas | ✅ | Every panel without a closed green outline ends up here; the rows with a `clip` in car.toml cut the real panels out of it. |
| 3 | Left flank with the flat upper deck (`side_l`) | 707,1547 – 1711,1979 | ✅ | upright; shoulder at y ~1800, above it almost horizontal; a recess starts at y ~1895 (x 985-1450) |
| 2 | Right flank (`side_r`) | 707,537 – 1711,970 | ✅ | upside down, mirror of the left (y' = 2516 - y) |
| 1 | Rear corner behind the wheel, left (`corner_l`) | 1601,1724 – 1950,1985 | ✅ | aligned with the flank |
| 1 | Rear corner behind the wheel, right (`corner_r`) | 1600,531 – 1950,792 | ✅ | mirror of the left |
| 24 | Front fender, left (`fender_l`) | 32,1591 – 567,1835 | ✅ | car length = x + 137, height = y + 127 |
| 23 | Front fender, right (`fender_r`) | 33,681 – 567,925 | ✅ | mirror of the left |
| 38 | Strip behind the front wheel, left (`wheel_panel_l`) | 527,1621 – 628,1822 | ✅ | as the front fender |
| 1 | Strip behind the front wheel, right (`wheel_panel_r`) | 522,686 – 633,905 | ✅ | mirror of the left |
| 30 | Top of the rear fender, left (`fender_top_l`) | 699,1533 – 956,1631 | ✅ | car length = x + 645, height ~ y + 115 |
| 29 | Top of the rear fender, right (`fender_top_r`) | 699,886 – 956,983 | ✅ | mirror of the left |
| 13 | Sill, left (`sill_l`) | 999,1867 – 1831,2039 | ✅ | bottom = large y |
| 12 | Sill, right (`sill_r`) | 999,478 – 1831,650 | ✅ | mirror of the left |
| 6 | Front wing (`front_wing`) | 0,340 – 714,591 | ✅ | takes paint, leading edge = large y |
| 4 | Nose and hood (`hood`) | 91,926 – 557,1591 | ✅ | reads from the front with rotate -90; car length ~ x + 160 |
| 8 | Panel ahead of the windshield (`hood_rear`) | 316,941 – 670,1574 | ✅ | reads from the front with rotate -90 |
| 42 | Windshield banner (`banner`) | 786,1118 – 815,1398 | ✅ |  |
| 1 | Cabin, roof, engine cover (`cabin`) | 673,976 – 1709,1537 | ✅ | car length = 0.903 x + 123, height = y + 252; roof x 818-1090, then the scoop; the right window reaches lower |
| 9 | Roof scoop and fin, left (`fin_l`) | 1187,246 – 1814,439 | ✅ | upright; the two sides mirror at y = 235 (y' = 470 - y); car length = 0.905 x + 17 |
| 5 | Roof scoop and fin, right (`fin_r`) | 1187,9 – 2041,230 | ✅ | rotate 180 |
| 22 | End of the fin, left (`fin_end_l`) | 1813,241 – 2041,461 | ✅ |  |
| 15 | Rear deck, left (`deck_l`) | 1708,1448 – 1938,1691 | ✅ | reads from behind with rotate 90, car left = large y; the edge of the deck hides all but the inner ~105 px |
| 14 | Rear deck, right (`deck_r`) | 1708,825 – 1938,1068 | ✅ | mirror of the left |
| 7 | Upper rear wing, main plane (`wing`) | 56,282 – 662,432 | ✅ | needs rotate 180, car left = large x; visible y ~290-352; mounts at x ~154, 255, 463, 564, fin at x 359 |
| 11 | Upper rear wing, flap (`wing_flap`) | 12,1933 – 619,2008 | ✅ | needs rotate 180 |
| 10 | Lower rear wing (`beam_wing`) | 258,7 – 913,147 | ✅ | needs rotate 180, car left = large x, trailing edge = small y; free x 290-890, y 5-84 |
| 19 | Wing endplate, outer left (`endplate_l`) | 27,1423 – 206,1748 | ✅ | drawn on its side: top = large x, rear = large y |
| 18 | Wing endplate, outer right (`endplate_r`) | 27,769 – 206,1093 | ✅ | top = large x, rear = small y |
| 21 | Wing endplate, inner left (`endplate_in_l`) | 1702,1303 – 2027,1481 | ✅ |  |
| 20 | Wing endplate, inner right (`endplate_in_r`) | 1702,1035 – 2027,1214 | ✅ |  |
| 16, 17, 25, 26, 27, 28, 31, 32, 33, 34, 35, 36, 37, 39, 40, 41, 43, 44, 45, 46, 47, 48 | Not located | see islands.json | ⚠️ | |

Diffuser and floor showed no test paint. Wings and endplates are carbon in the template but take paint.
