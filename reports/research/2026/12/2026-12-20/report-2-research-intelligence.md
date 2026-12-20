# Report 2 — Research Intelligence — 20 December 2026

## A. Literature

### 1. Angle-of-attack effects on ventilated cavity closure under streamwise gravity — Shanghai Jiao Tong University (11 December 2026) — **High**
- **Source:** *Journal of Marine Science and Engineering* 14(24), 2415, 11 December 2026, Ministry of Education Key Laboratory of Hydrodynamics, Shanghai Jiao Tong University (author names were not retrieved from the publisher page). https://www.mdpi.com/2077-1312/14/24/2415
- **Verified findings:** High-speed imaging (2,000 fps) of shoulder-ventilated cavities around a 50 mm cone-headed body in a gravity-driven vertical water tunnel (gravity parallel to inflow, U ≈ 4.24–4.30 m/s), at 0° and 9° incidence and three ventilation rates (≈20.2–36.3 L/min actual). At 9°, mean windward closure length is 45–50% shorter than the 0° closure length while leeward closure differs by <6%; a re-entrant jet enters on the leeward side and the pure-gas region is 23–30% shorter, so a long leeward cavity coexists with a shorter pure-gas region. Raising ventilation extends both sides and moves the upstream mixing boundary downstream; mean closure-contour angle falls from 37.91° to 30.61°.
- **Relevance:** Directly relevant to incidence effects on ventilated-cavity topology: total cavity length alone conceals asymmetric closure and mixing-boundary motion — the same caution applies when reading surface-piercing foil cavity images at incidence/yaw.
- **Gap / idea (interpretation):** Reporting windward/leeward closure and pure-gas length separately for a surface-piercing foil under yaw/oblique angle would test whether the asymmetry seen here (and the oblique-angle regime switch reported 14 December) shares a closure mechanism.

### 2. Numerical simulations of a fully submerged propeller subject to ventilation; Identification of ventilation regimes by dynamic-loads analysis — Califano & Steen (2011) — **High**
- **Sources:** *Ocean Engineering* 38, 1582–1599, DOI 10.1016/j.oceaneng.2011.07.010; companion paper *Ocean Engineering* 38, 1600–1610 (2011). Precursor: Califano & Steen, SMP'09, Trondheim. https://www.marinepropulsors.com/proceedings/2009/TB3-1-Califano%20-%20Analysis%20of%20Different%20Propeller%20Ventilation%20Mechanism.pdf
- **Verified findings:** Two-phase RANS of a fully submerged propeller (h/R = 1.4, J = 0.1, D = 0.25 m) ventilating via a free-surface vortex, based on Shiba (1953) and Koushan (2006) experiments. Dynamic loads agree satisfactorily with experiment but thrust is over-estimated at most angular positions, attributed to inability to resolve tip-vortex shedding / thin ventilating vortices in RANS-VOF. The companion analysis distinguishes two mechanisms by submergence, loading and advance coefficient: free-surface vortex at deeper submergence, tip vortex at moderate submergence, identifiable from dynamic-load signatures.
- **Relevance:** The CFD failure mode — over-predicted forces in ventilating conditions because thin air-filled vortices are under-resolved — is exactly the risk in foil TVIV CFD; load-signature regime identification is a template for foil force time-series.
- **Gap / idea (interpretation):** A grid/interface-resolution criterion for the ventilating vortex core (cf. Andrun et al. 2021 parameter sensitivity, reported 17 December) remains unquantified for foils.

