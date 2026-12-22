# **Report 2 — Research Intelligence** — 22 December 2026

## A. Literature
### 1. Review of CFD method for unsteady cavitating flows and its application to 2D hydrofoil — Hong, Cheng, Zhao, Zheng, Ji & Peng (2026) — **High**
- Organization/location: Wuhan University, China (State Key Laboratory of Water Resources Engineering and Management; see group entry below).
- Official source URL: https://www.tandfonline.com/doi/full/10.1080/19942060.2026.2698036
- Publication date: 1 December 2026 as listed by EBSCO; journal issue dated 31 December 2026, *Engineering Applications of Computational Fluid Mechanics* 20(1), article 2698036. DOI: 10.1080/19942060.2026.2698036.
- Verified findings: Reviews decades of CFD for unsteady cavitating flows — governing equations, cavitation models, turbulence modelling, volume-fraction/interface-capturing resolution, emerging Euler–Lagrangian multiscale frameworks, bubble-cluster and population-balance modelling, and molecular-dynamics-based phase-change simulation. Typical 2D hydrofoil unsteady-cavitation cases are used to show progress and persistent challenges in predicting cavitation dynamics, vortex–cavitation interaction and hydrodynamic instabilities.
- Relevance: Direct methods reference for choosing cavitation/turbulence/interface schemes before adding a free surface and ventilation; the Euler–Lagrangian multiscale discussion is the bridge between resolved ventilated cavities and dispersed air entrainment.
- Gap/idea: *Interpretation:* the review is cavitation-centred; which of its interface-resolution recommendations survive when the gas phase is atmospheric air supplied through the free surface (ventilation) rather than vapour generated in situ remains untested in the abstract retrieved.
- Eligibility/deadline/funding: not applicable / not stated. Recommended next action: read the turbulence-model and interface-capturing sections against your current solver settings.

### 2. Testing of partially submerged propellers — Kruppa (1972) — **High**
- Organization/location: 13th International Towing Tank Conference (ITTC), Berlin/Hamburg, 1972.
- Official source URL: not stated; cited in https://www.nature.com/articles/s41598-022-21959-x and https://ms.copernicus.org/articles/10/153/2019/
- Verified findings (as reported by later reviews): Introduced Froude number (and cavitation number) as effective parameters for generalising surface-piercing propeller model-test results to full scale; slight changes in immersion ratio or yaw angle affect propeller balance/efficiency and modify the critical advance coefficient at the partially-to-fully ventilated transition. Later summaries also credit Kruppa (1972) with identifying Froude, Weber and Reynolds numbers as the main non-dimensional groups.
- Relevance: The scaling-law origin for ventilated lifting surfaces: Fr, We, Re and cavitation number together — the same set that governs whether hydrofoil ventilation inception can be scaled from towing-tank models.
- Gap/idea: *Interpretation:* compare Kruppa's critical-advance-coefficient sensitivity to immersion/yaw with the Delft nose/tail/base trigger map (reported 8 December) in common Fr–loading coordinates.
- Eligibility/deadline/funding: not applicable. Next action: seek the 13th ITTC proceedings text via library/DTIC.

### 3. Surface piercing propellers: methodical series model test results — Rose & Kruppa (1991) — **High**
- Organization/location: FAST '91, 1st International Conference on Fast Sea Transportation, Trondheim, Norway, 17–21 June 1991, Vol. 2, p. 1129 (TAPIR Publishers).
- Official source URL: not stated; cited in https://www.nature.com/articles/s41598-022-21959-x
- Verified findings (as reported by later reviews): Methodical series tests on surface-piercing propellers (six-blade series with different pitch ratios in one summary), measuring forces including lateral forces; using cavitation-tunnel surface-pressure changes to match model cavitation number to full scale, they found at lower immersion depths the vertical-force-to-thrust ratio decreased while the side-force-to-thrust ratio increased. Cavitation was negligible for forces in the fully ventilated (low advance coefficient) regime for four-blade propellers.
- Relevance: A systematic force dataset across pitch/immersion in partial vs full ventilation — the propeller analogue of a hydrofoil ventilation regime map with side-force penalties.
- Gap/idea: *Interpretation:* the immersion-dependent side-force growth is a candidate scaling check for asymmetric (yawed/oblique) ventilated hydrofoil loads.
- Eligibility/deadline/funding: not applicable. Next action: locate FAST '91 proceedings; follow with Rose, Kruppa & Koushan (1993) propeller/hull interaction, not yet reported.

