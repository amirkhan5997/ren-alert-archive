# **Report 2 — Research Intelligence** — 2026-12-26

No new December 2026 surface-piercing hydrofoil ventilation journal paper was found beyond the TU Delft and SJTU items already reported. Today's value is a new supply-vs-entrainment regime criterion for ventilated cavities, historical unsteady-ventilation measurements, and adjacent analytical/morphing-foil work.

## A. Literature

### 1. Regime transition between external air supply and turbulent entrainment in ventilated cavity flows
- **Relevance:** Tier 2
- Authors/year: Fei Ma, Yuchen Liu, Wenming Zhang, Jianhua Wu, Wenyan Yu (2026), *Physics of Fluids* 38, 105144, 12 October 2026.
- Organization/location: Hohai University, Nanjing, China; University of Alberta, Edmonton, Canada.
- Official source URL: https://pubs.aip.org/aip/pof/article-abstract/38/10/105144/3406363/Regime-transition-between-external-air-supply-and?redirectedFrom=fulltext
- Verified findings: Varying relative ventilation area Aa/Aw, cavity pressure deficit, cavity length and air discharge respond nonlinearly and saturate; transition from supply-limited to entrainment-limited behaviour inferred at Aa/Aw ≈ 0.101, near dimensionless cavity pressure deficit PN ≈ 0.02. Scaling Π = (Aa/Aw)/Fr^2.5 collapses supply-limited cavity-pressure data. Authors state criterion is configuration-dependent.
- Why it matters: *Interpretation:* a pressure-based indicator for when more air path no longer enlarges a cavity — directly analogous to asking whether a surface-piercing foil's ventilation is limited by air ingress path or by turbulent entrainment at closure. Testable in CFD by monitoring cavity pressure while varying strut/foil air-path geometry.
- Gap/idea: Transfer to a lifting foil (not a hydraulic cavity) is unproven; gravity, lift and free-surface breach geometry differ.
- Deadline/eligibility/funding: not stated / not applicable. Next action: note the PN ≈ 0.02 indicator as a candidate diagnostic.

### 2. Measurements of the Unsteady Force on Cavitating Hydrofoils in a Free Jet
- **Relevance:** Tier 1
- Author/year: C. S. Song (1964), Saint Anthony Falls Laboratory, University of Minnesota; Contract Nonr 710(24).
- Official source URL: https://conservancy.umn.edu/items/5fa6065c-5578-4d10-8cd1-ae0f82bf50e1
- Verified findings: Three unsteady cases — pitching oscillation, sudden ventilation, sudden angle-of-attack change. With ventilation supplied, cavity pressure oscillated at the body-oscillation frequency; without it at large mean angle/small cavitation number, cavity pressure stayed unchanged. After sudden ventilation, cavity-length and force changes lagged the cavity-pressure change, and cavity growth rate never exceeded free-stream speed.
- Why it matters: A hard kinematic bound (growth ≤ U∞) and a measured pressure→length→force lag sequence for ventilation transients — a validation target for unsteady CFD washout/inception simulations, where instantaneous cavity response is often implicitly assumed.
- Gap/idea: *Interpretation:* compare simulated inception time (cf. Delft ~0.5 s cavity establishment, previously reported) against Song's lag scaling.
- Deadline/eligibility/funding: not stated / not applicable. Next action: retrieve full report for lag data.

### 3. Investigation of flow patterns and drag reduction effects of a ventilated supercavity regulated by an extra annular hydrofoil
- **Relevance:** Tier 2
- Year: 2025, *Ocean Engineering* 319, 120186; DOI: 10.1016/j.oceaneng.2024.120186. Authors not stated in source retrieved.
- Official source URL: https://pure.bit.edu.cn/en/publications/investigation-of-flow-patterns-and-drag-reduction-effects-of-a-ve/
- Verified findings: Experiment + simulation of a disc cavitator with annular hydrofoil forming a hydrofoil-guided cavity (HC) vs regular supercavity (SC) at same Froude number and ventilation rate. HC cavity pressure is significantly higher, locally above free-stream static pressure near the foil trailing edge, internal recirculation is more intense, and overall resistance is significantly reduced.
- Why it matters: Shows a foil placed in/around a ventilated cavity can raise cavity pressure and cut drag — the inverse design lever to ventilation suppression: shaping, rather than preventing, the cavity.
- Gap/idea: *Interpretation:* relevant to T-foil/strut junctions where a horizontal foil intersects a ventilated strut cavity.
- Deadline/eligibility/funding: not stated / not applicable. Next action: note only.

