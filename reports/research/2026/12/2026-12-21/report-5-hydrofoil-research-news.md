# Report 5 — Hydrofoil Research News — 21 December 2026

No new hydrofoil-ventilation paper was found for 20–21 December 2026; Candela's €25m raise, Vessev's VS-12 unveil and the *Rigel* investigation were already reported, with no further *Rigel* development beyond 18 December, and Report 2 today covered Godø et al. on zero-emission fast ferries. Six new items follow, highest relevance first.

## 1. REEF3D 26.12 released: adaptive mesh refinement at the free surface, new multigrid solver and LAGOON post-processing
- **Relevance tier:** High
- **Date:** 16 December 2026 (announcement; not previously reported)
- **Organisation:** REEF3D team, NTNU, Trondheim, Norway (announced by Hans Bihs)
- **Summary:** The new master release of the open-source hydrodynamics framework adds REEFAMR, local grid refinement in all four models (REEF3D::CFD, NHFLOW, FNPF and SFLOW) around structures, at the free surface, in breaking zones or along the shoreline, with refined patches following the flow during the run and balanced across MPI ranks. REEFMG, the project's own multigrid solver for the pressure and Laplace equations, becomes the default; the team reports it solves the same systems significantly faster than the HYPRE solvers used before in its 3D tests, with a method paper in preparation. Results are now written by default in the format of LAGOON, a new open-source visualisation and post-processing tool for 3D views, animations and plots of free surfaces, flow fields and gauges. The release, LAGOON, an updated user guide and tutorials are on GitHub; DIVEMesh 26.12 is the matching mesher.
- **Significance:** Free-surface-following AMR plus a faster pressure solver targets exactly the cost driver in surface-piercing foil CFD: resolving the interface and cavity closure region without refining the whole domain.
- **Relevance to doctoral research:** Directly methodological for free-surface and ventilation-adjacent CFD — an open-source alternative/complement for wave–foil and near-surface cases, and a benchmark for how AMR criteria are set at a deforming interface.
- **Implications/questions:** How does REEFAMR's refinement criterion behave at a ventilated cavity interface, where the gas–water boundary is not a free surface in the usual sense? Is the reported REEFMG speed-up maintained for the stiff pressure systems of two-phase foil cases?
- **Link:** https://www.cfd-online.com/Forums/reef3d-news-announcements/263223-reef3d-26-12-a.html
- **Source type:** announcement (open-source software release; performance claims as reported by the developers)

## 2. Inverse surface-mass-flux design for cavitation mitigation on hydrofoils: prescribe the pressure, infer the blowing/suction profile
- **Relevance tier:** General
- **Date:** 3 September 2026 (not previously reported); *International Journal of Fluid Engineering* 4, 013501
- **Authors:** Adam Cox, Mathieu Sellier, Wei Hua Ho
- **Summary:** Instead of prescribing an injection/suction configuration and testing it parametrically, the authors invert the problem: a first CFD run identifies cavitation-prone regions, then an uplifted target pressure profile is applied as a boundary condition to infer the wall-normal surface-mass-flux (SMF) velocity profile required to keep surface pressure above the vapour-pressure threshold. Two-dimensional steady RANS (COMSOL, SST k–ω) at Reynolds numbers of roughly 8×10⁶ to 19×10⁶ on NACA 0012 and NACA 2408 foils (chord 0.75 m) over a range of speeds and angles of attack. Optimised SMF control significantly raises minimum pressure, enabling higher cavitation-free operating velocities while maintaining comparable lift in several cases; cavitation itself is not simulated — inception is inferred from pressure falling below vapour pressure, so results indicate cavitation tendency rather than cavity shape. Idealised control power for the final profiles is estimated.
- **Significance:** A computationally cheap design route for active cavitation control that starts from the desired pressure distribution, with the energetic cost made explicit rather than assumed away.
- **Relevance to doctoral research:** Adjacent active-control physics: blowing/suction through the foil surface is the engineered counterpart of natural air ingress in ventilation, and the inverse formulation could in principle target a pressure distribution that delays ventilation inception on a surface-piercing foil — untested here (submerged, two-dimensional, no free surface).
- **Implications/questions:** Would an SMF profile designed against cavitation inception also raise the ventilation inception angle, or does surface blowing seed the air path it is meant to suppress? How do the inferred profiles change once a free surface and three-dimensional tip effects are included?
- **Link:** https://pubs.aip.org/hgmri/ijfe/article/4/1/013501/3403732/A-direct-numerical-approach-to-infer-the-required?searchresult=1 (DOI 10.1063/5.0322288)
- **Source type:** peer-reviewed

