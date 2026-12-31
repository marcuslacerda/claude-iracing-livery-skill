# Ford Mustang GT3: panel map (car_id 185, CarPath `fordmustanggt3`)

Numbering = `islands_map.png` (template px, origin top-left). ✅ = seen in the sim with a labelled grid on every
island, which also shows the reading direction. Offsets are read off screenshots, good to about 10-15 px.

| # | Panel | bbox (x0,y0 – x1,y1) | Conf. | Notes |
|---|-------|----------------------|-------|-------|
| 2 | Left side: door, sill, rear quarter, roof rail (`side_l`) | 644,1302 – 2047,1868 | ✅ | upright; hidden by the front fender ahead of x ~830 |
| 3 | Right side (`side_r`) | 644,179 – 2047,745 | ✅ | upside down, mirror of the left (y' = 2048 - y) |
| 4 | Hood (`hood`) | 345,697 – 963,1350 | ✅ | nose = small x, car left = large y; car length = x - 61 (front) to x - 78 (rear) |
| 22 | Nose edge in front of the hood (`nose_edge`) | 292,770 – 370,1276 | ✅ |  |
| 5 | Roof (`roof`) | 1057,796 – 1496,1253 | ✅ | the hatch is on the car's left (y 1023-1208) |
| 11 | Strip above the windshield (`banner`) | 920,759 – 1055,1287 | ✅ |  |
| 6 | Deck lid (`deck_lid`) | 1488,756 – 1860,1291 | ✅ | x 1747-1790 = the rear-facing drop between the tail lights, x > 1790 = the face with camera and badge; car left = large y |
| 7 | Front bumper (`bumper_front`) | 5,517 – 261,1529 | ✅ | larger x = higher (side height = 1799 - 0.92 x); the ends wrap around the corners |
| 14 | Splitter (`splitter`) | 190,616 – 421,1431 | ✅ | carbon in the template but takes paint; outer edge = small x |
| 12 | Front fender, left (`fender_l`) | 9,1480 – 602,1867 | ✅ | car length = x + 323, height = y - 72 in side px |
| 13 | Front fender, right (`fender_r`) | 9,179 – 602,566 | ✅ | mirror of the left |
| 30 | Panel behind the front wheel, left (`fender_vent_l`) | 6,1668 – 214,1920 | ✅ | car length = x + 661, height = y - 188 |
| 29 | Panel behind the front wheel, right (`fender_vent_r`) | 6,126 – 214,379 | ✅ | mirror of the left |
| 19 | Rear corner below the tail light, left (`corner_l`) | 1781,1540 – 2031,1752 | ✅ | aligned with the side (no offset) |
| 18 | Rear corner below the tail light, right (`corner_r`) | 1781,294 – 2031,506 | ✅ | aligned with the side |
| 10 | Rear bumper (`bumper_rear`) | 1866,666 – 2037,1381 | ✅ | top = small x; the deck lid hides the middle up to x ~1899; number only on the right (y 736-810) |
| 31 | Panel around the plate light (`plate_panel`) | 1976,873 – 2039,1173 | ✅ |  |
| 15 | Rear apron (`rear_apron`) | 993,5 – 2029,138 | ✅ | upright from behind, centreline x = 1511, car left = small x |
| 9 | Rear wing, top face (`wing`) | 617,1879 – 1315,2034 | ✅ | needs rotate 180: trailing edge = small y, car left = large x; mounts at x ~771 and ~1154 |
| 8 | Rear wing, underside and trailing edge (`wing_under`) | 1329,1871 – 2028,2034 | ✅ | needs rotate 180 |
| 36 | Wing endplate, outer left (`endplate_l`) | 1583,1706 – 1744,1798 | ✅ | upright |
| 35 | Wing endplate, outer right (`endplate_r`) | 1583,249 – 1744,341 | ✅ | rotate 180 |
| 38 | Wing endplate, inner left (`endplate_in_l`) | 1592,1598 – 1748,1686 | ✅ |  |
| 37 | Wing endplate, inner right (`endplate_in_r`) | 1592,361 – 1748,449 | ✅ |  |
| 39 | Mirror, left (`mirror_l`) | 1131,1365 – 1297,1456 | ✅ |  |
| 40 | Mirror, right (`mirror_r`) | 1131,584 – 1297,677 | ✅ |  |
| 25 | Hood opening, inner wall left (`hood_vent_l`) | 334,1342 – 738,1444 | ✅ |  |
| 26 | Hood opening, inner wall right (`hood_vent_r`) | 334,603 – 738,705 | ✅ |  |
| 16, 17, 20, 21, 23, 24, 27, 28, 32, 33, 34, 41, 42 | Not located | see islands.json | ⚠️ | |

Diffuser and wing mounts showed no test paint.
