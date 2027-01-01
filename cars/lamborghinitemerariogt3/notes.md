# Lamborghini Temerario GT3: what works, what doesn't

- The rear quarter is drawn 95 px too far back and 30 px too low. `[sides.*].louver` points at it, so `side_polyline` stripes continue on it.
- C-pillars and engine cover are drawn far forward of their place on the car; `[[fixups]]` gives them the colour from there.
- Of the two hood number fields in the template only the one in the middle (x 172-240) is used by the sim.
