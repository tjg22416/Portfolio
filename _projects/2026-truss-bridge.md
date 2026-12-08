---
layout: project
title: Pedestrian Truss Bridge
description: Lightweight aluminum Pratt truss for a 12 m pedestrian bridge (ENGRD 2020 Portfolio Problem)
technologies:
  - Hand calculations
  - Microsoft Excel
  - Unit-load method
featured: true
image: /assets/images/truss-geometry.jpg
imagealt: Six-panel Pratt truss, 12 m span and 2 m tall, with joints labeled L0 to L6 and U1 to U5
---

## Executive Summary

The Ithaca community needs a lightweight pedestrian bridge across a 12 m gorge. I designed a six-panel Pratt truss, 2.0 m tall, made of 6061-T6 aluminum round tubes. Each truss weighs **26.04 kg**, so the two-truss structure weighs **52.1 kg**. With self-weight included, the design has a minimum factor of safety of **2.11** (required: 2.0) and a midspan deflection of **18.1 mm** (allowed: 25 mm).

## Design Requirements

| Parameter | Requirement |
|---|---|
| Span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Pedestrian load | 30 kN, uniformly distributed |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Supports | Pin and roller |
| Configuration | Planar, pin-jointed, rigid, symmetric |

## Assumptions

1. The deck sits on floor beams that span between the two trusses at every bottom panel point. Load reaches each truss only at its bottom joints, so every member is a pure two-force member.
2. Lateral bracing between the trusses at each panel point prevents out-of-plane joint movement, so each compression member's effective length is its own length ($$L_e = L$$, pinned ends).
3. The deck, floor beams and bracing are not part of the truss mass. Only truss member self-weight is included, lumped at the bottom joints.

## Load Path

The load travels from the deck to the floor beams to the trusses. Spreading the 30 kN over the deck gives

$$q = \frac{W}{L\,b} = \frac{30\text{ kN}}{(12\text{ m})(2\text{ m})} = 1.25\text{ kN/m}^2, \qquad w_d = q\,b = 2.5\text{ kN/m}$$

![Plan view of deck panels on floor beams between the two trusses]({{ "/assets/images/truss-load-path.jpg" | relative_url }})

FBDs of a deck panel and a floor beam show that an interior floor beam delivers $$P = w_d\,p/2$$ to each truss, and an end floor beam delivers $$P/2$$. With panel length $$p = 2$$ m, $$P = 2.5$$ kN, and each truss carries 15 kN.

![Free-body diagrams of a deck panel and interior and end floor beams]({{ "/assets/images/truss-floor-beam-fbd.jpg" | relative_url }})

## Choosing the Truss Type

The web members carry the shear. Compression members can buckle, and Euler's formula ($$P_{cr} = \pi^2 EI/L^2$$) shows that buckling capacity falls with $$1/L^2$$. The diagonals are the longest web members, so I wanted them in tension. Cutting a section through each truss type shows that a Pratt truss puts its diagonals in tension ($$F_d = V/\sin\theta$$), while a Howe truss puts them in compression. **I chose a Pratt truss.**

![Section FBDs comparing diagonal forces in Pratt and Howe trusses]({{ "/assets/images/truss-pratt-vs-howe.jpg" | relative_url }})

## Choosing Height and Panel Count

- **Taller trusses** have smaller chord forces ($$F_{chord} \approx M_{max}/h$$), but longer verticals, diagonals and end posts. The compression verticals need $$I$$ that grows with $$h^2$$.
- **More panels** shorten the top chord members so they need less $$I$$, but add more verticals and diagonals.

To find the best balance, I built a spreadsheet that sizes every member group for each combination of height and panel count and picks the lightest tube that meets FS ≥ 2.

| h (m) | Panels | Top chord | End posts | Verticals | Mass per truss (kg) | Rank |
|---|---|---|---|---|---|---|
| 2.0 | 4 | 70 × 2.5 | 76 × 3 | 25 × 1.5 | 29.52 | 3 |
| **2.0** | **6** | **60 × 2** | **63.5 × 2.5** | **32 × 1.5** | **26.04** | **1** |
| 2.0 | 8 | 48 × 2 | 60 × 2 | 40 × 1.5 | 26.87 | 2 |
| 2.5 | 4 | 70 × 2.5 | 76 × 3 | 25 × 1.5 | 31.26 | 5 |
| 2.5 | 6 | 55 × 2 | 70 × 2.5 | 38 × 1.5 | 29.58 | 4 |
| 2.5 | 8 | 45 × 2 | 63.5 × 2.5 | 45 × 2 | 35.69 | 8 |
| 3.0 | 4 | 63.5 × 2.5 | 76 × 3 | 25 × 1.5 | 32.34 | 6 |
| 3.0 | 6 | 55 × 2 | 70 × 2.5 | 40 × 1.5 | 32.76 | 7 |
| 3.0 | 8 | 42 × 2 | 70 × 2.5 | 48 × 2 | 41.70 | 9 |

