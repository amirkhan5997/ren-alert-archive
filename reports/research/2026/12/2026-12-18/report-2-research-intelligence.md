# Report 2 — Research Intelligence — 18 December 2026

## A. Literature

### 1. Experimental and Theoretical Performance of a Supercavitating Hydrofoil Operating near a Free Surface — Scherer & Auslaender (1965) — **High**
- **Source:** *Journal of Aircraft* 2, pp. 144–152 (bibliographic record verified via Young & Brizzolara SMP'13 and Damley-Strnad et al. SMP'19 reference lists; full text not retrieved). https://www.marinepropulsors.com/proceedings/2013/1A.1.pdf
- **Verified findings (as cited in later literature):** Ventilation occurs earlier, at lower lift coefficient, as the cavitation number σv decreases — i.e. cavitation can lead to ventilation — and the hysteresis loop narrows as σv approaches 0.1. Cavity pressure in ventilated flow varies between vapour and ambient pressure depending on angle of attack, submergence, inflow speed and hysteresis history.
- **Relevance:** One of the earliest systematic statements that cavitation number, not Froude number alone, gates ventilation onset and hysteresis width — directly relevant to framing inception criteria that include σ alongside Fr and α.
- **Gap / idea (interpretation):** Modern stability maps (e.g. the 2026 TU Delft map) are largely Fr–α maps at effectively fixed σ; a σ-resolved re-examination of hysteresis narrowing near σv ≈ 0.1 with modern imaging would test whether Scherer & Auslaender's trend holds for surface-piercing (not only supercavitating) sections.

### 2. Numerical Modeling of Supercavitating and Surface-Piercing Propellers — Yin Lu Young (2002, PhD thesis, UT Austin); Young & Kinnas (2004) — **High**
- **Source:** UT Austin Ocean Engineering Report No. 02-1 / PhD dissertation (supervisor Spyros A. Kinnas), open PDF: http://cavity.caee.utexas.edu/kinnas/theses/report-yl.pdf ; journal version "Performance prediction of surface piercing propeller", *Journal of Ship Research* 48(4), 288–304 (2004).
- **Verified findings:** A 3D low-order potential-based boundary-element method for unsteady sheet cavitation on fully and partially submerged propellers; for surface-piercing operation the linearised free-surface condition with infinite-Froude assumption is enforced by the negative-image method. Cavity extent/thickness are solved iteratively as a moving mixed boundary-value problem at each time step.
- **Relevance:** The methodological ancestor of the Michigan surface-piercing hydrofoil BEM lineage; useful for understanding what potential-flow cavity models assume (infinite Fr, prescribed cavity pressure) and therefore where they must fail near ventilation inception at moderate Fr.
- **Gap / idea (interpretation):** A like-for-like comparison of infinite-Fr image-method cavity pressures against measured ventilated-cavity pressures at Fr ≈ 1–3 would quantify the error incurred by the classical assumption in the regime most relevant to foiling craft.

### 3. Bio-inspired leading-edge deformation for cavitation mitigation and enhanced hydrodynamic performance on hydrofoils — Wu, Mao, Tian et al. (2026) — **Medium**
- **Source:** *Ocean Engineering* 351 (Part 1), 124350; online 20 January 2026. DOI: 10.1016/j.oceaneng.2026.124350 — https://scholars.cityu.edu.hk/en/publications/bio-inspired-leading-edge-deformation-for-cavitation-mitigation-a/
- **Verified findings:** Inspired by cetacean "nose-drop" head morphology, a passive leading-edge deformation strategy on a benchmark hydrofoil is investigated for cavitation mitigation (abstract-level detail only retrieved; companion LES study, *Physics of Fluids* 2025, DOI 10.1063/5.0293642, reports moderate deformations d0 > 0.02C at x0 = 0.2C–0.4C significantly reduce cavity size and suppress unsteady cloud cavitation on a NACA 0009).
- **Relevance:** Leading-edge geometry is a lever on both cavitation inception and, by the Scherer & Auslaender mechanism above, ventilation inception via cavitation; a deformation that delays sheet cavitation may also delay nose ventilation.
- **Gap / idea (interpretation):** No surface-piercing/ventilation test of leading-edge deformation was found; testing whether the same deformation shifts the nose-ventilation trigger boundary would be a novel, publishable extension.

