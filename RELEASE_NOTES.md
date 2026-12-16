# Release Notes — Educational Tools

Repository: <https://github.com/ozguryurdakul/educationaltools>
Licence: MIT · © 2026 University of Pardubice

---

## Mander Moment–Curvature N–M (Mander_MomentCurvature_NM)

### v1.0 — 2026-12-16

Web application: <https://ozguryurdakul.github.io/educationaltools/Mander_MomentCurvature_NM.html>

First public release.

#### New
- **Confined concrete** after Mander, Priestley and Park (1988):
  - confinement effectiveness k<sub>e</sub> from the clear spacings between restrained bars;
  - lateral confining pressures;
  - f'<sub>cc</sub> from the five-parameter failure surface;
  - confined and unconfined stress–strain curves.
- **Confined ultimate strain**: Priestley et al. (1996), Mander energy balance, or a user value.
- **Reinforcement models**: elastic–perfectly plastic, bilinear hardening, Mander (1984).
- **Sections**:
  - rectangular, with any number of bar lines, cross-ties at middle lines and vertical ties;
  - circular, with hoops or a spiral and groups of bars.
- **Moment–curvature** of the fibre section under constant axial load, with key points:
  - first yield, nominal moment, idealised yield curvature, ultimate curvature;
  - curvature ductility;
  - the reason for failure.
- **N–M interaction**, for both bending directions:
  - from repeated moment–curvature analyses (M<sub>max</sub>, M<sub>n</sub>, M'<sub>y</sub>);
  - by strain compatibility;
  - by the EN 1992-1-1 design method;
  - or all three compared.
- **Live cross-section drawing**: restrained bars and arching zones update as the inputs are typed. The calculation itself runs only on **COMPUTE**, and changed inputs are marked until then.
- **Vertical-tie rule**: a tie can only be placed where a top-line bar has a bottom-line bar below it.
- **Save / Open Project** (JSON).
- **Exports**: Excel workbook (inputs, results, material curves, M–φ, N–M), JSON results, PNG figures.
- **Help button** in the header, with links to the User Guide and the Technical Documentation and how to cite them.
- **Documentation** (PDF, repository root):
  - [User Guide](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_UserGuide.pdf);
  - [Technical Documentation](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_TechnicalDocumentation.pdf);
  - [Verification Report](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_VerificationReport.pdf).

  The LaTeX sources and the verification scripts are in `docs/Mander_MomentCurvature_NM`.

#### Changed (before release)
- Licence: **MIT**; the footer reads **© 2026 University of Pardubice · MIT License**.
- Acknowledgement now includes project No. **TQ05000005**.

#### Verification
**Reference implementation.** The engine agrees with the reference MATLAB implementation (`Mander_MomentCurvature_NM_GUI.m` v1.0) to machine precision:
- moment–curvature: ≤ 1.1 × 10⁻¹⁵ for seven benchmark sections;
- N–M diagram: ≤ 3.8 × 10⁻¹⁵.

**XTRACT.** The results were validated against XTRACT. With matched material inputs, the mean difference of the moment–curvature curves is 0.2–2.6 %, and the maximum is 7.7 % of the peak moment. All 15 numerical checks pass.

See the [Verification Report](https://github.com/ozguryurdakul/educationaltools/blob/main/Mander_MomentCurvature_NM_VerificationReport.pdf).

---

## Composite Section Analyzer (CompositeSectionGUI)

### v1.3 — current release

Web application: <https://ozguryurdakul.github.io/educationaltools/CompositeSectionGUI.html>

#### Contents
- Composite sections built from:
  - standard shapes: rectangle, hollow rectangle, circle, hollow circle, semicircle, right triangle, T-section;
  - steel profiles: I / IPE / HEA / HEB, U / UPN, equal and unequal L angles;
  - custom polygons.

  Each part is added (+1) or removed as a void (−1).
- Area, centroid, I<sub>x</sub>, I<sub>y</sub>, I<sub>xy</sub>, principal moments of inertia and principal axis angle, radii of gyration, section moduli.
- Mohr's circle of the moments of inertia.
- Save and load projects; projects saved with v1.2 are read correctly.
- Built-in example.

#### Licence
MIT License, © 2026 University of Pardubice (this repository's `LICENSE`).

---

## 2D Frame Analysis (FrameAnalysisGUI)

### v4.0 — current release

Web application: <https://ozguryurdakul.github.io/educationaltools/FrameAnalysisGUI.html>

#### Contents
- Linear-elastic static analysis of plane frames by the direct stiffness method.
- Model:
  - nodes and elements;
  - material and section properties;
  - supports, fixed or free in D<sub>x</sub>, D<sub>y</sub> and R<sub>z</sub>;
  - member end releases (hinge at i, hinge at j, both hinged).
- Loads:
  - nodal loads;
  - member point forces and moments;
  - uniform loads (perpendicular, or vertical along the member or per horizontal projection, over the full or a partial span);
  - triangular loads.
- Results:
  - deformed shape;
  - axial force, shear force and bending moment diagrams;
  - reactions.
- Matrices for teaching: local and global element stiffness matrices, transformation matrices, the structural stiffness matrix, fixed-end force and nodal force vectors.
- Printable report.
- Save and load projects.

#### Licence
MIT License, © 2026 University of Pardubice (this repository's `LICENSE`).

---

### Funding
Technology Agency of the Czech Republic (TA ČR), SIGMA Programme, M.ERA-NET Cofund, project No. TQ05000005.
