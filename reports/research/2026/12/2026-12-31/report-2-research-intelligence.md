# Report 2 — Research Intelligence — 2026-12-31

No new December 2026 surface-piercing ventilation journal paper was found beyond the TU Delft and SJTU work already reported, and the December flapping-foil arXiv items surfaced today were already reported. Today's value is closing yesterday's leads: the TAP programme synthesis, the origin of trailing-vortex air-demand theory, and a 2026 result on protrusion-anchored ventilated cavities.

## A. Literature

### 1. Recent Studies of Struts and Foils for High Speed Hydrofoils
- Authors / year: Young T. Shen and Raymond Wermter, 1976. AIAA/SNAME Advanced Marine Vehicles Conference, Arlington, Virginia, 20–22 September 1976, paper 76-851 (also cited as Marine Technology Society Journal, 1979).
- Source: http://foils.org/wp-content/uploads/2017/12/Recent-Studies-of-Struts-and-Foils-For-High-Speed-Hydrofoil-71210.pdf
- **Relevance:** Tier 1
- Verified findings: Synthesis of the DTNSRDC three-year strut-foil programme (see 30 December report, Funded projects item 2). The evaluation included hydrodynamic loads and model tests covering hydrodynamic efficiency, cavity stability, side force and the ventilation envelope, and strut flutter. The authors state that avoiding cavitation on a subcavitating foil is extremely difficult much above 50 knots at practical submergence, and that section shapes in US naval craft had mostly been taken from NACA design literature (e.g. the 16 Series).
- Why it matters: This is the programme-level statement that ventilation envelope, cavity stability and flutter were treated as coupled design constraints — a useful framing citation for why ventilation cannot be assessed from steady lift loss alone.
- Gap: Full quantitative results were not extracted today; the PDF is OCR-degraded.

### 2. Effect of surface protrusions on the formation and evolution of ventilated attached cavities over a curved wall
- Authors / year: Hao Xu, Zhikun Cai, Zhou Zhou, Tiezhi Sun and Guiyong Zhang, 2026, Physics of Fluids 38, 103302 (1 October 2026). Dalian University of Technology.
- Source: https://pubs.aip.org/aip/pof/article-abstract/38/10/103302/3405727/Effect-of-surface-protrusions-on-the-formation-and?redirectedFrom=fulltext
- **Relevance:** Tier 2
- Verified findings: Large-eddy simulation with the Schnerr–Sauer cavitation model, validated against water-tunnel data (mean wall-pressure errors about 2–13%). Without a protrusion, near-wall gas only attached transiently and shed, never forming a persistent attached cavity; with a protrusion, its low-pressure recirculating wake accumulated gas into a persistent attached cavity. Cavity volume depended strongly on ventilation-hole position, peaking at a downstream distance of four protrusion heights (2.36×10⁻² m³) versus 1.19×10⁻² m³ at the largest distance tested.
- Why it matters: A fence-like protrusion can *anchor* ventilation rather than only suppress it, depending on where air is supplied relative to the recirculation zone — the inverse of the usual suppression-fence assumption, and relevant to interpreting fence CFD.
- Interpretation (labelled): Curved-wall configuration, not a surface-piercing foil; transfer to foil fences is interpretation.

### 3. The Design of Hydrofoil Cross Sections as a Function of Cavitation Number, Lift, and Strength
- Authors / year: Thomas G. Lang, 1969. AIAA Paper No. 69-396, Seattle, 21–23 May 1969. Naval Undersea Research and Development Center.
- Source: https://foils.org/wp-content/uploads/2017/12/Design-of-Hydrofoil-Cross-Sections-As-a-Function-of-Cavitation-Number-Lift-and-Strength-71225.pdf
- **Relevance:** Tier 2
- Verified findings: Graphs and equations for quickly determining the minimum-drag form of noncavitating and supercavitating hydrofoils at high Reynolds number with fully turbulent boundary layer. A single classification parameter is derived, and hydrofoil cross sections are classified into six basic design forms, five of them cavitating — including the supercavitating form analysed by Tulin and Burkart (upper surface entirely in cavity, lower surface fully wetted) and a cavitating nonlifting strut form. Structural strength enters the selection alongside cavitation number and lift.
- Why it matters: The historical section-selection logic that modern foil choice inherits; useful when justifying why a given section family is expected to ventilate or cavitate in a particular regime.
- Gap: Whether the classification parameter predicts ventilation onset (as opposed to cavitation regime) is not stated in the material retrieved.