### 4. A minimal model of pump foil dynamics
- **Relevance:** Tier 2
- Authors/year: Eunok Yim and François Gallaire (attribution per arXiv listing), arXiv:2603.14434, submitted 15 March 2026.
- Organization/location: EPFL, Switzerland (group previously reported).
- Official source URL: https://scirate.com/arxiv/2603.14434
- Verified findings: Coupled second-order model for horizontal/vertical translation and pitch; predicts sustained stable forward propulsion at modest forcing amplitude and small positive pitch; front wing provides most lift, rear wing is essential for pitch stability via its longer moment arm.
- Why it matters: A reduced-order unsteady foil-system model with explicit stability regimes — a template for modelling a foiling craft's coupled heave/pitch response through a ventilation-induced lift drop, at far lower cost than CFD.
- Gap/idea: No ventilation/free-surface breach physics in the model as described; adding a ventilated lift-loss state is an open extension (*interpretation*).
- Deadline/eligibility/funding: not stated / not applicable. Next action: skim for stability-regime formulation.

### 5. Supercavitating Flows — Small Perturbation Theory
- **Relevance:** Tier 2
- Author/year: M. P. Tulin (1964), *Journal of Ship Research* 7, 16–37 (published 1 January 1964 per source).
- Official source URL: https://onepetro.org/JSR/article/8/01/16/168996/Supercavitating-Flows-Small-Perturbation-Theory
- Verified findings: Historical introduction plus linearized steady supercavitating-flow theory, general solution, a nonlinear finite-cavity model, second-order theory, and flat-plate/symmetric-wedge applications with lift/drag in simple form; includes hydrofoil–airfoil equivalence and foils beneath/over free surfaces.
- Why it matters: The analytical canon behind cavity-length/lift scalings still used to sanity-check CFD; useful when a simulation's ventilated lift slope needs an independent bound.
- Gap/idea: Linearized, gravity-free assumptions limit direct use at moderate Froude numbers.
- Deadline/eligibility/funding: not stated / not applicable. Next action: reference shelf only.

## B. Research groups and collaborations

### 1. VTT Maritime team, Finland
- **Relevance:** Tier 2
- Organization/location: VTT Technical Research Centre of Finland; model tests at Otaniemi towing tank.
- Official source URL: https://www.abb.com/ie/en/company/innovation/news/strength-through-collaboration
- Verified activity: Propulsion hydrodynamics, ship energy efficiency and ship structures; strong CFD plus in-house rapid-assessment codes. From 2014 assessed paddle wheels, flapping foils and cycloidal propellers for ABB, leading to the Dynafin cycloidal product; model-test campaigns 2017–2019. Now coordinates UltraPropulsor (Section C), deepening cavitation modelling, hydrodynamic modelling, ice loads and propeller materials.
- Why it matters: A rare industrial-scale flapping-foil/cycloidal-blade CFD-plus-tank dataset lineage, with documented international hiring (noted in Report 7) — transferable unsteady-foil validation practice.
- Contact: publicly named project lead Ilkka Perälä (research scientist); email not stated in sources retrieved. Next action: monitor UltraPropulsor publications.

### 2. Department of Mathematics, University College London — Marshall and Johnson
- **Relevance:** Tier 2
- Organization/location: UCL, London WC1E 6BT, UK. Researchers: J. S. Marshall, E. R. Johnson.
- Official source URL: https://discovery.ucl.ac.uk/id/eprint/10222942/
- Verified activity: Closed-form analytical solutions for high-speed (infinite-Froude) submerged hydrofoils beneath a free surface: single foil (JFM 2023, doi:10.1017/jfm.2022.1042), tandem cascade (JFM 2024, doi:10.1017/jfm.2024.497), finite depth (Proc. R. Soc. A 2026, doi:10.1098/rspa.2025.0959, previously reported). A further accepted *Physical Review Fluids* paper on a cambered (circular-arc) hydrofoil beneath a free surface was listed as accepted; authors not stated in source retrieved.
- Why it matters: Exact free-surface/ground-effect benchmarks against which CFD lift at shallow submergence can be verified before ventilation physics is added.
- Contact: marshall.maths@gmail.com as printed on the 2026 paper. Next action: use cascade/finite-depth solutions as CFD verification cases.