## 3. New US patent publication: sail-propelled foiling watercraft with three or more hydrofoils for roll, pitch and yaw control
- **Relevance tier:** General
- **Date:** Published 17 December 2026 (US 2026/0403303 A1)
- **Organisation/applicant:** not stated in the record retrieved
- **Summary:** Claim 1 covers a watercraft with a vehicle payload bay, a sail connected to the payload bay for propelling the craft in foiling mode, and three or more hydrofoils connected to the payload bay configured to provide control of roll, pitch and yaw and to elevate the payload above the water surface when foiling. Only the claim language was retrieved (via a patent-claim index quoting USPTO records); the applicant, inventor and full specification were not retrieved here, and no performance claims are made.
- **Significance:** Another filing in the distributed-foil control line — using foil count and placement, rather than a single main foil plus rudder, as the primary attitude-control authority for a small autonomous/sailing craft.
- **Relevance to doctoral research:** Low and conceptual: multi-foil load sharing changes per-foil loading and submergence, which are the quantities that set ventilation margin, but the filing contains no hydrodynamic data.
- **Implications/questions:** Who is the applicant, and is there a prototype behind the filing or is it defensive? How is control allocated among three or more foils as individual foils approach the surface?
- **Link:** https://patent.fyi/US20260403303/
- **Source type:** announcement (patent publication; claim text only)

## 4. Open dataset of 168 time-resolved CFD simulations of a two-degree-of-freedom aeroelastic NACA 0012 foil
- **Relevance tier:** General
- **Date:** 18 December 2026 (dataset record; Zenodo, CC BY 4.0)
- **Organisation:** not stated in the record retrieved
- **Summary:** The record contains 168 two-dimensional CFD simulations of free oscillations of a rigid NACA 0012 airfoil with plunge and pitch degrees of freedom in incompressible flow (Re = 2.7×10⁴ to 6.7×10⁴, ANSYS Fluent, Spalart–Allmaras, two-way coupled motion), with linear, cubic-hardening or mechanical-freeplay torsional stiffness. The set spans 73 convergent, 71 divergent and 24 borderline responses. Each simulation includes raw solver outputs, processed time series, end-of-simulation solver files, the initial setup and the user-defined function implementing the structural model, plus predefined training/validation/test splits, a time-step and mesh sensitivity study, and Python scripts (PyFluent) for reading, preprocessing and re-running. Data are CC BY 4.0, code MIT; an accompanying data paper is submitted to *Data-Centric Engineering*.
- **Significance:** A labelled flutter/limit-cycle dataset with borderline cases explicitly retained — the regime most surrogate and reduced-order models are usually not tested on.
- **Relevance to doctoral research:** Methodological for hydroelastic foil work: plunge–pitch free-oscillation data with nonlinear stiffness is the air-side analogue of flexible surface-piercing foil response, and the train/validation/test discipline is a template for ventilation-boundary surrogate modelling.
- **Implications/questions:** Do the borderline cases cluster where a stability-boundary classifier would be most uncertain — and would the same split strategy expose overfitting in a ventilation inception model?
- **Link:** https://discovery.eosc.cz/records/doi_________%3A%3A1cb609bf887b40ab385790d03a37c86b (DOI 10.5281/zenodo.24836323)
- **Source type:** announcement (open dataset release)

