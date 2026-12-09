# HURON TB-200 — Truss-Braced, Open-Fan Single-Aisle Airliner (Concept GA, `CONCEPT-NSA-002`)

![Sheet 1 — general arrangement](TB200_Sheet1_General_Arrangement.png)

**[Download the full-resolution vector PDF (2 sheets)](TB200_Concept_Drawings.pdf)** · **[3D preview (STL)](TB200_preview.stl)**

## What this is
A conceptual general arrangement for a ~200-seat single-aisle airliner aimed at entry into service in the late 2030s. It pairs a **transonic truss-braced high wing (AR 18.4) with folding tips** and **two geared open-fan engines (Ø4.0 m rotor)**. The high wing is what makes a 4 m open rotor installable with ground clearance, and the strut lets the wing be long and thin.

## Key numbers (concept estimates)

| | HURON TB-200 | Today's ~200-seat single-aisle (public data) |
|---|---|---|
| Seats, 2-class / max | 202 (16 J + 186 Y at 31 in) / 240 | 180–206 / 244 |
| Span | 48.0 m in flight, 35.9 m folded (ICAO Code C) | 35.80 m |
| Wing area / aspect ratio / sweep | 125 m² / 18.4 / 16° | 122.4 m² / ≈10.5 / 25° |
| MTOW | 86.0 t | 97.0 t |
| Design range | 3,500 nm | 4,000 nm (long-range version) |
| Engines | 2 × geared open fan, Ø4.0 m, ~29,000 lbf, BPR 60+ | 2 × current turbofans, 78–81 in fan, BPR 11–12 |
| Fuel per seat | **−27.6%** build-up (range −22 to −33%); Breguet check −29.6% | baseline |

## How the fuel number is built
Steps multiply, not add: open fan + core (×0.80, the >20% improvement published as the target for open-fan engine programs) × truss-braced wing (×0.92, NASA's independent 5–11%) × installation penalties (×1.025) × other airframe technology (×0.96) = 0.724. A separate Breguet range check (assumed L/D 21 vs 18, installed TSFC 0.47 vs 0.54, same 20 t payload over 3,500 nm) gives 15.3 t vs 21.8 t trip fuel.

## Checks computed from the drawing geometry
- Tip-back angle 27°, nose-gear load 9–11% (main gear moved aft to x = 25.0 m to sit behind the aft CG)
- Tailstrike 9.3°, rotor-tip ground clearance 1.70 m, bank angle to rotor strike 30°, wingtip strike 14°
- Wing loading 688 kg/m² (reference aircraft 792), T/W 0.31, Vref ≈ 139 kt
- Exits: 4 floor-level pairs (Type C, A, C, A) rated 330 passengers vs 240 max seats

## Sheet 2: engine, supply chain and cabin
A schematic half-section of a geared open-fan engine. Each major part family is mapped to the process route the engine-component supply chain uses for it today: combustor/diffuser case, turbine cases and frames, seals, disks, airfoils, gearbox housings and the pitch-change hub. Each family is marked as made or repaired today, new opportunity or OEM-proprietary. The sheet also covers the engine installation (rotor clearance, blade-release shield zone, strut-to-pylon junction), the cabin layout with code-counted seats, and the folding wingtip. The combustor/diffuser case is where the DED-boss concept from [`in718-ded-boss-engine-case`](https://github.com/YOUR-USERNAME/in718-ded-boss-engine-case) would sit.

## Top risks (stated on the drawing)
Strut flutter and gust loads (NASA's truss-braced X-plane flight demonstrator was paused in 2025); open-fan noise and blade-release certification (no containment case); aerodynamics of the strut–pylon–exhaust junction. Fallback: a ducted ultra-high-bypass geared turbofan on the same hardpoints.

## Files
| File | Contents |
|---|---|
| `TB200_Sheet1_General_Arrangement.png` | Plan, side and front views (1:200), isometric, characteristics vs today's single-aisle, fuel build-up chart, notes |
| `TB200_Sheet2_Engine_Components_Cabin.png` | Engine half-section + supply-chain part map, installation detail, cabin layout, folding tip, mission and ground checks |
| `TB200_Concept_Drawings.pdf` | Both sheets as vector PDF (ANSI D, 34 × 22 in) |
| `TB200_preview.stl` | Visual mesh for GitHub's 3D viewer (metres). Not a CAD model |

## Method
Drawn programmatically in Python (matplotlib). Geometry follows published NASA truss-braced-wing studies and public open-fan engine data, and the checks above are computed in code from that geometry.

## Public sources
- NASA independent assessment of the transonic truss-braced wing (ICAS 2024) — [NASA NTRS](https://ntrs.nasa.gov/api/citations/20240007120/downloads/ICAS-2024-TTBW-Paper-20240606.pdf?attachment=true)
- NASA TTBW airport-compatibility study (2025) — [NASA NTRS](https://ntrs.nasa.gov/api/citations/20250002858/downloads/NASA-TM-20250002858.pdf?attachment=true)
- NASA SUGAR (Subsonic Ultra Green Aircraft Research) Phase IV final report, NASA/CR-20220016017 — [NASA NTRS](https://ntrs.nasa.gov/api/citations/20220016017/downloads/NASA-CR-20220016017%20Volume%201.pdf)
- EASA NPA 2015-22, open-rotor engine and installation rules — [EASA](https://www.easa.europa.eu/system/files/dfu/NPA%202015-22.pdf)

## Disclaimer
Concept / portfolio piece built only from public information. All values are representative estimates; published engine-program figures (such as the >20% fuel improvement) are targets, not demonstrated airline results. Not affiliated with or endorsed by any company. No export-controlled data.
