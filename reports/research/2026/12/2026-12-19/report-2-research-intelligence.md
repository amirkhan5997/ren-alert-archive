# Report 2 — Research Intelligence — 19 December 2026

## A. Literature

### 1. Ventilation onset delay zone (VODZ) in waves — Acanfora, Pigazzini & De Luca (2025), extended 1 December 2026 — **High**
- **Sources:** "Modelling propeller characteristics in head waves: Investigating orbital velocity and ventilation effects", *Ocean Engineering* (2025), https://www.sciencedirect.com/science/article/pii/S0029801825025065 ; "On the Implications of Propeller Torque Modeling in Waves for Ship Motions and Power System Design", *Journal of Marine Science and Engineering* 14(23), 2281, 1 December 2026 (University of Naples Federico II; author names were not retrieved from the publisher page), https://www.mdpi.com/2077-1312/14/23/2281
- **Verified findings:** The 2025 work demonstrates a delay zone of ventilation inception in waves compared with the calm-water condition, validated against open-water tests of two propeller geometries in regular waves. The VODZ method uses threshold immersion (H/D) values to define that spatial delay, then assumes a linear decrease of thrust/torque characteristics with ventilation, requiring curves only at H/D = 0.5. The December 2026 paper carries VODZ behind a hull in a 6DOF ship-dynamics model of a twin-screw Ro-pax in irregular head seas: simplified propeller models suffice for speed/heave/pitch prediction, but orbital-velocity and ventilation effects are indispensable for power-system (energy-storage/load-levelling) design. Further experimental validation is stated to be needed.
- **Relevance:** A wave-phase delay in inception is the propeller analogue of the hysteresis/inception-delay question for surface-piercing foils in waves (cf. Young et al. 2023, already reported): inception is not an instantaneous function of immersion.
- **Gap / idea (interpretation):** No equivalent VODZ-style delay parameterisation was found for a surface-piercing hydrofoil in waves; extracting an inception-delay length/phase from existing wave-tank foil data would be a direct, citable extension.

### 2. A numerical nonlinear analysis of two-dimensional ventilating entry of surface-piercing hydrofoils with effects of gravity — Vinayan & Kinnas (2010) — **High**
- **Source:** *Journal of Fluid Mechanics* 658, 383–408. https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/numerical-nonlinear-analysis-of-twodimensional-ventilating-entry-of-surfacepiercing-hydrofoils-with-effects-of-gravity/A0A71EDB6B5E5504A813F68078427FB0
- **Verified findings:** A 2D boundary-element scheme solves fully ventilated flow past a finite surface-piercing hydrofoil with fully nonlinear free-surface boundary conditions, modelling the jet on the wetted boundary and the ventilated surface on the suction side, and including gravity so Froude-number effects enter. It explicitly overcomes the infinite-Froude limitation of the earlier lineage (Savineau & Kinnas 1995, 24th American Towing Tank Conference, DOI 10.5957/attc-1995-002 — nonlinear time-marching BEM with linearised free surface via the negative-image method; noted here, not separately reported).
- **Relevance:** The finite-Fr potential-flow reference against which viscous CFD ventilated-cavity shapes at Fr ≈ 1–3 can be benchmarked without turbulence-model confounding.
- **Gap / idea (interpretation):** Comparing Vinayan–Kinnas ventilated-surface shapes with the 2026 TU Delft measured cavity topology would separate gravity/free-surface nonlinearity from viscous separation effects in trigger-mechanism differences.

### 3. Experimental analysis on the risk of vortex ventilation and the free surface ventilation of marine propellers — Kozlowska & Steen (2017) — **High**
- **Source:** *Applied Ocean Research* 67, 201–212. DOI: 10.1016/j.apor.2017.07.006 (corrigendum 2024). https://daneshyari.com/article/preview/5473280.pdf
- **Verified findings:** Three inception mechanisms are distinguished: free-surface ventilation by vortex formation, ventilation by sucking down the free surface without a vortex, and surface-piercing ventilation. Model-test data map the boundaries between vortex-forming, non-vortex-forming and free-surface-ventilation regimes using load coefficient, tip-clearance and submergence ratios, ambient velocity and cavitation/ventilation number, with comparisons to propeller–hull vortex cavitation and aero-engine ground vortices.
- **Relevance:** A mechanism taxonomy parallel to, but independent of, the nose/tail/base taxonomy for foils — and the vortex route is the propeller counterpart of tip-vortex-induced ventilation.
- **Gap / idea (interpretation):** Whether the suck-down-without-vortex route has a foil analogue at shallow submergence (fully submerged foil, not piercing) appears untested in the foil literature retrieved.

