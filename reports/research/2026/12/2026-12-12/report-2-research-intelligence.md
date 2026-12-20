# **Report 2 — Research Intelligence** — 12 December 2026

## A. Literature

### 1. The mechanism of ventilation inception on surface piercing foils — Swales, Wright, McGregor & Rothblum (1974) — Relevance: High
*Journal of Mechanical Engineering Science* 16(1), 18–24. Source: http://jglobal.jst.go.jp/en/public/201602015287217433
- **Verified findings (via secondary summaries in Belmer 2023 and Matveev 2019, both previously reported):** ventilation requires rupture of the free-surface "seal"; three rupture types were observed — at the nose, at the tail, and via the tip vortex. Foils in waves ventilated preferentially near a wave crest, attributed to downward acceleration locally changing effective angle of attack. Fences to block air ingress generally cost more drag than the ventilation resistance they buy.
- **Relevance:** this is the original source of the nose/tail/tip-vortex trigger taxonomy that the 2026 TU Delft paper (nose/tail/base) and Xiao et al. 2025 (tip-vortex-induced ventilation) are revising. Worth reading in full before framing any trigger-mechanism claim.
- **Gap / idea (interpretation):** the wave-crest inception result predates Young et al. 2023 wave Parts 1–2 by ~50 years; a direct comparison of crest-phase inception criteria across the two eras is an obvious, cheap literature contribution.

### 2. Experimental Studies of Air Ventilation of Vertical Semi-Submerged Bodies — Wetzel (1957) — Relevance: High
University of Minnesota. Source: https://experts.umn.edu/en/publications/experimental-studies-of-air-ventilation-of-vertical-semi-submerge-2/
- **Verified findings:** scale effects in ventilation of vertical semi-submerged cylinders and streamlined lifting surfaces; two ventilation types observed — "creeping" and "flash". Ventilation of vertical lifting struts is primarily a function of velocity, yaw angle, submergence and foil shape; high-yaw data correlate with chord-based Froude number, low-yaw data resisted correlation. Pressure distributions on a surface-piercing dihedral NACA 0012 showed centre of pressure moving forward as the section approaches the free surface.
- **Relevance:** creeping vs flash is an early precursor of the partial/full ventilation distinction, and the failed low-yaw correlation is exactly the regime most modern surface-piercing work occupies.
- **Gap / idea (interpretation):** re-plotting Wetzel's low-yaw data against depth-based Froude number (the modern parameter) could test whether the 1957 non-correlation was a parameter-choice artefact.

### 3. The Hydrodynamic and Hydroelastic Responses of Rigid and Flexible Surface-Piercing Hydrofoils in Multi-Phase Flows — Harwood (thesis, University of Michigan; year not verified in the record retrieved) — Relevance: High
Source: https://deepblue.lib.umich.edu/items/94a9fe27-c7a5-4164-bfa2-c6d81d8d8a42
- **Verified findings:** experiments on one rigid and two flexible hydrofoils in a towing tank and a free-surface cavitation tunnel; four flow regimes defined by parametric stability regions; transitional flow and hysteresis treated through flow-stability concepts; **scaling relations developed for washout of ventilated cavities**; flow-induced vibration/lock-in from coherent vortex shedding at all speeds tested.
- **Relevance:** the washout scaling relations and the full dataset description sit behind the Harwood journal papers already reported (2016, 2019, 2020) — the thesis is where the elimination/washout side, much thinner in the journal literature than inception, is documented.
- **Gap / idea (interpretation):** washout scaling vs the Delft revised stability map's bistable boundary is a concrete quantitative check for any stability-map figure in your own writing.

### 4. Periodically plunging foil near a free surface — Cleaver, Calderon, Wang & Gursul (2013) — Relevance: Medium
*Experiments in Fluids* 54, 1491. DOI: 10.1007/s00348-013-1491-9. Open manuscript: https://purehost.bath.ac.uk/ws/files/9753275/Experiments_in_Fluids_free_surface_oscillating_airfoil_RtoR.pdf
- **Verified findings:** NACA 0012 plunging near a free surface; drag reduction follows Garrick-type parabolic trend at low amplitude Strouhal number, breaks at SrA ≈ 0.08 due to leading-edge vortex formation, smaller amplitudes preferable above SrA ≈ 0.12; first experimental documentation of vortex lock-in in this configuration; thrust reduction around unsteady parameter τ = U∞·2πf/g ≈ 0.25 where significant free-surface waves form; negligible free-surface effect beyond two chords depth.
- **Relevance:** directly on your flapping-foil side — the τ ≈ 0.25 wave-radiation penalty is the same critical value appearing in the Feng et al. lift-reversal band (τ ≈ 0.2–0.4, reported 10 Dec).
- **Gap / idea (interpretation):** Cleaver is fully submerged plunging; nobody in this set combines plunging with surface piercing, where ventilation could interact with the τ-critical wave field.