### 3. Ventilated thruster blade-force experiments — Koushan (2006a/b/c), extended to waves with Spence & Hamstad (2009) — **High**
- **Source:** Koushan, Spence & Hamstad, "Experimental Investigation of the Effect of Waves and Ventilation on Thruster Loadings", SMP'09, Trondheim (summarising the 2006 trilogy). https://www.marinepropulsors.com/proceedings/2009/TB3-3-Koushan%20-%20Experimental%20Investigation%20of%20the%20Effect%20of%20Waves%20and%20.pdf
- **Verified findings:** Single-blade 6-DoF measurements on a pulling azimuth thruster at bollard condition: ventilation causes >40% mean blade-thrust loss when well submerged and ≈90% when partially submerged; standard deviation of shaft-frequency blade-thrust fluctuations is almost equal to mean blade thrust under partial submergence. In forced heave, ventilation — not heave itself — is the main cause of fluctuations, with inception producing the highest fluctuations and a sudden large thrust drop within one revolution. Earlier total-load work (Koushan 2004) found fluctuations of 0–100% of non-ventilated mean force over one ventilation cycle.
- **Relevance:** Quantifies how violent inception transients are in force terms, not just mean loss — relevant to hydroelastic response and control design for ventilating foils.
- **Gap / idea (interpretation):** Equivalent single-event force statistics (peak drop rate, fluctuation/mean ratio) are rarely reported for surface-piercing foils; extracting them from existing time-series would enable like-for-like comparison.

### 4. Air-drawing of marine propellers — Shiba (1953) — **High**
- **Source:** Technical Report 9, Transportation Technical Research Institute, Japan (1953); summarised in Califano & Steen (2009) and later SPP literature. https://www.marinepropulsors.com/proceedings/2009/TB3-1-Califano%20-%20Analysis%20of%20Different%20Propeller%20Ventilation%20Mechanism.pdf
- **Verified findings:** Foundational experiments on surface-piercing cylinders and hydrofoils as well as propellers, defining air-drawing as atmospheric penetration "through an air hole or along the blade surface in contact with atmosphere into the dead water region or sub-atmospheric region" — i.e. two distinct air paths. Shiba proposed Weber number We > 180 as the limit above which surface-tension effects on ventilation behaviour and critical advance coefficient can be neglected when scaling model results; later work cites Froude-number independence above Fr ≈ 4 for fully ventilated operation.
- **Relevance:** The We > 180 criterion and the two-path (air-hole vs along-surface) distinction prefigure modern nose/base trigger taxonomy and remain a scaling check for small-scale foil ventilation tests.
- **Gap / idea (interpretation):** Whether We > 180 is sufficient at the low depth-based Froude numbers of bistable foil ventilation (Fr ≈ 1–3), rather than high-Fr SPP operation, appears untested.