[Download the comparison spreadsheet]({{ "/assets/files/truss-geometry-comparison.xlsx" | relative_url }})

The shortest allowed height won every time: the savings on the chords didn't make up for the longer web members and end posts. Four panels lost because the 3 m top chord members and long end posts needed heavy tubes to resist buckling. Eight panels lost because the extra members added more weight than the shorter top chord saved. **Final geometry: h = 2.0 m, six 2.0 m panels, 45° diagonals.**

![Final truss geometry with joints labeled]({{ "/assets/images/truss-geometry.jpg" | relative_url }})

**Rigidity check:** $$m + r = 21 + 3 = 24 = 2j$$ with 12 joints, so the truss is rigid and statically determinate. The design is symmetric about the L3–U3 centerline. A pin at one end and a roller at the other lets the truss expand and contract with temperature without building up horizontal force.

## Material Selection

| Property | 6061-T6 Aluminum | A36 Steel |
|---|---|---|
| E | 69 GPa | 200 GPa |
| σ<sub>y</sub> | 276 MPa | 250 MPa |
| ρ | 2700 kg/m³ | 7850 kg/m³ |
| σ<sub>y</sub>/ρ (strength per mass) | 0.102 | 0.032 |
| E/ρ (stiffness per mass) | 25.6 | 25.5 |

Aluminum has about 3× the strength per unit mass of steel, so tension members come out about a third as heavy. For compression members, the two metals tie on stiffness per unit mass. **I chose 6061-T6 aluminum.**

All members are round tubes, which have the same $$I$$ in every direction, so in-plane and out-of-plane buckling give the same check:

$$A = \frac{\pi}{4}(D^2 - d^2), \qquad I = \frac{\pi}{64}(D^4 - d^4), \qquad d = D - 2t$$

I limited tubes to $$D/t \le 30$$ so the walls aren't thin enough to dent or crumple, and I set 25 × 1.5 mm as the smallest tube anywhere.

## Member Force Analysis

I solved the reactions from the full-truss FBD ($$A_y = G_y = 3P = 7.5$$ kN), then used the method of joints from L0 to the centerline and mirrored the results.

![Free-body diagram of the full truss with joint loads and reactions]({{ "/assets/images/truss-fbd.jpg" | relative_url }})

![Example joint free-body diagrams]({{ "/assets/images/truss-joint-fbds.jpg" | relative_url }})

## Member Sizing and Strength Check

Members in tension are sized for yield, and members in compression for Euler buckling:

$$\text{Tension: } A_{req} = \frac{FS \cdot F}{\sigma_y} \qquad\qquad \text{Compression: } I_{req} = \frac{FS \cdot F \, L_e^2}{\pi^2 E}$$

After sizing, I added self-weight. The truss weighs 255.5 N, which works out to 42.6 N at each interior bottom joint, so the joint load becomes $$P_{tot} = 2542.6$$ N. Then I re-checked every member:

| Member (mirror) | Force, pedestrians only (kN) | Force with self-weight (kN) | Tube (mm) | Check | FS |
|---|---|---|---|---|---|
| L0L1, L1L2 (L4L5, L5L6) | 6.25 T | 6.36 T | 25 × 1.5 | Yield | 4.81 |
| L2L3 (L3L4) | 10.00 T | 10.17 T | 25 × 1.5 | Yield | 3.01 |
| U1U2 (U4U5) | 10.00 C | 10.17 C | 60 × 2.0 | Buckling | 2.57 |
| U2U3 (U3U4) | 11.25 C | 11.44 C | 60 × 2.0 | Buckling | 2.28 |
| L0U1 (L6U5), end posts | 8.84 C | 8.99 C | 63.5 × 2.5 | Buckling | **2.11** |
| U1L1 (U5L5) | 2.50 T | 2.54 T | 32 × 1.5 | Yield | 15.6 |
| U2L2 (U4L4) | 1.25 C | 1.27 C | 32 × 1.5 | Buckling | 2.24 |
| U3L3 | 0 | 0 | 32 × 1.5 | — | — |
| U1L2 (U5L4) | 5.30 T | 5.39 T | 25 × 1.5 | Yield | 5.67 |
| U2L3 (U4L3) | 1.77 T | 1.80 T | 25 × 1.5 | Yield | 17.0 |