### 5. Experimental and Numerical Study of an Oscillating Foil Near the Free Surface — (2025; author list not verified in the record retrieved) — Relevance: Medium
*Journal of Sailing Technology* 10(1), 407. DOI: 10.5957/jst/2025.10.1.407. Source: https://onepetro.org/JST/article/10/01/407/794561/Experimental-and-Numerical-Study-of-an-Oscillating
- **Verified findings:** actively pitching/heaving NACA 0015 near the free surface, experiments in the Ifremer current and wave tank at Boulogne-sur-Mer across heave/pitch amplitudes, phase lag and regular waves; force measurements compared with the unsteady potential-flow code PUFFIn; mean numerical forces follow experimental trends, supporting PUFFIn for kinematics/design optimisation.
- **Relevance:** a current, validated low-fidelity route for oscillating-foil-near-surface forces — useful benchmark if you need fast flapping-foil estimates before CFD.
- **Gap / idea (interpretation):** potential flow cannot represent ventilation; the amplitude/phase envelope where PUFFIn diverges from experiment may itself mark air-ingress onset — worth checking in the full text.

### 6. Improved ventilated hydrofoils for water craft — Howes & Jenkins, EP 2259961 B1 (granted 16 Jan 2013; filed 6 Mar 2009) — Relevance: Medium
Source: https://data.epo.org/publication-server/rest/v1.2/patents/EP2259961NWB1/document.pdf
- **Verified content:** patent for deliberately ventilated hydrofoils: an upper-surface discontinuity splits fore/aft portions, the aft portion generating lift below a "super-ventilation speed" and shedding it above, with strut ventilation means feeding atmospheric air to the discontinuity; motivated by ride-height control and inconsistent cavitation/ventilation behaviour of surface-piercing foils.
- **Relevance:** the inverse design philosophy to suppression — ventilation as a passive speed limiter. Prior-art and design-space value rather than physics.
- **Gap / idea (interpretation):** the claimed super-ventilation transition speed is a testable prediction against modern stability maps; patents rarely publish the underlying data, so the gap is empirical.

## B. Research groups and collaborations

### 1. Marine Technology / Applied Hydrodynamics, Chalmers University of Technology (Gothenburg) — Relevance: High
PIs: Arash Eslamdoost (contact for foiling projects), Rickard Bensow (cavitation). Sources: https://research.chalmers.se/en/project/12405 , https://research.chalmers.se/en/project/11588
- **Verified activity:** a new 2026–2030 hydrofoil-safety project (Section C.1) explicitly naming stall and ventilation; a 2024–2025 foiling-craft test-method project with RISE; CFD/FEM validated at SSPA–RISE Maritime Center with a specialised hydrofoil test rig under development; earlier fluid–structure interaction work on carbon-fibre foils with SSPA.
- **Capabilities:** SSPA towing/cavitation facilities via RISE, HPC CFD (NAISS allocation for applied hydrodynamics incl. foiling), composite foil structural testing.
- **Why worth attention:** one of the few European groups with funded, multi-year work naming ventilation-driven lift loss as the core safety problem — a natural benchmark/collaboration target for validation data. Public contact via the Chalmers research pages above (no personal email verified here).

### 2. SINTEF Ocean, Trondheim (Norway) — Relevance: Medium
Sources: https://www.sintef.no/en/all-laboratories/towing-tanks/ , https://www.mdpi.com/2077-1312/8/1/31/htm
- **Verified activity:** large towing tank (174 m × 10 m × 5.6 m per current lab page; carriage to 6 m/s, wave maker with active absorption installed 2024, 6DOF hexapod for forced-motion tests), ocean basin and cavitation tunnel; published time-domain modelling of propeller forces under ventilation in static and heave conditions, validated in the SINTEF tank and NTNU Marine Cybernetics labs (J. Mar. Sci. Eng. 2020).
- **Relevance:** propeller/rudder ventilation rather than hydrofoils, but the heave-dynamic ventilation thrust-loss model and the hexapod forced-motion capability transfer directly to surface-piercing foil tests in waves.
- **Why worth attention:** facility access and dynamic-ventilation modelling precedent in a European shoreline institute, matching your Europe-leaning watch.