### 4. Bubble-induced skin-friction drag reduction and the abrupt transition to air-layer drag reduction — Elbing, Winkel, Lay, Ceccio, Dowling & Perlin (2008) — **Medium**
- **Source:** *Journal of Fluid Mechanics* 612, 201–236. https://www.academia.edu/4161014/Bubble_induced_skin_friction_drag_reduction_and_the_abrupt_transition_to_air_layer_drag_reduction
- **Verified findings:** Large-scale experiments in the US Navy Large Cavitation Channel (Reynolds numbers to 220 million, speeds to 20 m/s) identify three regimes with increasing air flux — bubble drag reduction, transition, and air-layer drag reduction. Once established, the air layer gave >80% friction-drag reduction over the whole smooth model to 15.3 m/s; the critical air flux scales approximately with the square of free-stream speed, rises ~50% on a fully rough surface, and is sensitive to inflow conditions (mitigated by a small faired step fixing separation).
- **Relevance:** The abrupt, hysteretic character of the bubble-to-layer transition is the injected-gas analogue of abrupt ventilation inception/washout on a foil, with a quantitative critical-flux scaling.
- **Gap / idea (interpretation):** Translating the critical-flux ∝ U² scaling into a required air-ingestion rate for a ventilated foil cavity would give a first estimate of when the free-surface breach can supply enough air to sustain the cavity.

### 5. Free-surface effects on the energy-harvesting performance of a fully passive flapping foil — Hua et al. (2026) — **Medium**
- **Source:** *International Journal of Renewable Energy Development*, published 1 November 2026 (2D VOF/overset-mesh CFD, NACA 0015, Re = 500,000, Fr = 0.1581). https://ijred.cbiore.id/index.php/ijred/article/view/62881
- **Verified findings:** Efficiency depends non-monotonically on submergence: maximum 45.98% at depth/chord = 2.8 (vs 42.51% unconfined baseline); at depth/chord ≤ 1.8 strong free-surface deformation and wave radiation disrupt wake coherence and load–motion phase coordination; at ≥ 3.5 the free-surface influence is weak. Dominant Strouhal number stays ≈ 0.1.
- **Relevance:** A quantitative optimum-submergence result for passive flapping foils, complementing the self-propelled undulating-foil optimum reported earlier, at much higher Re.
- **Gap / idea (interpretation):** The study is 2D and single-Fr; whether the 2.8-chord optimum survives 3D tip effects and higher Fr (where ventilation becomes possible) is open.

### 6. Quantum-inspired symbolic regression of flapping-foil thrust — Shukla & Karniadakis (2026, preprint) — **Medium**
- **Source:** arXiv:2612.09171, submitted 5 December 2026. https://arxiv.org/abs/2612.09171v1
- **Verified findings:** From 1,776 mean-thrust values across eleven studies (Re = 500–4×10⁴), a one-constant law C_T = s·C_GT − C_D0 − 2⟨sin²θ⟩ with s = 0.75 is most robust on three blind datasets; 2D Navier–Stokes simulations (Nektar++) confirm s = 0.72 ± 0.03, with R² rising from 0.81 to 0.975 as terms are added. Preprint, not yet peer-reviewed.
- **Relevance:** A candidate universal thrust baseline against which free-surface and ventilation penalties on a flapping foil can be measured, rather than against study-specific correlations.
- **Gap / idea (interpretation):** Testing whether near-surface/ventilated flapping data collapse onto the same law with a modified s would quantify the free-surface penalty in one number.

## B. Research groups and collaborations

### 1. Department of Marine Technology, NTNU, Trondheim — Sverre Steen, John Martin Kleven Godø — **High**
- **Activity:** Propeller ventilation inception and time-domain thrust-loss modelling (Kozlowska & Steen 2017; Kozlowska et al. 2020), hydrofoil fast-ferry resistance and energy-efficiency modelling (Godø, Steen & Faltinsen 2024; Godø et al. 2026, "Zero-emission fast ferries", *Ocean Engineering*), active wave-energy extraction by hydrofoil vessels via reinforcement-learning flight control (2024), and the FASTSHIPS simulation tool (below). Long association with SINTEF Ocean's large towing tank and the Kongsberg/Rolls-Royce University Technology Centre "Performance in a Seaway".
- **Contact (public):** sverre.steen@ntnu.no (published in journal articles). https://www.ntnu.edu/employees/sverres
- **Why it matters:** The group that connects ventilation inception physics to full-scale hydrofoil-ferry performance and control — the application end of his research, in a European shoreline country he has asked to weight heavily.