**Minimum FS = 2.11 ≥ 2.0** ✓. The end posts govern.

## Vertical Deflection (Unit-Load Method)

To find the midspan deflection, I applied a 1 N virtual load at L3, found the virtual member forces $$u_i$$ using the method of joints, and summed over all members:

$$1 \cdot \Delta = \sum_i \frac{u_i \, N_i \, L_i}{E A_i}$$

![Truss with a 1 N unit load at midspan joint L3]({{ "/assets/images/truss-unit-load.jpg" | relative_url }})

| Member (count) | N (N) | u | L (m) | uNL/EA (mm) |
|---|---|---|---|---|
| L0L1 (×2) | 6357 | 0.5 | 2.0 | 0.832 |
| L1L2 (×2) | 6357 | 0.5 | 2.0 | 0.832 |
| L2L3 (×2) | 10170 | 1.0 | 2.0 | 2.662 |
| U1U2 (×2) | −10170 | −1.0 | 2.0 | 0.809 |
| U2U3 (×2) | −11442 | −1.5 | 2.0 | 1.365 |
| L0U1 (×2) | −8989 | −0.7071 | 2.828 | 0.544 |
| U1L1 (×2) | 2543 | 0 | 2.0 | 0 |
| U2L2 (×2) | −1271 | −0.5 | 2.0 | 0.128 |
| U3L3 (×1) | 0 | 0 | 2.0 | 0 |
| U1L2 (×2) | 5394 | 0.7071 | 2.828 | 1.412 |
| U2L3 (×2) | 1798 | 0.7071 | 2.828 | 0.471 |

$$\Delta_{max} = 18.1 \text{ mm} \le 25 \text{ mm} \; ✓$$

## Total Mass

Using $$m = \rho A L$$:

| Group | Tube (mm) | A (mm²) | Total length (m) | Mass (kg) |
|---|---|---|---|---|
| Bottom chord (6) | 25 × 1.5 | 110.7 | 12.0 | 3.59 |
| Diagonals (4) | 25 × 1.5 | 110.7 | 11.31 | 3.38 |
| Top chord (4) | 60 × 2.0 | 364.4 | 8.0 | 7.87 |
| End posts (2) | 63.5 × 2.5 | 479.1 | 5.66 | 7.32 |
| Verticals (5) | 32 × 1.5 | 143.7 | 10.0 | 3.88 |
| **One truss** | | | | **26.04** |
| **Bridge (2 trusses)** | | | | **52.1** |

## Final Design

![Dimensioned final design drawing]({{ "/assets/images/truss-final-drawing.jpg" | relative_url }})

| Item | Specification |
|---|---|
| Truss type | Pratt, 6 panels × 2.0 m, h = 2.0 m |
| Material | 6061-T6 aluminum round tube |
| Bottom chord / diagonals | 25 × 1.5 mm |
| Top chord | 60 × 2.0 mm |
| End posts | 63.5 × 2.5 mm |
| Verticals | 32 × 1.5 mm |
| Mass | 26.04 kg per truss, 52.1 kg total |
| Minimum FS | 2.11 (end post buckling) |
| Max deflection | 18.1 mm ≤ 25 mm |
| Rigid and determinate | m + r = 24 = 2j |

## Recommendations

- **Connections:** welding 6061-T6 greatly reduces its strength near the weld, so the joints should be bolted gusset plates, or the members would need to be re-checked at the reduced strength.
- **Top lateral bracing:** the $$L_e = L$$ assumption depends on bracing between the top chords. At h = 2.0 m, that bracing sits at about head height, so a real bridge may need to trade some weight for a taller truss and better headroom.
- **Margin:** the end posts govern at FS = 2.11. Bumping them up one tube size would add margin for little extra weight.

## Supporting Work

- [Full hand calculations (PDF)]({{ "/assets/files/truss-hand-calcs.pdf" | relative_url }})
- [Geometry comparison spreadsheet (Excel)]({{ "/assets/files/truss-geometry-comparison.xlsx" | relative_url }})

<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>