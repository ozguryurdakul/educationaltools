# Educational Tools

Web-based tools for **structural engineering education**: confined concrete, moment–curvature and N–M interaction of reinforced concrete sections, properties of composite cross-sections, and linear analysis of plane frames, developed at the Faculty of Transport Engineering, University of Pardubice. Each tool is a single HTML file that runs in any modern web browser and needs no installation. All data stay on the user's computer; nothing is uploaded.

| Item | Details |
|---|---|
| **Current versions** | Mander Moment–Curvature N–M 1.0, Composite Section Analyzer 1.3, 2D Frame Analysis 4.0 |
| **Author** | doc. Ing. Özgür Yurdakul, Ph.D. — Faculty of Transport Engineering, University of Pardubice |
| **Owner** | University of Pardubice, Czech Republic |
| **Licence** | [MIT License](LICENSE) — © 2026 University of Pardubice |
| **Funding** | Technology Agency of the Czech Republic (TA ČR), SIGMA Programme, M.ERA-NET Cofund — project No. TQ05000005 |

## Tools

| Tool | Version | Open | Video guide | User Guide | Technical Documentation | Verification Report |
|---|---|---|---|---|---|---|
| **Mander Moment–Curvature N–M** | 1.0 | [▶ Open](https://ozguryurdakul.github.io/educationaltools/Mander_MomentCurvature_NM.html) | [🎬 Watch (3:54)](https://ozguryurdakul.github.io/educationaltools/Mander_MomentCurvature_NM_VideoGuide.mp4) | [PDF](Mander_MomentCurvature_NM_UserGuide.pdf) | [PDF](Mander_MomentCurvature_NM_TechnicalDocumentation.pdf) | [PDF](Mander_MomentCurvature_NM_VerificationReport.pdf) |
| **Composite Section Analyzer** | 1.3 | [▶ Open](https://ozguryurdakul.github.io/educationaltools/CompositeSectionGUI.html) | — | — | — | — |
| **2D Frame Analysis** | 4.0 | [▶ Open](https://ozguryurdakul.github.io/educationaltools/FrameAnalysisGUI.html) | — | — | — | — |

## Video guides

A short screen recording shows how to use the tool:

- **Mander Moment–Curvature N–M** — [watch online](https://ozguryurdakul.github.io/educationaltools/Mander_MomentCurvature_NM_VideoGuide.mp4) (3:54) · [file in the repository](Mander_MomentCurvature_NM_VideoGuide.mp4)

*Watch online* plays the video in the browser. The repository file can be downloaded with the download button on its page.

### Mander Moment–Curvature N–M

Computes the **confined concrete** model of Mander, Priestley and Park (1988), the **moment–curvature** response and the **N–M interaction diagram** of reinforced concrete sections.

- **Sections:**
  - **rectangular**, with any number of bar lines, cross-ties and vertical ties;
  - **circular**, with hoops or a spiral.

  A live cross-section drawing shows the restrained bars and the arching (ineffectively confined) zones. A vertical tie is only allowed where a bar exists at both of its ends.
- **Confinement:** confinement effectiveness kₑ, effective lateral confining pressures, confined strength f′cc from the five-parameter failure surface, and the confined and unconfined stress–strain curves.
- **Confined ultimate strain εcu,c:** Priestley et al. (1996), Mander's energy balance, or a user value.
- **Reinforcement:** elastic–perfectly plastic, bilinear hardening or Mander (1984).
- **Moment–curvature:** fibre section under constant axial load. Gives first yield, nominal moment, idealised yield curvature, ultimate curvature, curvature ductility, and the reason for failure (Priestley, Calvi & Kowalsky 2007).
- **N–M interaction:** for both bending directions, by one of three methods, or all three compared:
  - from repeated moment–curvature analyses (Mmax, Mn, M′y);
  - by strain compatibility;
  - by the EN 1992-1-1 design method.

  The balance point and the moment at the applied axial load are reported.
- **Charts and exports:** cross-section, material curves, M–φ and N–M plots; Save / Open Project (JSON); Excel workbook, JSON results and PNG figures. The cross-section updates as you type; all calculations run when **COMPUTE** is pressed.
- **Verification:** agrees with the reference MATLAB implementation (`Mander_MomentCurvature_NM_GUI.m` v1.0) to machine precision for seven benchmark sections: better than 1.1 × 10⁻¹⁵ (relative) for the moment–curvature curves and 3.8 × 10⁻¹⁵ for the N–M diagram. It was validated against XTRACT: with matched material inputs, the moment–curvature curves differ by 0.2–2.6 % on average and by at most 7.7 % of the peak moment.

### Composite Section Analyzer

Computes the geometric properties of cross-sections built from several parts.

- **Parts:**
  - standard shapes: rectangle, hollow rectangle, circle, hollow circle, semicircle, right triangle, T-section;
  - steel profiles: I / IPE / HEA / HEB, U / UPN, equal and unequal L angles;
  - custom polygons from a coordinate table.

  Each part is added (+1) or removed as a void (−1).
- **Results:** area, centroid, moments of inertia Ix, Iy, Ixy, principal moments and principal axis angle, radii of gyration and section moduli; Mohr's circle of the moments of inertia.
- **Projects:** save and load; built-in example.
- **Units:** mm, mm², mm³, mm⁴.

### 2D Frame Analysis

Linear-elastic static analysis of plane frames by the **direct stiffness method**.

- **Model:**
  - nodes, elements, material and section properties;
  - supports, fixed or free in Dx, Dy and Rz;
  - member end releases: hinge at i, hinge at j, both hinged.
- **Loads:**
  - nodal loads;
  - member point forces and point moments;
  - uniform loads, over the full span or part of it: perpendicular to the member, or vertical per length along the member or per horizontal projection;
  - triangular loads.
- **Results:** deformed shape, axial force, shear force and bending moment diagrams, and reactions.
- **Matrices, for teaching:** element stiffness and transformation matrices, the structural stiffness matrix and the force vectors.
- **Other:** printable report; save and load projects.
- **Units:** kN, m, kN·m.

The Mander Moment–Curvature N–M tool has a **? Help** button that opens its documentation.

## Getting started

- **Online:** open a tool with the links above.
- **Offline:** download the tool's `.html` file and open it in a web browser. All calculations work offline; the charts and the Excel export load their libraries from the internet.
- **Example:** the Mander Moment–Curvature N–M tool opens with a computed example (rectangular 300 × 500 mm column, N = 450 kN), which is also the worked example of its User Guide.
- **Video guide:** for a quick start, watch the video guide (see above).

The User Guide describes the purpose, users, inputs, outputs, functions, constraints and a worked example. The Technical Documentation describes the methods, formulas and numerical algorithms. The Verification Report gives the benchmarks, reference solutions, tolerances and results.

## Repository contents

```
Mander_MomentCurvature_NM.html                          Mander Moment–Curvature N–M (single self-contained file)
Mander_MomentCurvature_NM_UserGuide.pdf
Mander_MomentCurvature_NM_TechnicalDocumentation.pdf
Mander_MomentCurvature_NM_VerificationReport.pdf
Mander_MomentCurvature_NM_VideoGuide.mp4                video guide (3:54)
CompositeSectionGUI.html                                Composite Section Analyzer (single self-contained file)
FrameAnalysisGUI.html                                   2D Frame Analysis (single self-contained file)
docs/                                                   LaTeX sources, figures and verification scripts of the Mander documents
RELEASE_NOTES.md                                        release notes of all tools
CITATION.cff                                            citation metadata ("Cite this repository")
README.md                                               this file
LICENSE                                                 MIT License
```

The changes in each version are listed in [RELEASE_NOTES.md](RELEASE_NOTES.md).

## How to cite

**The collection** (also available through *Cite this repository* on GitHub):

> Yurdakul, Özgür (2026). *Educational Tools: Web-based tools for structural engineering education*. Faculty of Transport Engineering, University of Pardubice. <https://github.com/ozguryurdakul/educationaltools>

**A single tool:**

> Yurdakul, Özgür (2026). *Mander_MomentCurvature_NM: A web-based confined concrete, moment–curvature and N–M interaction tool* (version 1.0). Faculty of Transport Engineering, University of Pardubice. <https://ozguryurdakul.github.io/educationaltools/Mander_MomentCurvature_NM.html>

> Yurdakul, Özgür (2026). *CompositeSectionGUI: A web-based composite cross-section analyzer* (version 1.3). Faculty of Transport Engineering, University of Pardubice. <https://ozguryurdakul.github.io/educationaltools/CompositeSectionGUI.html>

> Yurdakul, Özgür (2026). *FrameAnalysisGUI: A web-based 2D frame analysis tool (DSM)* (version 4.0). Faculty of Transport Engineering, University of Pardubice. <https://ozguryurdakul.github.io/educationaltools/FrameAnalysisGUI.html>

The citations of the User Guide and the Technical Documentation are given in the User Guide and in the tool's Help panel.

## Acknowledgement

These tools were developed within the framework of a project co-financed from the state budget by the **Technology Agency of the Czech Republic** under the **SIGMA Programme** within the **M.ERA-NET Cofund**, project No. **TQ05000005**.

## Licence

Released under the [MIT License](LICENSE). © 2026 University of Pardubice.

The software is provided "as is", without warranty of any kind. Users are responsible for checking that the results are appropriate for their application.

## Support

Questions and error reports: [GitHub Issues](https://github.com/ozguryurdakul/educationaltools/issues).