### 3. Ifremer / IRENav / ENSTA Bretagne hydrofoil consortium (Brest & Boulogne-sur-Mer, France) — Relevance: Medium
Key names from verified records: Benoît Augier (Ifremer), Patrick Bot & Frédéric Hauville (IRENav), Paolo Perali (ENSTA Bretagne/IRDL). Sources: https://onepetro.org/JST/article/10/01/407/794561/Experimental-and-Numerical-Study-of-an-Oscillating , https://www.mdpi.com/2077-1312/7/12/423/xml
- **Verified activity:** oscillating-foil-near-free-surface experiments at Ifremer Boulogne-sur-Mer with PUFFIn BEM validation (2025, Section A.5); BEM/RANS performance prediction for hydrofoils near the free surface (Applied Ocean Research 2024, with LHEEA's Wackers — already reported as a group on 10 Dec); morphing/compliant composite hydrofoil programme across IRENav–GeM–Ifremer with cavitation-tunnel testing and DIC deformation measurement.
- **Why worth attention:** the strongest current European cluster on oscillating/flapping foils near the free surface, complementary to the ventilation-focused Delft/Chalmers work.

## C. Funded projects

### 1. Safety of Hydrofoil Vessels: Hydrodynamic and Structural Considerations — Swedish Transport Administration (TRV2024/99711), 2026–2030 — Relevance: High
PI/contact: Arash Eslamdoost, Chalmers; with Nils Marco Lundqvist; collaborators RISE and Swedish Sea Rescue. Award amount: not publicly stated in the record retrieved. Source: https://research.chalmers.se/en/project/12405
- **Verified objectives:** address hydrofoil stall and ventilation causing sudden lift loss and high-speed crashes, plus cavitation, waves and shallow-water effects, using CFD/FEM validated by experiments at SSPA–RISE and a specialised hydrofoil test rig (funded under the Lighthouse/Trafikverket project below).
- **Status:** funded, running 2026–2030 (page updated 2 Oct 2026).
- **Relevance:** the most directly on-topic newly funded programme found in this reporting series — ventilation as a named safety failure mode with a five-year runway. Watch for its test-rig dataset and any open publications; a strong candidate for data comparison or a visiting/collaboration enquiry.

### 2. Safe and Sustainable Sea Transport Through Development of Test Method for Foiling Craft — Lighthouse / Swedish Transport Administration, 2024–2025 — Relevance: High
PI/contact: Arash Eslamdoost, Chalmers, with RISE. Award amount: not publicly stated in the record retrieved. Source: https://research.chalmers.se/en/project/11588
- **Verified objectives:** advanced test methods for foil tests in controlled and dynamic conditions; model-to-full-scale similarity of hydrofoil behaviour, foil performance in waves, and dynamic response in sudden descents.
- **Status:** funded for Chalmers participation 2024–2025; it is the rig/method precursor feeding project C.1.
- **Relevance:** scale-effect and wave-condition test methodology is precisely where ventilation inception data are hardest to compare across facilities.

### 3. RESHIP — energy-efficient solutions for hydrogen-powered vessels — EU Horizon Europe (Grant Agreement 101056815) — Relevance: Low
Consortium incl. Newcastle (Shi), CNR-INM (Felli), Chalmers (Eslamdoost). Source: https://pureportal.strath.ac.uk/en/publications/development-of-energy-efficient-solutions-for-hydrogen-powered-ve/
- **Verified objectives:** Tubercle Assisted Propulsors (humpback-whale leading-edge tubercles as passive flow control) plus a liquid hydrogen carrier, prototyped on a target vessel.
- **Relevance:** adjacent only — tubercle flow control on propulsors is a neighbouring passive-control idea that could, in principle, be tested for ventilation-delay on foils (interpretation). Included for the consortium overlap with known hydrofoil groups, not as core coverage.

*Search notes: NSERC (Canada) and MBIE (New Zealand) queries again returned no directly hydrofoil/ventilation-funded projects; the closest NSERC hit was an older Memorial University extreme-seas CFD Discovery Grant, not reported here as it is neither new nor foil-specific. No deadlines fall within the next 7 days for this report.*