### 2. Department of Industrial Engineering, University of Naples Federico II — Maria Acanfora, Fabio De Luca — **Medium**
- **Activity:** Propeller characteristics in head waves, orbital-velocity and ventilation (VODZ) modelling, 6DOF ship dynamics and propulsion/power-system simulation in waves (2025–2026 papers above); Naples Systematic Series seakeeping work.
- **Source:** https://www.mdpi.com/2077-1312/14/23/2281
- **Why it matters:** Currently the active developers of reduced-order ventilation-in-waves modelling; a natural counterpart for transferring VODZ ideas from propellers to foils.

### 3. Computational Marine Hydrodynamics Lab (CMHL), Shanghai Jiao Tong University — Decheng Wan — **Medium**
- **Activity:** CFD of water–air–bubble mixed flows around hydrofoils and propellers (Mao, Li & Wan 2023, IWSH-2023 at Aalto), ship/marine hydrodynamics CFD at scale.
- **Source:** https://iopscience.iop.org/article/10.1088/1757-899X/1288/1/012051
- **Why it matters:** Bubbly-inflow effects on foil/propeller performance — the incoming-flow condition most ventilation experiments idealise away.

## C. Funded projects

### 1. SEA MOVE — Norway Green Platform (announced 17 December 2026) — **High**
- **Agency/programme:** Norway's Green Platform, funded by the Ministry of Trade, Industry and Fisheries and jointly administered by the Research Council of Norway, Innovation Norway and Siva. One of nine projects awarded a combined NOK 573 million from 55 applications.
- **Objectives/partners:** Led by Boreal Norge AS; develops and tests small electric passenger vessels combining autonomous assistance with intelligent fleet management. Partners include Testination, NTNU (Shore Control Lab), Login Group (Frostabåten initiative) and Candela, whose electric hydrofoil vessels (P-12, already trialled on Trondheim Fjord) will be used in the project.
- **Amount/status:** Awarded up to NOK 37.9 million; total project budget NOK 70 million. Trial locations not yet decided; start/end dates not verified in sources retrieved.
- **Source:** https://oceanautonomy.no/en-us/oacnews/frostab%C3%A5ten-og-testination-med-i-ny-satsing-p%C3%A5-elektrisk-kollektivtransport
- **Relevance:** Fresh, sizeable public funding putting hydrofoil vessels into scheduled passenger service research in Norway — full-scale operating data and a demonstration context for foil ventilation/control questions. (Industry-led; not an opportunity he can apply to — that belongs to Report 1.)

### 2. Numerical analysis of vortex cavitation — ONR award N000142612392, University of Michigan (2026) — **Medium**
- **Agency:** US Office of Naval Research (Basic and Applied Scientific Research, CFDA 12.300), per federal award records as aggregated by GovTribe; official ONR announcement not retrieved, so treat details as provisional.
- **Amount/dates:** $150,000 obligated, awarded 22 August 2026. Principal investigator and period of performance not verified in sources retrieved.
- **Source:** https://govtribe.com/award/federal-grant-award/project-grant-n000142612392
- **Relevance:** New ONR money specifically for vortex-cavitation modelling at Michigan — adjacent to tip-vortex-induced ventilation and a signal of continued naval interest; PI identity to confirm in a future run.

### 3. FASTSHIPS — NTNU hydrofoil-vessel simulation tool — **Medium**
- **Institution:** Department of Marine Technology, NTNU (funding source and amount not verified in sources retrieved).
- **Objectives:** Fast And Simple Tool for Simulation of HIgh Performance Ships: closed-loop simulation of fully submerged hydrofoil vessels under active flight control and slender catamarans, using a nonlinear dynamic lifting-line formulation with 2D RANS profile data, including foil interaction and free-surface waves. Public geometries released for the NTNU Hydrofoiling Fast-Ferry 1 (HFF1) and Fast-Ferry 1 (FF1) concepts.
- **Status:** Under active development; first version finished and validated, modelling/validation papers under review at time of the page retrieved.
- **Source:** https://www.ntnu.edu/imt/software/fastships
- **Relevance:** An open, validated vessel-level model with released geometries — a ready testbed for asking how ventilation events propagate into flight-control and ride-quality outcomes.

## Notes
- No deadline within the next 7 days arises from this report.
- Emerging direction (interpretation): ventilation modelling is being absorbed into vessel-level simulation and power-system design (VODZ behind the hull, FASTSHIPS flight control, SEA MOVE operations), so inception criteria increasingly need to be delivered as fast reduced-order models with delay/hysteresis, not only as regime maps.
