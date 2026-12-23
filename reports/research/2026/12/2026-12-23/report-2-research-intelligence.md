# **Report 2 — Research Intelligence** — 23 December 2026

## A. Literature
### 1. Getting out of the water: waves, vortices and the take-off of a parawing foil board — Reali (2026) — **High**
- Organization/location: not stated in the arXiv record retrieved.
- Official source URL: https://arxiv.org/abs/2612.30781v1
- Publication date: submitted 16 December 2026, arXiv:2612.30781 [physics.flu-dyn] (preprint, not peer-reviewed as far as stated).
- Verified findings: Two reduced models — the board as a moving pressure patch radiating linear gravity waves, the foil as a thin plate shedding a free vortex wake (Knoller–Betz flapping propulsion, Wagner/Theodorsen lift delay, reverse von Kármán street) — coupled to the board equations of motion reproduce take-off. Rhythmic pumping lowers the wind needed to get out of the water provided the foil stays away from stall; once foilborne, the board stays up in lighter wind than take-off requires, i.e. a take-off/maintenance hysteresis.
- Relevance: A clean, current statement of hump/take-off hysteresis for a surface-piercing-mast foil system, directly parallel to ventilation inception-vs-washout hysteresis: the condition to *enter* the foilborne (or ventilated) state differs from the condition to *sustain* it.
- Gap/idea: *Interpretation:* the model has no ventilation or free-surface piercing of the foil itself; adding a ventilation lift-loss term at shallow submergence would test whether the predicted light-wind sustain margin survives air ingress.
- Eligibility/deadline/funding: not applicable / not stated. Recommended next action: skim the coupled model assumptions as a template for a reduced-order take-off-plus-ventilation-margin model.

### 2. Experimental investigation of the formation and collapse process of a freely closed ventilated supercavity — Li, Wang & Wei (2025) — **High**
- Organization/location: not stated in the record retrieved (Physics of Fluids 37, AIP Publishing).
- Official source URL: https://explore.openaire.eu/search/publication?pid=10.1063%2F5.0309002
- Publication date: 1 December 2025. DOI: 10.1063/5.0309002.
- Verified findings: Five closure modes identified — foam cavity (FC), hybrid foam/re-entrant jet (FCRJ), re-entrant jet (RJ), hybrid twin-vortex/re-entrant jet (TVRJ), twin vortex (TV). Formation evolves FC → FCRJ → RJ → TVRJ → TV and collapse reverses the sequence. Formation speed increases with ventilation coefficient CQ, while Froude number mainly affects collapse speed. Internal pressure is higher in FC, lower in RJ, and rises as the cavity elongates; high-frequency pressure energy dominates in FC, vanishes in RJ, and reappears as evenly spaced peaks in TV from standing-wave resonance.
- Relevance: A closure-mode *path* taxonomy with pressure signatures — the ventilated-cavity analogue of formation/elimination mechanism classification for surface-piercing foils, and a warning that closure state depends on the direction of approach (hysteresis), not only on instantaneous CQ/Fr.
- Gap/idea: *Interpretation:* test whether the FC→TV ordering maps onto partially-to-fully ventilated transitions on a foil when air supply is through the free surface rather than injected, and whether the RJ pressure minimum marks washout susceptibility.
- Eligibility/deadline/funding: not applicable / not stated. Next action: extract the CQ–Fr closure map and compare with Gawandalkar et al. 2025 (reported 15 December).