### 4. Friction Drag Reduction of External Flows with Bubble and Gas Injection — Steven L. Ceccio (2010) — **Medium**
- **Source:** *Annual Review of Fluid Mechanics* 42, 183–203. DOI: 10.1146/annurev-fluid-121108-145504 — https://www.annualreviews.org/content/journals/10.1146/annurev-fluid-121108-145504
- **Verified findings:** Canonical review of partial/supercavity drag reduction, two-dimensional cavity flow features, bubbly boundary-layer drag reduction, and coalescence into a thin air layer at sufficient gas flux, with ship/underwater-vehicle applications.
- **Relevance:** The standard framing for when a gas layer is stable versus when it breaks into bubbles — the same stability question, inverted, as whether a ventilated cavity on a foil stays coherent or washes out.
- **Gap / idea (interpretation):** Ceccio's stability criteria are for injected gas under hulls; mapping them onto naturally ventilated foil cavities (gas supplied only through the free-surface breach) highlights the missing closure/entrainment model for the natural case.

### 5. Partial cavity drag reduction at high Reynolds numbers — Lay, Yakushiji, Mäkiharju, Perlin & Ceccio (2010) — **Medium**
- **Source:** *Journal of Ship Research* 54(2), 109–119 (bibliographic record verified in multiple citing sources; full text not retrieved).
- **Verified findings (as cited):** Established the single-wave partial-cavity regime at high Reynolds number that later scaling work (Mäkiharju et al. 2013, already reported) built on; cavity closure behaviour and air-entrainment mechanisms (gas-pocket pinch-off, re-entrant jet) characterised.
- **Relevance:** Tier 1-Re cavity-closure physics is the piece most model-scale ventilation experiments cannot reach; Lay et al. is the bridge between towing-tank scale and full-scale foil cavities.
- **Gap / idea (interpretation):** Whether foil ventilated cavities show the same single-wave-to-multi-wave transition with Re as hull partial cavities remains, to our knowledge, untested.

### 6. Investigation on the internal flow of ventilated partial cavity — Qin et al. (2021) — **Medium**
- **Source:** *Physics of Fluids* 33, 083303. https://pubs.aip.org/aip/pof/article-abstract/33/8/083303/1079903/Investigation-on-the-internal-flow-of-ventilated
- **Verified findings:** Behind a backward-facing step, three internal regions are identified — ventilation region, entrained internal boundary-layer region, and a reversed region between them; the recirculation vortex is driven by streamwise adverse pressure gradient, transverse airflow near closure by spanwise pressure gradient. Entrained and reversed air fluxes rise then fall along the cavity; both increase with freestream speed, while higher air-supply rate raises entrained flux but lowers reversed flux.
- **Relevance:** Complements the SAFL internal-flow thread reported earlier (Qin 2019 regimes; Yoon 2020; Wu 2019) and gives a mechanistic picture of air transport inside a cavity that a ventilated foil cavity presumably shares.
- **Gap / idea (interpretation):** Internal-flow measurements inside a *naturally* ventilated foil cavity (no imposed air supply) would show whether the reversed region survives when gas enters only at the free-surface breach.

## B. Research groups and collaborations

### 1. Ocean Engineering Group, University of Texas at Austin — Spyros A. Kinnas — **High**
- **Activity:** Computational hydrodynamics, cavitation (sheet and tip-vortex), separated flows, wave/body interaction; surface-piercing and supercavitating propulsors, tidal turbines. Group founded by Kinnas in 1995; long-running ONR support (>20 years) and an industry Consortium on Cavitation (Wärtsilä, Rolls-Royce, SSPA, Kawasaki, ABS, Andritz Hydro) using its software (PROPCAV lineage). Recent work: developed tip-vortex cavitation BEM (Kim & Kinnas), viscous vorticity (VISVE) solver for turbulent hydrofoil flows (You & Kinnas, *J. Mar. Sci. Eng.* 2024).
- **Facilities/capabilities:** Computational Hydrodynamics Laboratory; Fluids and Hydraulics Lab flume with time-resolved PIV.
- **Contact (public):** kinnas@mail.utexas.edu (published on group pages). https://caee.utexas.edu/news/spyros-kinnas-improving-marine-technologies/
- **Why it matters:** The BEM cavity-modelling school that trained Young; the natural counterpart/collaborator for potential-flow versus viscous-CFD ventilation modelling comparisons.

### 2. Korea Research Institute of Ships and Ocean Engineering (KRISO), Large Cavitation Tunnel — Hanshin Seol et al. — **Medium**
- **Activity:** Tip-vortex cavitation inception on elliptic-planform foils (Park, Kim, Paik & Seol 2021, with a variable-exponent inception scaling law), twisted-rudder cavitation performance, mass-injection control of tip-vortex cavitation on 3D hydrofoils (2023), large-cavitation-tunnel testing at high Reynolds number.
- **Facilities:** Large Cavitation Tunnel (LCT), Daejeon.
- **Source:** https://www.mdpi.com/2076-3417/11/16/7332/xml
- **Why it matters:** Tip-vortex cavitation/ventilation interaction and injection-based vortex control are directly adjacent to tip-vortex-induced ventilation; KRISO's LCT offers high-Re data few university tunnels can match.