### 5. Time-domain modelling of propeller forces due to ventilation — Kozlowska, Dalheim, Savio & Steen (2020) — **Medium**
- **Source:** *Journal of Marine Science and Engineering* 8(1), 31. DOI 10.3390/jmse8010031. https://www.mdpi.com/2077-1312/8/1/31/htm
- **Verified findings:** A time-domain simulation model (PropSim, developed from Dalheim's model) predicts thrust-loss factor β_T = K_T/K_T0 in static and heave conditions, validated against SINTEF Ocean large-towing-tank and NTNU Marine Cybernetics experiments and against Koushan and Kozlowska datasets. It adds a physical model for ventilated blade area based on propeller loading for vortex ventilation (free-surface ventilation occurring for −1 < h/R < 1.2), plus Wagner-effect dynamic lift for re-immersed blades. TUHH FreSCo+ RANS comparisons are included.
- **Relevance:** A validated reduced-order, time-domain ventilation force model — the format vessel simulators and controllers actually consume, and a model for delivering foil inception criteria in usable form.
- **Gap / idea (interpretation):** No equivalent open, validated time-domain ventilated-foil force model was found; adapting the ventilated-area sub-model to foil spanwise cavity extent is a concrete opportunity.

### 6. A numerical formulation applicable to surface-piercing hydrofoils and propellers — Savineau & Kinnas (1995) — **Medium**
- **Source:** 24th American Towing Tank Conference, Texas A&M. DOI 10.5957/attc-1995-002. Abstract via https://www.grafiati.com/en/literature-selections/american-flower-arrangement/
- **Verified findings:** Nonlinear time-marching potential-based boundary-element method for fully ventilated 2D hydrofoils of arbitrary geometry: perturbation potential on the cavity depends on submergence and time, cavity geometry is determined iteratively each timestep, and a linearised free-surface condition at infinite Froude number is enforced by the negative-image approach, with good iterative convergence. This is the infinite-Fr ancestor of Vinayan & Kinnas (2010, reported 19 December).
- **Relevance:** Completes the potential-flow lineage (Savineau–Kinnas 1995 → Young 2002/2004 → Vinayan–Kinnas 2010) for benchmarking viscous CFD cavity shapes.
- **Gap / idea (interpretation):** The infinite-Fr vs finite-Fr cavity-shape difference at Fr ≈ 1–3 has not, in sources retrieved, been isolated against modern measured cavity topology.

## B. Research groups and collaborations

### 1. RISE Maritime / SSPA Maritime Center, Gothenburg — Alex Shiri — **High**
- **Activity:** Sweden's national maritime test centre: towing tank, cavitation tunnel (three interchangeable sections, propeller testing to 23 m/s, ship models to 10 m), and Maritime Dynamics Laboratory (88 × 39 m wave basin). Prior hydrofoil work includes towing-tank foil measurements, cavitation-tunnel fluid–structure interaction (NACRA17 foil), and foiling model-boat tests. With Chalmers, RISE has now designed and manufactured a dedicated hydrofoil test rig measuring all force/moment components with precise control of submergence, motion and angle of attack, testing full-scale foils to reduce Reynolds-number scaling uncertainty (Lighthouse report, August 2026 — see project update below).
- **Sources:** https://www.ri.se/en/maritime/test-demo/cavitation-tunnel ; https://lighthouse.nu/images/Rapporter/IP11_2024_Safe_and_Sustainablepdf.pdf
- **Why it matters:** Full-scale foil testing plus a purpose-built rig is the experimental capability most relevant to ventilation scaling questions, in a European shoreline country weighted heavily in his brief. Public phone: +46 10-251 39 00 (facility page).

### 2. Institute of Fluid Dynamics and Ship Theory (FDS), TU Hamburg — Thomas Rung — **Medium**
- **Activity:** In-house RANS code FreSCo+ applied to propeller ventilation within PropSeas (Kozlowska et al., SMP'11: CFD over-predicts forces in ventilating conditions, attributed to unresolved thin ventilating vortices), cavitation modelling, free-surface flows and fluid–structure interaction; hydroelastic propeller acoustics with/without cavitation (2017–2020 project with Abdel-Maksoud).
- **Sources:** https://tore.tuhh.de/entities/publication/9b5fa05b-44e1-4f45-a88d-4a59c3154f60 ; https://www.tuhh.de/skf/research/research-projects/hydroelastic-simulation-of-the-acoustic-behaviour-of-ship-propeller-configurations-with-and-without-cavitation
- **Why it matters:** A CFD group that has published honest ventilating-flow validation limits — useful counterpart on numerical ventilation prediction, complementing LHEEA/Split groups already reported.

### 3. KTH Centre for Naval Architecture / marine robotics, Stockholm — Ivan Stenius, Nicholas Honeth — **Medium**
- **Activity:** FoilCart lineage since 2017 (FC-2, ELINN, FC-3, NG-FREEBS): hydrofoiling boat propulsion, stabilisation and flight control from gain scheduling to MPC and transformer-based controllers on embedded hardware; Evolo autonomous hydrofoiling USV research platform (SMaRC); direct-drive submersible motor integration into hydrofoils and battery/hull integration (Honeth), with RISE Maritime and Swedish Sea Rescue Society.
- **Source:** https://www.kth.se/profile/honeth
- **Why it matters:** The control/autonomy end of Swedish foiling research — where ventilation disturbances must be rejected by flight control, complementing Chalmers hydrodynamics.

## C. Funded projects

### 1. NG-FREEBS — Next Generation Hydrofoil Systems for Robust and Cost-Effective Electric Work Boats (2023–2026) — **High**
- **Agency/programme:** Swedish Transport Administration (Trafikverket), project TRV 2022/108213.
- **Partners/objectives:** KTH Centre for Naval Architecture, Chalmers Electrical Engineering, RISE Maritime, Swedish Sea Rescue Society and others; robust, cost-effective electric hydrofoil work boats, including direct-drive submersible motors integrated into foils, stabilisation control, and laboratory/field powertrain testing. Chalmers records list the project years as 2023–2026, so it is in its final year / wrapping up. Award amount not verified in sources retrieved.
- **Sources:** https://www.kth.se/profile/honeth ; https://lighthouse.nu/images/Rapporter/IP11_2024_Safe_and_Sustainablepdf.pdf
- **Relevance:** A just-completing national programme whose outputs (control, foil-integrated propulsion, field data) feed directly into the Chalmers Safety of Hydrofoil Vessels project (2026–2030, reported 12 December).

### 2. Update: Safe and Sustainable Sea Transport Through Development of Test Method for Foiling Craft — Lighthouse / Swedish Transport Administration (report August 2026) — **High**
- **What changed:** First reported 12 December 2026 as a 2024–2025 Chalmers/RISE test-method project; the published Lighthouse innovation-project report (Shiri, RISE; Eslamdoost, Chalmers; August 2026) now documents delivery: a new hydrofoil test rig designed and manufactured for full force/moment measurement with controlled submergence, motion and angle of attack, a systematic towing-tank test matrix at RISE/SSPA across foil sizes and submergence/operating conditions, and full-scale foil testing to reduce Reynolds scaling uncertainty. It also inventories Swedish foiling projects (ELINN rescue-boat prototype, FoilCart, NG-FREEBS, Candela Stockholm ferry, Chalmers/KTH control projects).
- **Source:** https://lighthouse.nu/images/Rapporter/IP11_2024_Safe_and_Sustainablepdf.pdf
- **Relevance:** Published experimental methodology and rig capability that the 2026–2030 safety project will use for CFD/FEM validation — a concrete facility/method reference for his own test design.

### 3. PropSeas — Propulsion in Seaways (Era-Net Martec; Research Council of Norway project 188800) — **Medium**
- **Agency/programme:** Era-Net Martec joint European project, with Research Council of Norway funding recorded in Prosjektbanken (project 188800). Amount and exact dates not verified in sources retrieved; active around 2009–2012 based on publications.
- **Partners/objectives:** MARINTEK/SINTEF, NTNU, TU Hamburg, Rolls-Royce Marine, classification and offshore-shipping partners; experimental and numerical methods for dynamic propulsion loads in heavy seas, including ventilation occurrence vs submergence/loading, full-scale ventilation-event identification from 1.5 years of HeMoS monitoring data on an offshore supply ship (fuzzy-logic analysis), and design/control guidelines.
- **Sources:** https://prosjektbanken.forskningsradet.no/en/project/FORISS/188800?Kilde=FORISS&distribution=Ar&chart=bar&calcType=funding&Sprak=en&sortBy=score&sortOrder=desc&resultCount=30&offset=870&Fritekst=High%E2%80%90throughput+and+high-resolution+pathology+using+chip-based+nanoscopy&source=EU&projectId=101092328 ; https://www.sintef.no/en/publications/publication/979050/
- **Relevance:** Historical but formative: it generated the Koushan/Kozlowska/Califano datasets and CFD comparisons still used to validate ventilation models today, and shows how full-scale event data can be mined.

## Notes
- No deadline within the next 7 days arises from this report.
- Emerging direction (interpretation): Swedish foiling research is consolidating around full-scale experimental rigs and safety validation (RISE rig → Chalmers 2026–2030), while the classical propeller-ventilation canon (Shiba → Koushan → Califano/Kozlowska) supplies the force-transient and reduced-order modelling templates foil work still lacks.