### 3. University of Toronto — Patrick C. Lee smart/morphing hydrofoil work
- **Relevance:** Tier 3
- Organization/location: University of Toronto, Canada, with Arts et Métiers Sciences et Technologies as partner.
- Official source URL: https://www.mitacs.ca/our-projects/smart-hydrofoil-project/
- Verified activity: Morphing hydrofoil using piezoelectric actuators driven by electric motors for trailing-edge deformation, aiming at lift enhancement and vibration/fatigue reduction; prototype fabrication and controlled experiments building on prior numerical work.
- Why it matters: Active trailing-edge morphing is a candidate ventilation-recovery actuator; experimental lift/vibration data would be directly reusable.
- Contact: faculty supervisor Patrick C. Lee named; email not stated. Next action: monitor for experimental results.

## C. Funded projects

### 1. UltraPropulsor Co-Innovation project
- **Relevance:** Tier 2
- Organization/location: Coordinated by VTT, Finland; industrial partners ABB, Foreship, ATA Gears, Composite Solutions and Innovations.
- Official source URL: https://news.cision.com/vtt-info/r/propulsion-and-hull-design-can-significantly-reduce-shipping-emissions-and-lower-underwater-noise,c3615422
- Funding agency/programme: Business Finland Co-Innovation. Amount: €1.2 million to VTT; €4.5 million total including industry budgets. Announced 18 August 2022; end date not stated in sources retrieved; described as continuing in later ABB coverage.
- Objectives: New propulsion concepts and hull design to raise propulsive efficiency, cut emissions and underwater noise; hydrodynamic feasibility by numerical modelling and experiments, cavitation/noise modelling, propeller-blade strength methods. Project lead at VTT: Ilkka Perälä.
- Why it matters: Public money behind cavitation modelling for novel (incl. flapping/cycloidal foil) propulsors in Europe — a signal of where foil-propulsion validation funding sits.
- Eligibility/deadline: already awarded consortium; not an open opportunity. Next action: track publications.

### 2. Smart Hydrofoil Project (Mitacs Globalink Research Award)
- **Relevance:** Tier 3
- Organization/location: University of Toronto, Canada; partner Arts et Métiers Sciences et Technologies.
- Official source URL: https://www.mitacs.ca/our-projects/smart-hydrofoil-project/
- Funding agency/programme: Mitacs Globalink Research Award (Mitacs funded by Government of Canada and provinces). Amount: not stated. Dates: not stated. Status: listed as a current project page when retrieved.
- Objectives: Experimentally and numerically investigate a morphing hydrofoil with piezoelectric actuators/electric motors controlling trailing-edge deformation; modify design, fabricate prototype, test lift enhancement and vibration reduction. Supervisor: Patrick C. Lee.
- Why it matters: Small-scale funded morphing-foil experiment in Canada — a possible collaboration/data source on active foil control.
- Eligibility/deadline: not stated; not presented as an open call. Next action: note only.

### 3. Experimental and Numerical Modelling of Air Entrainment in Eco-hydraulics (NSERC Discovery)
- **Relevance:** Tier 3
- Organization/location: University of Windsor, Ontario, Canada. PI: Ram Balachandar, Civil and Environmental Engineering.
- Official source URL: https://canadaspends.com/fr/search/payments/4211QQP3E7C69TDY5C77JDW6T1
- Funding agency/programme: NSERC Discovery Grants Program – Individual, application RGPIN-2018-03994, competition year 2018. Amount: $104,000 as recorded (fiscal year 2022 installment record); total award and exact dates not stated in source retrieved. Status: historical/completed cycle.
- Objectives: Predict/control turbulence and air entrainment in free-surface flows (hydraulic jumps, fish passages, breaking waves) using Bubble Image Velocimetry and CFD models for air–water flows.
- Why it matters: Canadian air-entrainment measurement/modelling capability adjacent to foil ventilation closure entrainment; methods (bubble image velocimetry) transfer to cavity-closure gas flux measurement (*interpretation*).
- Eligibility/deadline: closed award. Next action: note methods only.