### 4. Ventilated Propeller Performance — Hecker & Crown (1971) — **High**
- Organization/location: Naval Ship Research and Development Center (David Taylor Model Basin), Washington DC, US; DTMB Report 3353, June 1971.
- Official source URL: https://dome.mit.edu/handle/1721.3/49321
- Verified findings: Bibliographic record verified (authors, DTMB 3353, June 1971, downloadable PDF via MIT DOME); Politis (1999, reported 21 December) summarises it as developing approximate formulae for predicting ventilated-propeller performance based on open-water test data. Full-text findings were not retrieved in this run, so no further claims are made.
- Relevance: The US Navy design-formula companion to Hadler & Hecker (1968, reported 21 December); together they are the historical baseline for partial/full ventilation performance prediction.
- Gap/idea: *Interpretation:* check whether Hecker–Crown formulae embed an explicit ventilation-regime switch or a smooth interpolation — that choice still recurs in modern reduced-order foil models.
- Eligibility/deadline/funding: not applicable. Next action: download DTMB_1971_3353.pdf from the DOME record and extract the prediction formulae and test matrix.

### 5. Modelling, testing and design of a surface piercing propeller drive — Dyson (2000) — **High**
- Organization/location: PhD thesis, University of Plymouth, UK, October 2000.
- Official source URL: https://researchportal.plymouth.ac.uk/en/studentTheses/modelling-testing-and-design-of-a-surface-piercing-propeller-driv/
- Verified findings: Four surface-piercing propellers (same pitch, expanded area ratio and diameter; different blade section, blade number and skew) tested at 30% and 50% immersion; mean side and vertical forces are each typically 20–40% of thrust (about 20% side, 40% vertical in later summaries), with considerable impact on shaft/bearing design; five-blade propellers gave higher thrust, torque and efficiency than the others tested; immersion strongly affected thrust/torque but only slightly efficiency. A transient loading model and dynamic finite-element shaft/bearing model were developed and compared with experiments.
- Relevance: Quantifies the off-axis load penalty of ventilated operation and couples it to structural design — directly analogous to ventilated hydrofoil strut/foil-root load design.
- Gap/idea: *Interpretation:* Dyson's transient load spectra could benchmark unsteady CFD force fluctuations in partially ventilated regimes, where mean loads alone are misleading.
- Eligibility/deadline/funding: not applicable / not stated. Next action: obtain thesis PDF from the Plymouth portal record.

### 6. Surface Piercing Propeller Performance — Peterson (2005) — **Medium**
- Organization/location: Master's thesis, Naval Postgraduate School, Monterey, CA, USA, September 2005.
- Official source URL: not stated; cited in https://www.mdpi.com/2077-1312/7/8/240
- Verified findings (as reported by later reviews): Using numerical calculation and experimental tests/full-scale propeller analysis, at certain speeds and small shaft yaw angles propulsive efficiency could be improved by about 3–5% compared with an angled (attack-angle) inflow at the same speed, attributed to ventilation from air suction behind the blade at the air–water interface.
- Relevance: A full-scale efficiency claim for deliberate ventilation, complementing model-scale regime work; useful when framing ventilation as sometimes beneficial rather than purely a loss.
- Gap/idea: *Interpretation:* the 3–5% figure needs the thesis's own uncertainty/scaling treatment before citation, given Kruppa's Fr/We scaling cautions above.
- Eligibility/deadline/funding: not applicable. Next action: seek the NPS thesis via DTIC/NPS repository.