### 3. Performance of a family of surface piercing propellers — Ferrando, Crotti & Viviani (2007) — **High**
- Organization/location: Università degli Studi di Genova (DINAV), Genoa, Italy; ICMRT'07 conference paper (Session C).
- Official source URL: https://media.salvex.com/auction/d/1829839/182983851_720893.pdf
- Publication date: 2007 (related journal/conference versions dated 2006 in later citations; the full text retrieved is the ICMRT'07 version).
- Verified findings: Systematic experimental series of 4- and 5-blade surface-piercing propellers, pitch ratio 0.8–1.4, varying immersion depth and shaft inclination. Regression equations relate thrust and torque coefficients to advance coefficient above the critical (partial-to-full ventilation transition) value; Weber-number influence is assessed and confirms earlier work that We matters for the critical advance coefficient and for fully-ventilated thrust/torque. Later reviews summarise the same programme as finding an empirical relation for the transition point.
- Relevance: One of the few systematic, regression-ready datasets across geometry/immersion/inclination for ventilated lifting surfaces — usable as a scaling check (Fr, We, immersion) for hydrofoil ventilation regime boundaries, and the source of design equations still used to size SPPs.
- Gap/idea: *Interpretation:* re-plot the critical advance coefficient against immersion and We alongside foil inception data in common loading coordinates to see whether one transition correlation spans rotating and fixed foils.
- Eligibility/deadline/funding: not applicable. Next action: extract the regression equations and trial matrix (36 trials in the series as reported) for the benchmark dataset.

### 4. Free surface proximity effects on flow dynamics around a flat plate — Samsam-Khayani & Seyed-Aghazadeh (2025) — **Medium**
- Organization/location: Department of Mechanical Engineering, University of Massachusetts Dartmouth, MA, USA.
- Official source URL: https://par.nsf.gov/servlets/purl/10650373
- Publication date: Journal of Fluid Mechanics 1010, A26, 2025. DOI: 10.1017/jfm.2025.270.
- Verified findings: Time-resolved 2D PIV of a stationary flat plate near a free surface over angle of attack 0–35°, Re ≈ 10^3–3×10^4, and varying proximity H*. The paper targets flow asymmetry induced by free-surface proximity for streamlined bodies, noting few prior studies of streamlined structures (vs bluff bodies) near free surfaces; companion 2024 work by the same authors showed flexibly mounted pitching/plunging plates near a surface have reduced limit-cycle amplitudes and instability shifted to higher reduced velocities as submergence decreases.
- Relevance: Controlled near-surface separation/asymmetry data at the pre-ventilation stage — the separated, sub-atmospheric region ventilation needs — plus an FSI-near-surface thread complementing Michigan hydroelastic work.
- Gap/idea: *Interpretation:* their proximity parameterisation could frame a CFD sweep of suction-side pressure minimum vs submergence to predict where a surface connection would first feed air.
- Eligibility/deadline/funding: not applicable; NSF-supported (see project entry below). Next action: read alongside the 2024 JFM fluid–structure–surface paper.

### 5. The high-speed submerged hydrofoil in a fluid of finite depth — Marshall & Johnson (2026) — **Medium**
- Organization/location: Department of Mathematics, University College London, UK.
- Official source URL: https://discovery.ucl.ac.uk/id/eprint/10222942/
- Publication date: Proceedings of the Royal Society A 482(2338), article 20250959, 2026 (accepted 18 March 2026). DOI: 10.1098/rspa.2025.0959. Open access.
- Verified findings: Closed-form (conformal-map/Schottky-group) solution for steady 2D irrotational attached free-surface flow past a fully submerged hydrofoil above a rigid bottom, in the infinite-Froude-number limit, for arbitrary depth, foil length, angle of attack and height above the bottom; four mapping parameters are found numerically. An integral gives lift coefficient; solutions show significant free-surface and ground-effect phenomena and multiple solutions for identical external parameters. Both infinite-depth limits (removing surface or bottom) are discussed.
- Relevance: An exact attached-flow baseline for shallow-water/river foiling where bottom proximity and free surface compete — and a reminder that even inviscid attached flow admits multiple solutions, a mathematical cousin of bistable ventilation.
- Gap/idea: *Interpretation:* use the lift-vs-submergence curves as the fully-wetted branch against which CFD ventilated-branch lift loss can be measured in finite depth.
- Eligibility/deadline/funding: not applicable / not stated. Next action: note the multiple-solution parameter ranges; check supplementary material (figshare DOI given in paper).

### 6. The shape of cavities in supercavitating flows — Tulin (1965) — **Medium**
- Organization/location: Hydronautics, Inc., USA; Technical Report 121-5, April 1965 (abridged version presented at XI ICTAM, Munich, September 1964).
- Official source URL: https://foils.org/wp-content/uploads/2017/11/0159-Shape-of-Cavities-in-Supercavitating-Flows.pdf
- Publication date: April 1965.
- Verified findings: Theory of steady planar cavities with and without gravity (longitudinal and transverse fields), motivated by supercavitating/ventilated propellers, turbines and hydrofoils. Headline result: in a transverse gravity field, the Helmholtz (zero cavitation number) cavity behind a small drag-only forebody has finite length corresponding to a definite Froude number based on cavity length, and the cavity deflects in the same sense as gravity — contrary to intuition. Also treats dragless cavities and lift effects, and notes first-order theory for a foil beneath a free surface (Yim 1964) agreeing well with experiment.
- Relevance: The theoretical root of gravity/Froude effects on ventilated cavity shape and closure — why cavity length and deflection cannot be scaled on cavitation/ventilation number alone near a free surface.
- Gap/idea: *Interpretation:* compare Tulin's finite-length gravity closure with modern CFD cavity-length-vs-Fr data (e.g. the SJTU ventilated-cavity work reported 20 December) to see where viscous/entrainment effects take over.
- Eligibility/deadline/funding: not applicable. Next action: read the transverse-gravity section; follow Yim (1964) foil-beneath-free-surface theory, still unretrieved.

## B. Research groups and collaborations
### 1. Fluid-Structure Interactions Research Laboratory, UMass Dartmouth — Seyed-Aghazadeh — **Medium**
- Organization/location: University of Massachusetts Dartmouth, Mechanical Engineering, Dartmouth, MA, USA. PI: Banafsheh Seyed-Aghazadeh (director, FSI Lab; public contact on official directory page).
- Official source URL: https://www.umassd.edu/directory/bseyedaghazadeh/
- Current activities: Fluid–structure–surface interaction of flexible bodies at the air–water interface; free-surface proximity effects on flat plates/hydrofoils (JFM 2024, 2025 above); flow-induced vibration energy harvesting; a 2026 undergraduate study of a NACA 0015 hydrofoil near a free surface (hydrogen-bubble visualisation; flow stayed attached close to the surface where it separated deeper — reported via university social post, not a peer-reviewed source).
- Capabilities: Water tunnel with PIV and flow visualisation; experimental–numerical FSI campaigns.
- Relevance: A US group explicitly funded to study the coupled structure/free-surface physics that precedes and modulates ventilation, within day-trip distance of Stevens. Worth attention for FSI-near-surface methods and potential collaboration on flexible surface-piercing foils.
- Eligibility/deadline/funding: NSF CAREER and ONR YIP awards listed on her official page (see project entry). Recommended next action: read the 2024/2025 JFM pair; no contact made.

### 2. EPFL HEAD-Lab and Laboratory of Fluid Mechanics and Instability (LFMI) — Yim & Gallaire — **Medium**
- Organization/location: École Polytechnique Fédérale de Lausanne (EPFL), Lausanne, Switzerland. Researchers: Eunok Yim (HEAD-Lab, Hydro Energy and Applied Fluid Dynamics) and François Gallaire (LFMI).
- Official source URL: https://arxiv.org/html/2603.14434
- Current activities: Reduced-order modelling of pump-foil dynamics (arXiv:2603.14434, March 2026): coupled surge/heave/pitch model with quasi-steady lift/drag, buoyancy and rotational effects, predicting sustained stable propulsion at modest forcing; front wing provides lift, rear wing provides pitch stability via moment arm. LFMI also works on free-surface/hull wave-drag interaction theory.
- Capabilities: Analytical/reduced-order modelling, stability analysis; HEAD-Lab is EPFL's hydro-energy laboratory (facilities not detailed in sources retrieved).
- Relevance: An emerging European node applying instability theory to foiling craft dynamics and take-off/sustain conditions — complementary to CFD-heavy ventilation work and relevant to control/stability framing.
- Eligibility/deadline/funding: not stated. Next action: read the pump-foil preprint as literature in a future run; watch for experimental follow-up.

### 3. Australian Maritime College Cavitation Research Laboratory, University of Tasmania — Venning programme — **High**
- Organization/location: Australian Maritime College (AMC), University of Tasmania, Launceston, Tasmania, Australia. Primary supervisor named: Dr James Venning. (AMC/Binns/Brandner reported 11 December; this is a new named programme/supervisor within that facility.)
- Official source URL: https://www.utas.edu.au/research/degrees/available-projects?id=12401
- Current activities: "Trans-cavitating hydrofoils for high-performance sailing" — experimental and numerical programme to optimise transition between sub- and super-cavitating regimes, explicitly studying *air ventilation as a mechanism for a controlled, smooth transition* to supercavitation at lower speeds, in the AMC cavitation tunnel, described by UTAS as uniquely advanced for air-ventilation experiments. A sibling project covers FSI of non-cavitating and cavitating lifting surfaces with new unsteady-load/deflection instrumentation.
- Capabilities: Cavitation Research Laboratory tunnel with air-ventilation capability; numerical programme alongside.
- Relevance: One of very few groups framing ventilation as a *useful, controlled* transition mechanism rather than purely a failure mode — directly relevant to ventilation inception/washout control and to sailing-foil applications.
- Eligibility/deadline/funding: the PhD project listing is closed/under assessment, domestic-student type, scholarship $34,315 p.a., apply-by was 1 October 2026 — i.e. not an open opportunity for an international student; reported here as research-programme intelligence only. Next action: watch for publications/outputs from the Venning programme; no contact made.

## C. Funded projects
### 1. CAREER: Fluid-Structure-Surface Interactions of Flexible Bodies at the Air-Water Interface — NSF — **Medium**
- Organization/location: University of Massachusetts Dartmouth, MA, USA. PI: Banafsheh Seyed-Aghazadeh.
- Official source URL: https://www.umassd.edu/news/2022/banafsheh-seyedaghazadeh-nsf-career-award.html
- Funding agency/programme: US National Science Foundation, CAREER programme. Amount: $506,972 (intended award as announced January 2022; also listed on her official directory page). Start/completion dates: not stated in sources retrieved; status therefore not verified as currently active — the 2024/2025 JFM outputs above are consistent with work under this theme.
- Objectives: Unveil fluid–structure–surface interaction physics for flexible structures operating near free surfaces, including near-surface energy-harvester arrays and underwater soft robots. A related ONR Young Investigator award ($508,936 over three years, announced March 2022) funds FSI of highly flexible wings.
- Relevance: US federal money explicitly targeting the structure/free-surface coupling that modulates ventilation onset on flexible foils; a funding-direction signal and a potential collaboration host.
- Eligibility/deadline: not an open call (awarded grant). Recommended next action: verify current status via NSF Award Search before citing as active.

### 2. ARROW — Autonomous Rapid Recognition Operation Warship — European Defence Fund — **Medium**
- Organization/location: Coordinated by SEAir Solutions (France); 10 entities (8 SMEs, 2 RTOs) from 8 EU/associated countries including C&V Defence (Belgium), D3 Applied Technologies (Spain), Knierim Yachtbau (Germany), Maritime Robotics (Norway), Riga Technical University, TalTech.
- Official source URL: https://cnv-defence.eu/en/safeguarding-europes-shores-arrow-project-officially-launched/
- Funding agency/programme: European Defence Fund (EDF), grant agreement 101168211 (awarded 2023, kick-off 1 July 2025, Brussels; indirect management by European Defence Agency). Amount: €7.5 million EU budget as reported by consortium members. Dates: prototype construction expected to start by end of 2026 (consortium update, July 2026), sea trials/qualification reported for 2027, platform delivery aimed by 2028.
- Objectives: 12 m autonomous/crewed hydrofoil USV, 35–45 knots, 400 nmi range, retractable foils with electric pod propulsion on the foils, low wake/visibility; builds on the earlier EDIDP TRANSFLYTOR design study (2021–2023, €2.1 million as reported).
- Relevance: A large, current European programme putting retractable surface-piercing foil systems (struts crossing the free surface, podded propulsion) into rough-sea naval service — ventilation/stall margins at 35–45 knots in waves are a core unspoken design risk. *Interpretation:* sea-trial reporting in 2027 will be a valuable public signal on foil ventilation behaviour at scale.
- Eligibility/deadline: defence consortium, not an open academic opportunity; export-control/defence restrictions would apply — not suitable as a direct target. Next action: monitor public trial reports only.

### 3. ECOFOIL — Development of an Efficient Composite Hydrofoil with an Innovative Leading Edge — Irish Marine Institute — **Low**
- Organization/location: ÉireComposites (Ireland, coordinator) with Artemis Technologies (hydrofoil design and computational modelling lead).
- Official source URL: https://www.eirecomposites.com/project/ecofoil/
- Funding agency/programme: Irish Marine Institute. Amount: €299,925 over 36 months. Start/completion dates: not stated on the project page retrieved; project lead named in a 2026 webinar listing as Faelan Stewart (ÉireComposites).
- Objectives: Enhanced leading-edge design for carbon-fibre hydrofoils for electric boats — long-term performance/reliability (leading-edge erosion/protection) to enable broader sustainable maritime transport adoption.
- Relevance: Leading-edge condition governs suction peaks, separation and hence ventilation inception; a funded programme treating the leading edge as a designed, protected component is a useful industry signal, though the focus is materials/erosion rather than ventilation physics.
- Eligibility/deadline: industry project, no open call stated. Next action: note only; watch for published leading-edge geometry/protection results.