### 4. Investigation of the Behavior of Ventilated Supercavities
- Authors / year: Ellison Kawakami and Roger E. A. Arndt, 2011, Journal of Fluids Engineering 133(9), 091305. Saint Anthony Falls Laboratory, University of Minnesota. Companion MSc thesis, January 2011.
- Source: DOI 10.1115/1.4004911; thesis https://conservancy.umn.edu/server/api/core/bitstreams/5472d636-ac32-4df2-8d76-7d4626432257/content
- **Relevance:** Tier 2
- Verified findings: Artificial supercavitation behind a sharp-edged disk; supercavity shape, closure and ventilation requirements versus Froude number. Two methods of computing ventilated cavitation number were compared (direct pressure/velocity measurement versus cavity-geometry inference). Supercavitation parameters, especially the minimum obtainable cavitation number, are strongly affected by tunnel blockage.
- Why it matters: A quantified warning that blockage contaminates the headline ventilation parameter itself, not just forces — directly relevant when comparing CFD domains or tunnel data at different blockage ratios.
- Recommended next action: State blockage ratio alongside any cavitation number taken from tunnel literature.

### 5. Air entrainment at the rear of a steady cavity
- Authors / year: R. Cox and W. Clayden, 1956. Proceedings of the Symposium on Cavitation in Hydrodynamics, London.
- Source: cited in https://core-varnish-new.prod.aop.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/an-experimental-investigation-into-supercavity-closure-mechanisms/2252BEAB5880C21EA391769E1585B9F5
- **Relevance:** Tier 2
- Verified findings (via citing sources): Origin of the twin/trailing-vortex closure description: gravity lifts the cavity, the resulting velocity difference between upper and lower cavity surfaces discharges circulation into two counter-rotating trailing vortex tubes through which gas is continuously evacuated. The 1964 SAFL follow-up report extended the Cox–Clayden analysis (as extended by Campbell and Hilborne, item 6) for predicting air requirements of trailing-vortex cavities and found good agreement with experiment from both theoretical and semiempirical expressions.
- Why it matters: This is the theoretical root of air-demand prediction for the closure mode most relevant at moderate Froude number; later correlations descend from it.
- Gap: Original 1956 text not retrieved today.

### 6. Air entrainment behind artificially inflated cavity
- Authors / year: I. J. Campbell and D. V. Hilborne, 1958. Proceedings of the Second Symposium on Naval Hydrodynamics, Washington.
- Source: cited in https://conservancy.umn.edu/server/api/core/bitstreams/5472d636-ac32-4df2-8d76-7d4626432257/content
- **Relevance:** Tier 2
- Verified findings (via citing sources): From empirical considerations, the first (re-entrant-jet) air-entrainment mode was suggested to occur when σ·Fr > 1 and the second (twin-vortex) when σ·Fr < 1. Their air-entrainment model correlates circulation to the buoyant load on the cavity, conserves that circulation into the twin vortex tubes, and estimates entrainment as vortex-core area times mean axial velocity through the tube; it remains a frequently applied model.
- Why it matters: The σ·Fr = 1 closure-mode boundary is a simple, testable criterion to check against simulated or measured closure transitions before invoking more complex explanations.
- Interpretation (labelled): Derived for axisymmetric cavities; applicability to surface-piercing foil cavities, where the free surface supplies air directly, is not verified.

## B. Research groups and collaborations

### 1. School of Naval Architecture and Ocean Engineering, Dalian University of Technology
- Organisation / location: Dalian University of Technology, Dalian, China. Key researchers in retrieved sources: Tiezhi Sun (suntiezhi@dlut.edu.cn, published in a 2020 paper), Hao Xu, Guiyong Zhang, Li Zou.
- Source: https://pubs.aip.org/aip/pof/article-abstract/38/10/103302/3405727/Effect-of-surface-protrusions-on-the-formation-and?redirectedFrom=fulltext
- **Relevance:** Tier 2
- Verified: Sustained LES-based programme on ventilated and cavitating flows: positive effects of ventilated cavitation around a NACA66 hydrofoil (Ocean Engineering, 2020), modulated ventilation effects on cavity dynamics and noise (Physics of Fluids, 2021 — sinusoidal ventilation-rate modulation changes shedding period, slightly improves lift/drag, imposes periodicity on hairpin vortices), free-surface effects on NACA66 cavitation (2020 — free surface suppresses cavitation intensity and increases shedding frequency at fixed cavitation number), composite-hydrofoil cavitation FSI (2023), and the 2026 protrusion-anchored cavity work (Literature item 2).
- Why it matters: One of the few groups publishing across ventilated cavitation, free-surface interaction and FSI together, with a consistent LES + Schnerr–Sauer methodology that makes their results mutually comparable.
- Contact: suntiezhi@dlut.edu.cn (published in journal article).