## B. Research groups and collaborations
### 1. Sea-Based Energy Research Group, Babol Noshirvani University of Technology — **Medium**
- Organization/location: Babol Noshirvani University of Technology, Babol, Iran. Official source URL: https://ms.copernicus.org/articles/10/153/2019/
- Principal investigator: Rouzbeh Shafaghat (corresponding author; published email rshafaghat@nit.ac.ir in the 2023 paper retrieved).
- Current/recent activities: Surface-piercing propeller experiments in the group's purpose-built free-surface water tunnel (design described by Seyyedi & Shafaghat, 2016), including immersion-ratio/shaft-inclination tests (2019: highest efficiency at 40–50% immersion, best at 50% immersion and zero shaft inclination), blockage-ratio effects (2023), pitch-ratio/blade-number and air-duct ventilation studies.
- Capabilities: Free-surface water tunnel with calibrated dynamometer measuring thrust to 981 N, torque to 67 Nm, rotation to 3600 rpm, across shaft inclination, yaw and immersion ratio.
- Relevance: One of few groups publishing systematic free-surface-tunnel SPP datasets with explicit blockage/uncertainty treatment — a methodological comparator for ventilated-foil tunnel testing. Eligibility/sponsorship/funding: not stated.
- Next action: note the blockage-ratio correction approach for your own tunnel/CFD domain sizing; no contact made.

