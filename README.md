# Educational Tools

Free, browser-based tools for structural engineering education: confined concrete and moment–curvature analysis of reinforced concrete sections, properties of composite cross-sections, and linear analysis of plane frames. Each tool is a single HTML page that runs entirely in the web browser. Inputs and results stay on your computer, and nothing needs to be installed.

**Web applications:** <https://ozguryurdakul.github.io/educationaltools/>

| Tool | Version | Open | Documentation |
|---|---|---|---|
| **Mander Moment–Curvature N–M** | v1.0 | [Mander_MomentCurvature_NM.html](https://ozguryurdakul.github.io/educationaltools/Mander_MomentCurvature_NM.html) | [User Guide](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_UserGuide.pdf) · [Technical Documentation](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_TechnicalDocumentation.pdf) · [Verification Report](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_VerificationReport.pdf) |
| Composite Section Analyzer | v1.3 | [CompositeSectionGUI.html](https://ozguryurdakul.github.io/educationaltools/CompositeSectionGUI.html) | — |
| 2D Frame Analysis | v4.0 | [FrameAnalysisGUI.html](https://ozguryurdakul.github.io/educationaltools/FrameAnalysisGUI.html) | — |

---

## Mander Moment–Curvature N–M (Mander_MomentCurvature_NM v1.0)

Computes the **confined concrete** model of Mander, Priestley and Park (1988), the **moment–curvature** response and the **N–M interaction diagram** of reinforced concrete sections.

- **Rectangular** sections with hoops, cross-ties and vertical ties, or **circular** sections with hoops or a spiral. A live cross-section drawing shows the restrained bars and the arching zones.
- Confinement effectiveness k<sub>e</sub>, lateral confining pressures, confined strength f'<sub>cc</sub> from the five-parameter failure surface, and the confined stress–strain curve.
- Confined ultimate strain ε<sub>cu,c</sub> after Priestley et al. (1996), by Mander's energy balance, or a user value.
- Reinforcement models: elastic–perfectly plastic, bilinear hardening or Mander (1984).
- Fibre-section **moment–curvature** under constant axial load. Gives first yield, nominal moment, idealised yield curvature, ultimate curvature and curvature ductility (Priestley, Calvi & Kowalsky 2007).
- **N–M interaction** from repeated moment–curvature analyses, by strain compatibility, or by the EN 1992-1-1 design method, for both bending directions. A *Compare all three* option overlays the three methods.
- Save and open projects (JSON); export to Excel, JSON and PNG.

**Inputs:**
- section geometry, cover and bar layout;
- concrete (f<sub>co</sub>, ε<sub>co</sub>, ε<sub>cu</sub>, E<sub>c</sub>);
- longitudinal and transverse steel;
- axial load;
- N–M method and EC2 factors.

**Outputs:**
- confinement parameters and material curves;
- the M–φ curve and its key points;
- N–M curves with the balance point and the moment at the applied axial load.

### Documentation

| Document | Content |
|---|---|
| [User Guide](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_UserGuide.pdf) | Purpose, users, inputs, outputs, functions and constraints, step by step with screenshots |
| [Technical Documentation](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_TechnicalDocumentation.pdf) | Architecture, input processing, equations and algorithms, input validation, data formats, testing and deployment |
| [Verification Report](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_VerificationReport.pdf) | Benchmarks, reference solutions, tolerances and results |

The User Guide and the Technical Documentation are also linked from the **? Help** button in the application. The LaTeX sources, figures and verification scripts are in [`docs/Mander_MomentCurvature_NM`](https://github.com/ozguryurdakul/educationaltools/tree/main/docs/Mander_MomentCurvature_NM).

### Verification

**Reference implementation.** The code agrees with the reference MATLAB implementation (`Mander_MomentCurvature_NM_GUI.m` v1.0) to machine precision for seven benchmark sections:
- moment–curvature: better than 1.1 × 10⁻¹⁵ (relative);
- N–M diagram: better than 3.8 × 10⁻¹⁵.

**Other software.** The results were validated against XTRACT. With matched material inputs, the moment–curvature curves differ by 0.2–2.6 % on average and by at most 7.7 % of the peak moment. See the [Verification Report](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_VerificationReport.pdf).

---

## Composite Section Analyzer (CompositeSectionGUI v1.3)

Computes the geometric properties of cross-sections built from several parts.

- Standard shapes:
  - rectangle and hollow rectangle;
  - circle and hollow circle;
  - semicircle;
  - right triangle;
  - T-section.
- Steel profiles:
  - I / IPE / HEA / HEB;
  - U / UPN channels;
  - equal and unequal L angles.
- Custom polygons from a coordinate table.
- Each part can be added (+1) or removed as a void (−1).
- Area, centroid, moments of inertia I<sub>x</sub>, I<sub>y</sub>, I<sub>xy</sub>, principal moments and principal axis angle, radii of gyration and section moduli.
- Mohr's circle of the moments of inertia.
- Save and load projects; built-in example.

**Units:** mm, mm², mm³, mm⁴.

---

## 2D Frame Analysis (FrameAnalysisGUI v4.0)

Linear-elastic static analysis of plane frames by the **direct stiffness method**.

**Model:**
- nodes, elements, material and section properties;
- supports, fixed or free in D<sub>x</sub>, D<sub>y</sub> and R<sub>z</sub>;
- member end releases: fixed–fixed, hinge at i, hinge at j, both hinged.

**Loads:**
- nodal loads;
- member point forces and point moments;
- uniform loads, over the full span or a part of it: perpendicular to the member, or vertical per length along the member or per horizontal projection;
- triangular loads.

**Results:**
- deformed shape;
- axial force, shear force and bending moment diagrams;
- reactions;
- element stiffness and transformation matrices, the structural stiffness matrix and the load vectors, for teaching.

**Other features:** a printable report, and saving and loading of projects.

**Units:** kN, m, kN·m.

---

## Repository structure

```
Mander_MomentCurvature_NM.html                          Mander Moment–Curvature N–M
CompositeSectionGUI.html                                Composite Section Analyzer
FrameAnalysisGUI.html                                   2D Frame Analysis
Mander_MomentCurvature_NM_UserGuide.pdf                 User Guide (Mander)
Mander_MomentCurvature_NM_TechnicalDocumentation.pdf    Technical Documentation (Mander)
Mander_MomentCurvature_NM_VerificationReport.pdf        Verification Report (Mander)
docs/Mander_MomentCurvature_NM/                         LaTeX sources, figures and verification scripts
README.md                                               This file
RELEASE_NOTES.md                                        Release notes
CITATION.cff                                            Citation metadata
LICENSE                                                 MIT License
```

To run a tool offline, download the HTML file and open it in a web browser. An internet connection is needed once, to load the plotting libraries.

## Authors and owner

- **Author:** Özgür Yurdakul — Faculty of Transport Engineering, University of Pardubice, Czech Republic
- **Owner:** University of Pardubice

## Licence

Released under the [MIT License](https://github.com/ozguryurdakul/educationaltools/blob/main/LICENSE). © 2026 University of Pardubice.

## Funding

This software was developed within the framework of a project co-financed from the state budget by the **Technology Agency of the Czech Republic (TA ČR)** under the **SIGMA Programme** within the **M.ERA-NET Cofund**, project No. **TQ05000005**.

## How to cite

> Yurdakul, Ö. (2026). *Mander_MomentCurvature_NM v1.0: A web-based confined concrete, moment–curvature and N–M interaction tool.* University of Pardubice. https://ozguryurdakul.github.io/educationaltools/Mander_MomentCurvature_NM.html

> Yurdakul, Ö. (2026). *Mander_MomentCurvature_NM v1.0 — User Guide.* University of Pardubice. https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_UserGuide.pdf

> Yurdakul, Ö. (2026). *Mander_MomentCurvature_NM v1.0 — Technical Documentation.* University of Pardubice. https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_TechnicalDocumentation.pdf

> Yurdakul, Ö. (2026). *CompositeSectionGUI v1.3: A web-based composite cross-section analyzer.* University of Pardubice. https://ozguryurdakul.github.io/educationaltools/CompositeSectionGUI.html

> Yurdakul, Ö. (2026). *FrameAnalysisGUI v4.0: A web-based 2D frame analysis tool (DSM).* University of Pardubice. https://ozguryurdakul.github.io/educationaltools/FrameAnalysisGUI.html

## Support

Questions and error reports: [GitHub Issues](https://github.com/ozguryurdakul/educationaltools/issues).