### 2. Computational Fluid and Aerodynamics Laboratory (CFAL), Embry-Riddle Aeronautical University
- Organisation / location: Embry-Riddle Aeronautical University, Florida, USA. Director: Michael P. Kinzel, Associate Professor of Aerospace Engineering (also adjunct at University of Central Florida).
- Source: https://www.cfalresearch.com/people/michael-kinzel/
- **Relevance:** Tier 2
- Verified: Kinzel's background is multiphase CFD originally applied to rotorcraft and high-speed torpedoes, including the Penn State ARL supercavitating-flow work in Funded projects item 2 below. CFAL project list includes ONR cavity–rocket interaction for supercavitating underwater vehicles (completed 2013–2019) and high-speed supercavitating vehicle CFD (completed 2005–2012); current listed projects run to 2026 but are mostly outside hydrofoil ventilation.
- Why it matters: A US-based multiphase-CFD group with direct ventilated-supercavity modelling lineage, now in an academic (rather than laboratory) setting.
- Contact: not stated in sources retrieved.

## C. Funded projects

### 1. Joint hydrodynamic research agreement on surface-piercing hydrofoil ventilation, TU Delft
- Organisation / location: Delft University of Technology (Process & Energy and Maritime & Transport Technology departments), Delft, Netherlands. Researchers: Manuel Aguiar Ferreira, Carlos Navas Rodríguez, Gunnar Jacobi, Daniele Fiscaletti, Arnoud Greidanus, Jerry Westerweel.
- Funding: Joint agreement for hydrodynamic research by the Dutch Olympic Committee*Dutch Sports Federation (NOC*NSF), the Royal Netherlands Watersport Association (Koninklijk Nederlands Watersportverbond), and TU Delft. Amount: not stated. Start/completion dates: not stated.
- Source: https://research.tudelft.nl/en/publications/on-the-ventilation-of-surface-piercing-hydrofoils-under-steady-st
- **Relevance:** Tier 1
- Verified: This agreement funded the steady-state surface-piercing ventilation study already reported (Journal of Fluid Mechanics 1028, A25, 2026) and its open dataset (4TU.ResearchData, 25 January 2026, DOI 10.4121/065ad4d4-224e-4984-a59d-6850db9dd1a8). The stated application is helping foil-class sailing athletes avoid ventilation conditions. Current status beyond the 2026 outputs: not stated.
- Why it matters: It identifies who is paying for the most directly relevant current ventilation experiments — Olympic sailing performance, not naval or ferry programmes — which explains the parameter range chosen and suggests where follow-on work would be funded.
- Status: outputs published 2026; continuation not stated.

### 2. Advancement and Application of Multi-Phase CFD Modeling to High Speed Supercavitating Flows (ONR N00014-09-1-0042)
- Organisation / location: Pennsylvania State University Applied Research Laboratory, State College, Pennsylvania, USA. Jules W. Lindau and Michael P. Kinzel.
- Funding: US Office of Naval Research grant N00014-09-1-0042 (programme manager Ronald Joslin), with earlier support under N00014-07-1-0134. Amount: not stated. Period covered: October 2008 – December 2013 (final report 13 August 2013).
- Source: https://www.scribd.com/document/435979334/undefined (final-report copy; DTIC original not retrieved)
- **Relevance:** Tier 2
- Verified: Multiphase CFD of artificially ventilated supercavities identified gas leakage through gaseous shear layers at the gas–water interface as the major entrainment mechanism, including for twin-vortex cavities and cavities interacting with bodies, and produced a gas-entrainment model with shear-layer and pressure-driven components (the latter consistent with Cox–Clayden theory, Literature item 5). The final model captured hysteresis over a wide range of Froude numbers.
- Why it matters: Shear-layer leakage is a mechanism that interface-capturing CFD can easily under- or over-resolve depending on interface treatment; this programme's hysteresis capture is a benchmark claim worth checking any ventilated-cavity simulation against.
- Status: completed (2013).

## Notes
- Searches today covered December 2026 new papers (none new beyond Delft/SJTU already seen), Shen–Wermter 1976, Lang 1969, Cox–Clayden/Campbell–Hilborne air-demand origins, Kawakami–Arndt 2011 blockage, Dalian and Embry-Riddle groups, TU Delft NOC*NSF funding, and ONR Penn State supercavitating CFD. The ERC Consolidator Grant 725183 identity remains unverified.
- Next leads: Altmann & Elata effects of ambient conditions, gravity and struts on ventilated hydrofoils (full text); Dobay & Baker 1974 special problems in supercavitating hydrofoil design; Wosnik et al. 2003 ventilated supercavitating vehicle; Lee et al. 2016 cavitator-configuration comparison.