### 2. State Key Laboratory of Water Resources Engineering and Management, Wuhan University — Bin Ji / Huaiyu Cheng — **Medium**
- Organization/location: Wuhan University, Wuhan, China. Official source URL: https://scholars.whu.edu.cn/en/publications/review-of-cfd-method-for-unsteady-cavitating-flows-and-its-applic/
- Current activities: Unsteady cavitating-flow CFD for hydrofoils and propellers — LES of Clark-Y and twisted (Delft) hydrofoils, Euler–Lagrangian multiscale cavitation-erosion assessment (with Chalmers' Rickard Bensow as co-author in MARINE 2023 work), compressible cavitation models, and the December 2026 CFD review in Section A. Historical funding acknowledged includes National Natural Science Foundation of China grants 51576143 and 11472197 (amounts/dates not stated in sources retrieved).
- Capabilities: In-house LES/PANS cavitation solvers, Wuhan University supercomputing, multiscale bubble/erosion modelling.
- Relevance: A leading cavitation-CFD methods group whose interface/turbulence choices transfer to ventilated-cavity simulation; the Chalmers co-authorship links it to the hydrofoil-safety programme reported 12 December. Contact: published emails appear in papers retrieved (e.g. jibin@whu.edu.cn, 2017); verify currency before any use. Eligibility/sponsorship: not stated.
- Next action: track their Euler–Lagrangian work for air-entrainment modelling; no contact made.

### 3. COAST Engineering Research Group, University of Plymouth — **Low**
- Organization/location: University of Plymouth, UK. Official source URL: https://researchportal.plymouth.ac.uk/en/organisations/coast-engineering-research-group/
- Principal investigator: Professor Alison Raby (Research Group Lead).
- Current activities: Coastal and ocean engineering — offshore renewable energy, floating offshore wind, wave–structure interactions, sloshing, hydrodynamics, sediment/morphodynamics. Plymouth also holds the Dyson (2000) surface-piercing propeller thesis heritage (Section A), but no current SPP/ventilation programme was stated in sources retrieved.
- Capabilities: COAST laboratory wave/current facilities (via the FROTH project below); numerical wave–structure modelling including OpenFOAM sloshing benchmarks.
- Relevance: Indirect — aerated-water/wave-impact hydrodynamics and free-surface CFD validation rather than hydrofoil ventilation specifically; listed so the Plymouth SPP heritage is not mistaken for a current ventilation group. Eligibility/sponsorship/funding: not stated.
- Next action: treat as a wave–structure/aeration comparator only; no contact made.

## C. Funded projects
### 1. AUTOFLEX: small, autonomous, zero-emission inland vessels — Horizon Europe Grant Agreement 101136257 — **Low**
- Organization/location: Coordinated by SINTEF Ocean, Norway; nine partners from Belgium, Denmark, Germany, Greece, Norway and the Netherlands; demonstrations in the Randstad (Netherlands) and Ghent (Belgium).
- Official source URL: https://www.maritimerobotics.com/news/autoflex-press-release-transition-to-climate-friendly-flexible-and-resilient-transportation ; final deliverable https://autoflex-vessel.eu/wp-content/uploads/2026/12/101136257_AUTOFLEX_D1.9_Exploitation_Roadmap.pdf
- Funding agency/programme: European Commission, Horizon Europe. Award amount: €4.5 million (overall budget €4,499,250 in OpenAIRE listing).
- Dates/status: Started 1 January 2024, 36 months — therefore concluding December 2026; exploitation-roadmap deliverable dated 3 December 2026, full-scale demonstration on the Ghent–Terneuzen canal and a joint AUTOFLEX × FOREMAST final event reported in November–December 2026.
- Relevance: No hydrofoil component stated; included as a closing broader zero-emission vessel programme whose autonomy/safety-validation and model-test pipeline (DST) is the context in which future EU foiling-vessel proposals will be judged. Eligibility/deadline: closed/not applicable.
- Next action: note the December 2026 closure alongside FOREMAST (reported 18 December) as EU waterborne capacity freeing up for the 2027 calls.

### 2. FROTH: Fundamentals and Reliability of Offshore Structure Hydrodynamics — EPSRC EP/J012866/1 — **Low**
- Organization/location: Led by University of Plymouth (Prof. D. Greaves, PI; Dr A. C. Raby co-investigator), with Manchester Metropolitan, City, Oxford and Bath universities and industry partners including Saipem, Bureau Veritas, DNV-GL, Lloyd's Register and Trinity House.
- Official source URL: https://ukerc.rl.ac.uk/cgi-bin/ercri5.pl?GChoose=gpersum&GrantPerson=5839&GRN=EP/J012866/1&QString=SearchTerm=Raby
- Funding agency/programme: EPSRC (UK). Award amount: £436,113 (Plymouth grant value as listed).
- Dates/status: 1 November 2012 – 31 October 2015; completed.
- Objectives/relevance: Violent hydrodynamic impact loading on rigid/flexible offshore structures, including wave impact in aerated water, combining large-scale experiments in Plymouth's COAST facility with open-source numerical code. Indirect relevance: aerated-water impact physics and free-surface CFD validation methods transferable to ventilated-foil load prediction. Eligibility/deadline: closed/not applicable.
- Next action: cite only as historical aerated-water methods background; no action required.

## Notes
- No new December 2026 surface-piercing hydrofoil paper beyond the already-reported TU Delft JFM 2026 and SJTU 11 December 2026 items was found today; Section A therefore completes the historical surface-piercing propeller canon (Kruppa, Rose & Kruppa, Hecker & Crown, Dyson, Peterson) plus the new Hong et al. (2026) cavitation-CFD review. Hecker & Crown is 1971 (DTMB 3353), correcting the 1970 date carried in yesterday's rotation note.
- Funding-call context (not a funded project, and application detail belongs to Report 1): five Horizon Europe waterborne-transport topics opened 15 December 2026 with a combined indicative budget of €57.5 million and applications closing 14 April 2027, per CINEA/FEPORT reporting retrieved today; no hydrofoil-specific topic was stated in those summaries.
- Interpretations are labelled as such; all other findings are as reported by the cited sources. Amounts/dates not verified are stated as not stated.
- Next rotation: Rains (1981), Ferrando et al. (2006/07), Vorus (1991) surface-piercing propeller theory, Yim (1971) gravity/ventilation in water entry of thin foils, Rose/Kruppa/Koushan (1993) propeller/hull interaction; FASTSHIPS non-linear dynamic lifting-line papers when published.
