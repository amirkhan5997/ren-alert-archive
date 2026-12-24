# Report 2 — Research Intelligence — 15 December 2026

## A. Literature

### 1. Examination of ventilated cavities in the wake of a two-dimensional bluff body using X-ray densitometry — Gawandalkar, Lucido, Jain, Poelma, Ceccio & Ganesh (2025) — Relevance: Tier 1
- **Source:** *Journal of Fluid Mechanics* 1014, A14. DOI: 10.1017/jfm.2025.10266 — https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/examination-of-ventilated-cavities-in-the-wake-of-a-twodimensional-bluff-body-using-xray-densitometry/3E820773CCFDF2F7F3DCD54FB51F65E0
- **Verified findings:** Time-resolved X-ray densitometry over Froude number and ventilation coefficient identified four cavity closure types. At low ventilation coefficient closure is wake-dominated; supercavities show interfacial perturbation near closure at higher coefficients; transitional closure is characterised by re-entrant flow whose intensity (set by flow inertia) dictates gas ejection. Using two ventilation strategies, the authors suspect wake–gas-injection interaction dominates cavity *formation*, not maintenance, resulting in ventilation hysteresis.
- **Relevance:** Direct mechanistic support for treating inception and washout as different processes — the same asymmetry underlying bistability in surface-piercing foils. The formation-vs-maintenance distinction is a clean framing for your stability-map discussion.
- **Gap/idea (interpretation):** Whether natural (free-surface-fed) ventilation shows the same formation-dominated hysteresis as injected-gas cavities, and whether gas flux at the surface seal can be measured analogously, is untested.

### 2. Internal flows of ventilated partial cavitation — Yoon, Qin, Shao & Hong (2020) — Relevance: Tier 1
- **Source:** *Experiments in Fluids* 61, 100–115 — https://cav.safl.umn.edu/publications (companion thesis: https://conservancy.umn.edu/signposting/describedby/e6aff1c4-c923-413d-a77f-03413b9fb208)
- **Verified findings:** First experimental investigation of internal flows of ventilated partial cavitation behind a backward-facing step, using fog-particle PIV. Open-cavity and two-branch-cavity regimes share forward-flow, reverse-flow, near-cavitator vortex and circulation-vortex regions, but open-cavity internal flow is highly unsteady while two-branch flow is laminar-like with Kelvin–Helmholtz instability at the internal interface. The authors suggest ventilation control could stabilise the two-branch regime by delaying its internal transition.
- **Relevance:** Internal air-phase dynamics are almost never measured in surface-piercing foil work, where the cavity is usually treated as constant-pressure. This gives a vocabulary and method (fog PIV) for that missing half.
- **Gap/idea (interpretation):** Internal circulation in a foil ventilated cavity fed from the free surface, rather than by injection, remains uncharacterised.

### 3. Hydrodynamics of Flapping Foils Undergoing Irregular Motion with Application to Wave-Assisted Propulsion — Raut, Seo & Mittal (2025, preprint) — Relevance: Tier 1
- **Source:** arXiv:2510.18710 — https://arxiv.org/abs/2510.18710v1
- **Verified findings:** Time-accurate simulations of elliptic wave-assisted-propulsion foils in irregular waves at three sea states. Irregular heaving/pitching generated greater mean thrust than energetically equivalent sinusoidal heaving; a spring-based pitch limiter outperformed an angle limiter under the same conditions. A leading-edge-vortex model was used to explain the thrust enhancement.
- **Relevance:** Most flapping-foil theory (including free-surface work) assumes sinusoidal kinematics; this shows irregular forcing is not merely a degradation but can help — relevant if your flapping cases move toward wave-realistic motion.
- **Gap/idea (interpretation):** Interaction of irregular kinematics with free-surface proximity/ventilation risk is not addressed; shallow submergence in irregular seas could combine thrust gain with intermittent ventilation.

### 4. Estimation of Ventilation Impact on Fluid–Structure Interaction for Partially Cavitating Hydrofoils — Amromin (2020) — Relevance: Tier 2
- **Source:** *Journal of Fluids Engineering* 142(11), 111203 — https://asmedigitalcollection.asme.org/fluidsengineering/article-abstract/142/11/111203/1085166/Estimation-of-Ventilation-Impact-on-Fluid?redirectedFrom=fulltext
- **Verified findings:** Quasi-linear 2D ideal-fluid analysis outside the cavity coupled to 1D compressible flow inside it and hydrofoil bending vibration, validated against Clark Y-11.7% and NACA 0015 data. Ventilation significantly mitigated force oscillations, had a smaller effect on cavity-volume oscillation, and could suppress shock-wave generation in the cavity tail.
- **Relevance:** A rare reduced-order model where cavity compressibility and structural response are coupled — a complement to the Michigan hydroelastic experiments already covered.
- **Gap/idea (interpretation):** Extension from partial cavitation to a surface-piercing ventilated cavity with a free-surface gas supply path is an obvious, unpublished step.

