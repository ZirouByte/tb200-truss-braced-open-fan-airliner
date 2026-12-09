# HURON TB-200: truss-braced, open-fan single-aisle concept (CONCEPT-NSA-002)

![Sheet 1](TB200_Sheet1_General_Arrangement.png)

Full drawing set: [PDF, 2 sheets](TB200_Concept_Drawings.pdf). 3D preview: [STL](TB200_preview.stl) (GitHub shows it in the browser).

## Background

This is a general arrangement for a ~200-seat single-aisle airliner, the kind of aircraft that could replace today's 200-seat narrowbodies in the late 2030s. It combines two ideas that NASA and the engine programs have been studying separately: a transonic truss-braced wing and an open-fan (unducted) engine.

The two fit together well. An open fan needs a big rotor, about 4 m across here, and you can't hang that under a low wing without running out of ground clearance. A high wing fixes that, and once the wing is high you can brace it with a strut, which lets it be much longer and thinner (aspect ratio 18.4). Folding tips bring the 48 m span down to 35.9 m so it still fits a Code C gate.

## Main numbers (my estimates)

| | TB-200 | Current 200-seat single-aisle (public data) |
|---|---|---|
| Seats, 2-class / max | 202 (16 J + 186 Y at 31 in) / 240 | 180-206 / 244 |
| Span | 48.0 m, 35.9 m folded | 35.80 m |
| Wing area / aspect ratio / sweep | 125 m² / 18.4 / 16° | 122.4 m² / about 10.5 / 25° |
| MTOW | 86.0 t | 97.0 t |
| Design range | 3,500 nm | 4,000 nm (long-range version) |
| Engines | 2 geared open fans, 4.0 m rotor, ~29,000 lbf | 2 turbofans, 78-81 in fan |
| Fuel per seat | about 28% lower | baseline |

## Where the fuel number comes from

I multiplied four factors instead of adding them: 0.80 for the open fan and new core (the >20% improvement published as the target for open-fan engines), 0.92 for the truss-braced wing (NASA's independent estimate was 5-11%), 1.025 as a penalty for installation (shielding, pylon), and 0.96 for other airframe improvements. That gives 0.724, or 27.6% less fuel per seat.

As a cross-check I ran a Breguet range calculation for both aircraft with the same 20 t payload over 3,500 nm, using L/D 21 vs 18 and installed TSFC 0.47 vs 0.54 lb/lbf·h. That gives 15.3 t vs 21.8 t of trip fuel, about 30% less. Both numbers depend heavily on those assumptions.

## Checks from the geometry

- Tip-back angle 27°, nose-gear load 9-11% of weight. I had to move the main gear aft to x = 25.0 m so it sits behind the aft CG.
- Tailstrike angle 9.3°, rotor tip 1.70 m off the ground, 30° of bank before a rotor strike, 14° before a wingtip strike.
- Wing loading 688 kg/m² (792 for the reference aircraft), T/W 0.31, approach speed about 139 kt.
- Four pairs of floor-level exits (Type C, A, C, A) rated for 330 passengers against 240 max seats.

## Sheet 2

Sheet 2 has a schematic half-section of a geared open-fan engine, with each major part family (combustor/diffuser case, turbine cases and frames, seals, disks, airfoils, gearbox housings, pitch-change hub) listed with the way it's usually made or repaired. It also covers the engine installation (rotor clearance, the blade-release shield zone, where the strut meets the pylon), the cabin layout, and the folding wingtip. The combustor/diffuser case is where the DED boss idea from [in718-ded-boss-engine-case](https://github.com/YOUR-USERNAME/in718-ded-boss-engine-case) would apply.

## Biggest risks

- Strut flutter and gust loads. NASA's truss-braced X-plane flight demo was paused in 2025.
- Open-fan noise and blade-release certification, since there's no containment case.
- Aerodynamics where the strut, pylon and exhaust meet.

If the open fan doesn't work out, a ducted geared turbofan with very high bypass ratio could go on the same hardpoints.

## Files

- `TB200_Sheet1_General_Arrangement.png`: plan, side and front views (1:200) with fuselage stations, hidden-line isometric, Detail A (strut-to-fuselage attachment, 1:30), comparison table, notes, abbreviations
- `TB200_Sheet2_Engine_Components_Cabin.png`: engine half-section and part table, installation detail, cabin, folding tip, mission and ground checks
- `TB200_Concept_Drawings.pdf`: both sheets, ANSI D (34 x 22 in)
- `TB200_preview.stl`: rough mesh for the GitHub 3D viewer (meters), not a CAD model

The sheets were drawn with a Python script (matplotlib) instead of a CAD package, so the geometry and the checks above all come from one set of numbers.

## References

- NASA independent assessment of the transonic truss-braced wing (ICAS 2024): [NTRS](https://ntrs.nasa.gov/api/citations/20240007120/downloads/ICAS-2024-TTBW-Paper-20240606.pdf?attachment=true)
- NASA TTBW airport compatibility study (2025): [NTRS](https://ntrs.nasa.gov/api/citations/20250002858/downloads/NASA-TM-20250002858.pdf?attachment=true)
- NASA SUGAR (Subsonic Ultra Green Aircraft Research) Phase IV final report, NASA/CR-20220016017: [NTRS](https://ntrs.nasa.gov/api/citations/20220016017/downloads/NASA-CR-20220016017%20Volume%201.pdf)
- EASA NPA 2015-22, open-rotor engine and installation rules: [EASA](https://www.easa.europa.eu/system/files/dfu/NPA%202015-22.pdf)

Portfolio concept made from public information only. All values are my estimates. Published engine-program figures like the >20% are targets, not airline results. Not for manufacture or certification. No export-controlled data.
