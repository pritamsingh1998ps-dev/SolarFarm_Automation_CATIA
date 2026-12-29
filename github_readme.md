# Utility-Scale Solar Plant Design Automation (8-Module Suite)

> **The drawing is not the design. Governed 3D engineering data is.**

[![Live Portfolio](https://img.shields.io/badge/Live_Interactive_Portfolio-Launch-0A66C2?style=for-the-badge&logo=githubpages&logoColor=white)](https://pritamsingh1998ps-dev.github.io/SolarFarm_Automation_CATIA/)

![Utility-Scale Solar Plant Design Automation Preview](./og-preview.jpg)

## Overview

This repository hosts the interactive engineering portfolio for an end-to-end **8-module computational design suite** built for utility-scale solar PV plants using **3DEXPERIENCE CATIA xGenerative Design (xGD)** and **Python**. 

The pipeline automates the entire journey from raw, undulating terrain surveys to constructible 3D assemblies, terrain-draped electrical networks, and procurement-ready Excel/CSV Bills of Quantities (BOQs)—eliminating disconnected 2D CAD rework.

🔗 **Explore the Live Interactive Portfolio:** [https://pritamsingh1998ps-dev.github.io/SolarFarm_Automation_CATIA/](https://pritamsingh1998ps-dev.github.io/SolarFarm_Automation_CATIA/)

---

## Validated Run Metrics

| Metric | Validated Output |
| :--- | :--- |
| **Installed Capacity** | `65.348 MWp` |
| **PV Tables Placed** | `3,928` tables across `13` Clusters |
| **Combiner Boxes (CBs)** | `936` CBs (exact 16-string packing) |
| **3D Terrain-Draped Cables** | `282.1 km` (slope-corrected SC / DC / HT) |
| **Cable Trenches & Excavation** | `70.4 km` (`22,366 m³` excavation) |
| **Road Culverts** | `53` automated crossings |
| **Data Handoff Speed** | `1–2 seconds` via decoupled atomic JSON Thin Loader |

---

## The 8-Module Automation Pipeline

1. **Table Positioning & Wind Exposure**
   * Power Copy instantiation with **Full → Half → Quarter** edge-yield recovery.
   * Automated `8h` N–S / E–W wind exposure tagging and live MWp quantification.
2. **Terrain Grading & Piles**
   * Deterministic `±3°` slope compliance window with `1:4` vertical-step continuity.
   * Patch cut/fill earthwork analytics and a wind-coupled **13-type pile matrix**.
3. **3D Table & Foundations (`3DTable`)**
   * Terrain-locked 3D assemblies generating piles, muffs, shuttering, chicken mesh, and rebar.
   * Live export to `Foundation_BOQ.1`.
4. **3D Roads (`Road_Combined`)**
   * Peripheral and internal 3D access corridors with drainage camber crowns and subgrade cut/fill prisms.
   * Automated `Road_BOQ` quantification.
5. **3D Boundary Wall (`BoundaryWall`)**
   * Deflection-based corner anti-clash solver and `2.3m` precast/brick bay switching.
   * Sloped 3-point base fill wedges, `Ø600mm` expansion joints, and Z-elevation shock-absorber pile depths.
6. **Clustering & Quadrants**
   * Decimal-normalized pre-processing, parent-Band road/IC carving, and no-wedge **R37.2 Quadrants**.
   * Human-in-the-loop SVG move editors for rapid topology adjustments.
7. **2D CB Grouping & Cable Plan**
   * Exact 16-string packing across 936 Combiner Boxes.
   * Decoupled Thin Loader architecture with **1–2 second atomic JSON handoffs** to eliminate CATIA viewport freezes.
8. **3D Cable Routing & BOQ (`3DCable`)**
   * 3D terrain-draped SC/DC/HT cable routing, trenching, and road culvert generation.
   * Direct cluster-wise export to `BOQ_Matrix_Export.csv`.

---

## Inside the Interactive Web Portfolio

* **Live Engineering Simulators:** Test the `8h` wind rules, `±3°` grading sweep, boundary wall anti-clash solver, and R37.2 quadrant partitioning directly in the browser.
* **CATIA Visual Scripting Maps:** Inspect all **11 CATIA xGD visual scripting graphs** powering the pipeline.
* **Browser-Based Topology Editors:** Explore interactive SVG cluster and quadrant visualizations.

---

## Tech Stack

* **CAD & Parametric Modeling:** 3DEXPERIENCE CATIA, xGenerative Design (xGD), Power Copy
* **Automation & Data Pipelines:** Python, JSON Thin Loader Architecture, Automated CSV/Excel BOQ Generation
* **Web Showcase:** Self-contained HTML5, CSS3, Vanilla JavaScript, Interactive SVG

---

## Repository Contents

```text
SolarFarm_Automation_CATIA/
├── index.html        # Self-contained interactive portfolio & engineering simulators
├── og-preview.jpg    # Open Graph / LinkedIn social preview banner
└── README.md         # Project documentation
```

---

## Author

**Pritam Singh**  
Utility-Scale Solar Design Automation & Computational Engineering  
*Feel free to connect on LinkedIn to discuss parametric automation, 3DEXPERIENCE CATIA xGD, and data-driven solar EPC workflows.*