### 3. Computational Multiphase Transport Laboratory (CMTL), Worcester Polytechnic Institute — Aswin Gnanaskandan — **Medium**
- **Activity:** High-fidelity multiphase CFD: sheet-to-cloud cavitation transition (re-entrant jet vs condensation shock), cavitating wakes, hybrid Eulerian–Lagrangian multiscale cavitation, neural operators for bubble dynamics. Jan 2026 news: sheet-to-cloud paper with Virginia Tech in *Physics of Fluids*; new NSF collaborative grant with Virginia Tech (Delgosha) on cavitation bubbles in emulsions (Jan 2025).
- **Source:** https://www.wpi.edu/people/faculty/agnanaskandan and https://wp.wpi.edu/cmtl/news/
- **Contact (public):** agnanaskandan@wpi.edu (published in journal articles).
- **Why it matters:** Compressible mixture-model cavitation CFD expertise relevant to modelling ventilated-cavity closure and washout transients, where incompressible VOF often struggles.

## C. Funded projects

### 1. Developed tip-vortex cavitation prediction — ONR N00014-18-1-2276 / N00014-21-1-2488 (UT Austin, Kinnas) — **Medium**
- **Agency/programme:** US Office of Naval Research (programme officer Dr Ki-Han Kim, per acknowledgements), plus Phases VIII–IX of the Consortium on Cavitation Performance of High-Speed Propulsors.
- **Objectives:** Panel-method prediction of unsteady developed tip-vortex cavitation on hydrofoils/propellers, its growth/collapse under realistic inflow, and induced hull pressure fluctuations.
- **Amount/dates/status:** Not publicly verified in sources retrieved; award numbers indicate 2018 and 2021 starts. Do not assume amounts.
- **Source:** Kim & Kinnas symposium paper acknowledgements. https://www.researchgate.net/profile/Seungnam-Kim-4/publication/362582344_Prediction_of_Developed_Tip_Vortex_Cavitation_and_Its_Induced_Hull_Pressure_via_a_Boundary_Element_Method/links/639a544911e9f00cda455754/Prediction-of-Developed-Tip_Vortex_Cavitation_and_Its_Induced_Hull_Pressure_via_a_Boundary_Element_Method.pdf
- **Relevance:** Tip-vortex cavity dynamics underpin tip-vortex-induced ventilation; ONR's sustained funding signals continued naval interest in vortex-cavity modelling.

### 2. KRISO twisted-rudder and submarine-propeller programmes — PNS3840 / PGS4261 (Korea) — **Medium**
- **Agency:** KRISO dual-use technology project "Three-dimensionally curved twisted-rudder technology" (PNS3840) and "Future Submarine Low Noise Propeller Research Laboratory" (PGS4261), funded by the Defense Acquisition Program Administration and Agency for Defense Development; also Ministry of Trade, Industry and Energy support.
- **Objectives:** Cavitation performance of twisted rudders and low-noise submarine propellers, including tip-vortex cavitation inception scaling.
- **Amount/dates/status:** Not publicly verified; active at least through the 2021–2024 publications retrieved.
- **Source:** Park et al. (2021) funding acknowledgements. https://www.mdpi.com/2076-3417/11/16/7332/xml
- **Relevance:** Rudder/appendage tip-vortex cavitation is the closest funded analogue to foil tip-vortex ventilation; scaling-law work may transfer.

### 3. FOREMAST — Horizon Europe Grant Agreement 101138261 — **Low**
- **Agency/programme:** EU Horizon Europe Research and Innovation Action (call HORIZON-CL5-2023-D5-01), coordinated by INLECOM Group, 16 partners from 10 European countries.
- **Objectives:** Small, Flexible, Automated Zero-Emission (SFAZ) vessels for inland/coastal freight, with living labs in Ghent and Caen and a virtual lab for the Danube Delta. No hydrofoil component verified — included as adjacent zero-emission small-vessel context only.
- **Dates/status:** 1 January 2024 – 31 December 2026 (ending this month). Amount not verified in sources retrieved.
- **Source:** https://alice-logistics.eu/activities/alice-projects/foremast/
- **Relevance:** Tier 3 for ventilation physics; relevant as a signal of where EU waterborne funding is going (autonomous small vessels) and a potential application context for foiling cargo craft.

## Notes
- No deadline within the next 7 days arises from this report. FOREMAST ends 31 December 2026.
- Emerging direction (interpretation): December 2026 literature shows propeller-ventilation modelling in waves (ventilation onset delay zone, VODZ) being carried into ship-motion/power-system simulation — ventilation is migrating from foil physics into vessel-level digital-twin models. To be examined in detail in a future run.