## 5. Bio-inspired hydrofoil turbine design and CFD analysis for tidal, river and ocean currents
- **Relevance tier:** General
- **Date:** Available online 12 December 2026 (MTME 2026 proceedings, Topi, Pakistan)
- **Authors:** Anas Ali, Intesar Alam, Mehwish Chishti, Marig Ansari, Moazzam Ali, Aftab Sibghatullah, Ali Turab Jafry (Ghulam Ishaq Khan Institute of Engineering Sciences and Technology, Topi, Pakistan)
- **Summary:** An AI-generated blade geometry inspired by fish fins and manta-ray wings and a refined version (both 0.17 m chord) were compared in ANSYS CFX at inlet velocities chosen by Reynolds-number matching for tidal (8.2 m/s, Re≈1.4×10⁶), river (0.94 m/s) and ocean-current (10.6 m/s, Re≈1.8×10⁶) applications, at angles of attack of 0°, 6° and 10°, with lift-to-drag ratio as the performance metric and a mesh-independence study reported. The refined hydrofoil achieves the greater lift-to-drag ratio; wind-tunnel tests are described as preliminary qualitative validation. No quantitative lift-to-drag values are given in the abstract.
- **Significance:** A further data point in the AI-generated-geometry-plus-CFD-refinement line for marine-energy foils, spanning three current regimes in one study.
- **Relevance to doctoral research:** Low: submerged turbine foil at fixed incidence, no free surface or ventilation; the Reynolds-matching approach across applications is the transferable element.
- **Implications/questions:** What are the actual lift-to-drag values and the geometry differences between the AI and refined blades? Does the refined section's suction peak imply a cavitation or ventilation penalty at the ocean-current condition?
- **Link:** https://www.atlantis-press.com/proceedings/mtme-26/126030062 (DOI 10.2991/978-94-6239-903-7_22)
- **Source type:** peer-reviewed (conference proceedings; preliminary validation)

## 6. FOILPOLARS: multifidelity foil-polar generation software for hydrofoil and tidal-turbine sections
- **Relevance tier:** General
- **Date:** August 2026 (software release; not previously reported)
- **Authors:** Rimple Sandhu, Andrew Glaws, Malik Hassanaly, Bumseok Lee, Ryan King
- **Summary:** FOILPOLARS generates aerodynamic/hydrodynamic polar data across many candidate foil shapes without high-fidelity CFD for each: AeroSandbox supplies baseline section coordinates (UIUC database), G2Aero parameterises shapes on a Grassmannian manifold (Karcher mean plus principal-geodesic-analysis basis) and samples perturbed shapes that stay close to realistic foils, and XFoil (panel method) and NeuralFoil (neural-network surrogate) each solve the sampled shapes for lift, drag, moment and pressure across swept angle of attack, Reynolds number and critical amplification factor. Outputs are paired datasets indexed by shape PGA coefficients in a single xarray dataset, with convergence summaries and comparison plots; a command-line interface exposes each pipeline stage for design-optimisation and machine-learning workflows.
- **Significance:** Paired low-fidelity/surrogate polars over a manifold of realistic shapes is the data-generation step most foil optimisation studies rebuild ad hoc; here it is packaged and citable.
- **Relevance to doctoral research:** Methodological: manifold-constrained shape sampling plus paired-solver polars could generate the training set for a ventilation-aware section screen, provided a free-surface/ventilation label is added — the current polars are two-dimensional and single-phase.
- **Implications/questions:** How well do NeuralFoil and XFoil agree at the high angles of attack where ventilation inception lives, and can a ventilation-inception label be attached to each sampled shape cheaply enough to keep the multifidelity advantage?
- **Link:** https://doi.org/10.11578%2Fdc.20260831.1
- **Source type:** announcement (research software release)