### 5. Improvement of Hydrofoil Performance by Partial Ventilated Cavitation in Steady Flow and Periodic Gusts — Kopriva, Arndt & Amromin (2008) — Relevance: Tier 2
- **Source:** *Journal of Fluids Engineering* 130(3), 031301. DOI: 10.1115/1.2842147
- **Verified findings:** The OK-2003 low-drag partially cavitating hydrofoil, with ventilation maintaining design cavitation number, reduced drag and raised lift-to-drag ratio (slightly below natural cavitation) and maintained high performance under moderate periodic gust perturbations simulating waves; increasing ventilation rate produced a jump in cavitation number for this foil.
- **Relevance:** Historical counterpoint to the usual "ventilation = lift loss" framing: deliberately ventilated partial cavities as a performance device, robust in unsteady inflow.
- **Gap/idea (interpretation):** Whether controlled air admission could stabilise (rather than trigger) a surface-piercing foil near inception is largely unexplored experimentally.

## B. Research groups and collaborations

### 1. Johns Hopkins University, Mechanical Engineering — Rajat Mittal & Jung-Hee Seo — Relevance: Tier 1
- **Activity:** Immersed-boundary FSI simulations of flapping foils and wave-assisted propulsion; JFM 2024 scaling laws (doi:10.1017/jfm.2024.530) plus the 2025 irregular-motion and LEV-harnessing preprints above. Public contact: mittal@jhu.edu (published on the papers).
- **Why it matters:** The leading US computational group on passive-pitching flapping foils; their LEV model and pitch-limiter design rules are directly citable/comparable for your flapping-foil work, and a plausible postdoc/collaboration target.

### 2. Flow Field Imaging Laboratory / Saint Anthony Falls Laboratory, University of Minnesota — Jiarong Hong — Relevance: Tier 1
- **Activity:** Professor of Mechanical Engineering; PI of the Flow Field Imaging Laboratory and co-PI of SAFL's cavitation and bubbly-flow group (https://twin-cities.umn.edu/news-events/expert/jiarong-hong). Work on ventilated partial/supercavitation internal flows, unsteady supercavity behaviour and novel imaging, in SAFL's high-speed water tunnel.
- **Why it matters:** Distinct from the Arndt/Wosnik SAFL coverage earlier: Hong's group owns the internal-flow imaging methodology most transferable to ventilated-cavity diagnostics.

### 3. University of Michigan, Naval Architecture and Marine Engineering — Harish Ganesh — Relevance: Tier 2
- **Activity:** Hydrodynamic cavitation, PIV and radiation-based (X-ray) measurement, compressible gas–liquid flows, data-driven augmentation of noisy datasets; current projects listed include wake cavitation via time-resolved X-ray densitometry, hydrofoil cavitation and vortex cavitation (https://name.engin.umich.edu/people/ganesh-harish/).
- **Why it matters:** Co-author of item A1 and the Michigan X-ray densitometry capability behind it; relevant if void-fraction measurement inside a ventilated cavity ever becomes part of your programme.

## C. Funded projects

### 1. Probe into Ventilated Cavitation Physics with Novel Imaging Techniques — ONR Young Investigator, Jiarong Hong (University of Minnesota) — Relevance: Tier 1
- **Agency/programme:** Office of Naval Research, 2016 Young Investigator Program (https://www.onr.navy.mil/education-outreach/sponsored-research/yip/2016-young-investigator-yip); grant N000141612755 acknowledged in the group's ventilated-cavitation papers. Amount and end date not verified from the sources retrieved.
- **Relevance:** The funding line behind the Yoon/Qin internal-flow work in A2; shows ONR's sustained interest in ventilated-cavity physics and imaging diagnostics.

### 2. CAREER: Open-source GPU-accelerated computational infrastructure for coastal fluid–structure interaction in extreme hydrodynamic conditions — NSF 2545336, Rutgers — Relevance: Tier 2
- **Agency/status:** National Science Foundation; active, 1 September 2025 – 31 December 2028 (https://www.researchwithrutgers.org/en/projects/career-open-source-gpu-accelerated-computational-infrastructure-f/). PI name and amount not verified from the sources retrieved.
- **Objectives:** High-fidelity, open-source GPU software (SPH-based) for violent free-surface flow and FSI between extreme hydrodynamic events and coastal structures.
- **Relevance:** Adjacent rather than hydrofoil-specific, but an open-source free-surface FSI capability in New Jersey, and a signal of NSF funding direction for violent free-surface computation.

### 3. Mechanics of Undersea Vehicles and Platforms — ONR, Brown University — Relevance: Tier 2
- **Agency/amount:** Office of Naval Research, combined $6.5 million over three years across three grants to Yuri Bazilevs, Kenny Breuer and Pradeep Guduru, with Dan Harris and Vikas Srivastava as area leads/co-investigators, in collaboration with NUWC Newport (announced 2021; https://engineering.brown.edu/news/2021-09-27/onr-award). Current status not verified — on the announced duration it may have concluded.
- **Objectives:** Predictive modelling of undersea vehicles, bio-inspired naval science (including flapping flexible-fin propulsion), and design/control of autonomous vehicles near air–water interfaces.
- **Relevance:** The near-interface autonomous-vehicle and flapping-fin strands overlap your free-surface/flapping interests and map another ONR-funded cluster worth watching for follow-on awards.

*No deadlines fall within the next 7 days for this report.*
