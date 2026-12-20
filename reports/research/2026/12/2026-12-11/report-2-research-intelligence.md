# **Report 2 — Research Intelligence**
**Friday 11 December 2026**

Today's rotation: unsteady/wave ventilation, historical yawed-strut work, patents, MARIN/Southampton/Australian groups, and Canada/EU/Australia funding databases. Items below are new against the deduplication file; verified findings are separated from interpretation.

## A. Literature

### 1. Wave effects on the hydroelastic response of a surface-piercing hydrofoil. Part 1. Fully wetted and ventilated flows — Young, Valles, Di Napoli, Montero, Minerva & Harwood (2023)
- **Source:** *Journal of Fluid Mechanics* 963, A37. DOI: 10.1017/jfm.2023.127 — https://www.cambridge.org/core/services/aop-cambridge-core/content/view/9E6C59B1B84C3C97EDA017B7D7C84B9A/S0022112023001271a_hi.pdf/wave-effects-on-the-hydroelastic-response-of-a-surface-piercing-hydrofoil-part-1-fully-wetted-and-ventilated-flows.pdf
- **Verified findings:** In the absence of vapour cavitation, shallow long-period non-breaking waves *delayed* ventilation inception, because velocity fluctuations prevent a stably separated region forming at the leading edge. Regular waves produced near-sinusoidal load/deformation oscillations at encounter frequency with mean response largely unaffected. Transition from fully wetted to fully ventilated flow, in calm water and waves, caused sudden significant reductions in load coefficients and deflections, with an impulse-like time–frequency signature. Aerated von Kármán shedding from the blunt trailing edge drove vortex-induced vibration at near-constant Strouhal number.
- **Relevance:** Directly qualifies steady-state stability maps (e.g. the Delft 2026 map reported 8 Dec): inception in waves is not simply the steady boundary crossed instantaneously.
- **Gap / idea (interpretation):** Test whether wave-delay scales with a ratio of wave period to cavity-formation time, and whether flapping-foil phase can be used deliberately to prevent a stable separation bubble — a possible active ventilation-avoidance mechanism.
- **Relevance rating: High**

### 2. Wave effects on the hydroelastic response of a surface-piercing hydrofoil. Part 2. Cavitating and ventilating flows — Young et al. (2023)
- **Source:** *Journal of Fluid Mechanics* 965, A3. DOI: 10.1017/jfm.2023.254 — https://resolve-he.cambridge.org/core/services/aop-cambridge-core/content/view/BAC5D23899E725C316C000035BE20B71/S0022112023002549a.pdf/wave_effects_on_the_hydroelastic_response_of_a_surfacepiercing_hydrofoil_part_2_cavitating_and_ventilating_flows.pdf
- **Verified findings:** A sufficiently large vapour cavitation bubble *facilitated* ventilated-cavity formation, substantially reducing the angle of attack or speed needed for fully ventilated flow versus subcavitating conditions — opposite in sign to the Part 1 wave-delay. Waves did not diminish modal frequency-coalescence amplification and encouraged intermittent lock-in with leading-edge cavity shedding and trailing-edge vortex shedding. Partially-cavitating → fully-ventilated transition caused sudden large drops in mean loads/deformations and reduced fluctuation intensity.
- **Relevance:** Cavitation–ventilation coupling is a distinct inception path that steady, subcavitating maps miss; important at higher Froude/cavitation numbers.
- **Gap / idea (interpretation):** A combined inception criterion needs both a separation-stability condition (Part 1) and a cavity-length/air-ingress timing condition (Part 2); neither alone predicts the wave case.
- **Relevance rating: High**

### 3. Research on ventilation and supercavitation mechanism of high-speed surface-piercing hydrofoil — Wang, Huang, Du, Huang, Zhi, Wang, Xiao & Bian (2022)
- **Source:** *Physics of Fluids* 34, 023316. DOI: 10.1063/5.0081380 — https://pubs.aip.org/aip/pof/article/34/2/023316/2846891/Research-on-ventilation-and-supercavitation
- **Verified findings:** Numerical study (validated against available experiments) of a semi-ogive foil. Blunt trailing edge promoted separation. Ventilation rate increased with angle of attack; at α = 0° and 2° regional ventilated flow sat inside supercavitation with vortex-street/twin-vortex closure; at α = 6° and 10° the undisturbed liquid sheet thinned and natural supercavitation transited to fully ventilated supercavitation via cavitation-induced ventilation, with ventilation position differing due to Taylor instability. Lift coefficient fell to about half on full ventilation.
- **Relevance:** Complements Huang et al. (2022, reported 8 Dec) from the same CAS group with the α-resolved supercavitation→ventilation route.
- **Gap / idea (interpretation):** The Taylor-instability position argument is testable against the Delft nose/tail/base trigger taxonomy — are these the same event described at different Froude numbers?
- **Relevance rating: High**

### 4. Exploratory study of ventilated flows about yawed surface-piercing struts — Breslin & Skalak (1959)
- **Source:** NASA Technical Memorandum, Technical Report No. 2-23-59W (1959), as cited in Wang et al. (2022) and Aguiar Ferreira et al. (2026). Direct full-text link not verified today.
- **Verified findings (via citing sources):** Early experiments on cambered and uncambered surface-piercing foils/struts establishing that both a low-pressure path and separated flow are necessary for ventilation; documented leading/trailing-edge and tip-vortex initiation routes and hysteresis, alongside Kiceniuk (1954) and Wetzel (1957).
- **Relevance:** One of the primary historical sources behind the modern trigger taxonomy; worth reading in original before citing secondary summaries.
- **Gap / idea (interpretation):** Retrieve via NASA NTRS/DTIC and check whether their yawed-strut force data can be replotted onto the 2026 revised stability map.
- **Relevance rating: High**

### 5. Experimental research into the potential of pressure reconstruction on surface piercing hydrofoils with regard to ventilation — Belmer (2023)
- **Source:** TU Delft MSc thesis MT.22/23.026.M, defended 17 February 2023 — https://repository.tudelft.nl/file/File_867d62a5-8f7d-402c-9e16-ef6fe3516618 (thesis marked confidential in its front matter; treat detail accordingly)
- **Verified findings:** NACA0012 surface-piercing foil with two rows of 15 pressure tappings; goal was full-surface pressure reconstruction as an intermediate step towards a pressure–ventilation correlation and making ventilation repeatable/predictable.
- **Relevance:** Sensing/detection angle: a pressure-based precursor signature would complement inception physics and any future control work.
- **Gap / idea (interpretation):** Sparse-tapping reconstruction accuracy near the free-surface seal is the open question; compare with modern pressure-sensitive paint or embedded MEMS arrays.
- **Relevance rating: Medium**

### 6. On the Road to Establishing Ventilation Probability for Moth Sailing Dinghies — Barden & Binns (2012)
- **Source:** 18th Australasian Fluid Mechanics Conference, Launceston — https://flair.monash.edu/intranet/proceedings/18afmc/Documents/170%20-%20Binns.pdf
- **Verified findings:** Reviewed theoretical/experimental cavity-formation mechanisms for a surface-piercing T-foil, identified the most probable inception development process, then ran commercial RANS over realistic International Moth operating conditions to produce polar plots of ventilation-inception potential versus wind speed and true wind angle.
- **Relevance:** Rare probabilistic/operational framing rather than a single deterministic boundary — relevant to how stability maps should be used in practice.
- **Gap / idea (interpretation):** Update the polar-plot approach with the 2026 trigger mechanisms and wave-delay/cavitation-facilitation effects above.
- **Relevance rating: Medium**

## B. Research groups and collaborations

### 1. MARIN, Wageningen — Depressurised Wave Basin (Netherlands)
- **Capabilities (verified):** Basin 224 × 16 × 7.8 m, ambient pressure reducible to 2.5% of atmospheric (minimum 2,500 Pa), wave makers for short/long-crested waves up to 0.75 m; listed test capabilities explicitly include ventilation and cavitation inception/observation. Young et al.'s controlled-motion surface-piercing hydrofoil experiments (yaw/heave/sway/roll oscillations, waves, depressurised conditions) were run there, reported at the 34th Symposium on Naval Hydrodynamics (2022): https://www.marin.nl/en/publications/fixed-and-control-motion-response-of-a-surface-piercing-hydrofoil-in-multiphase-flow-and-in-waves ; facility: https://www.marin.nl/en/about/facilities-and-tools/basins/depressurised-wave-basin
- **Contact (public):** info@marin.nl, +31 317 493 911.
- **Why it matters:** The only facility combining waves with correctly scaled ambient pressure for ventilation bubbles — the scaling gap most towing tanks cannot close. **Relevance: High**

### 2. Australian Maritime College, University of Tasmania — Binns / Brandner
- **Activities (verified):** Ventilation probability for Moth T-foils (Barden & Binns 2012); base-ventilated/supercavitating hydrofoils with interceptors/fences (Pearce, Brandner & Binns, 2010–2014, Cavitation Research Laboratory tunnel); full-scale Moth hydrofoil control test rig free in pitch/heave (Kebbell & Binns, MARINE 2021); transom ventilation of wave-piercing catamarans in a 100 m towing tank.
- **Why it matters:** Combines base ventilation, fences/interceptors, and on-water control testing — a practical complement to inception physics. No public direct contact verified today. **Relevance: Medium**

### 3. Wolfson Unit for Marine Technology and Industrial Aerodynamics, University of Southampton (UK)
- **Activities (verified):** Marine consultancy/research with towing-tank, model-basin, flow-visualisation and CFD services; based alongside Southampton's 138 m Boldrewood towing tank; long performance-sailing/yacht hydrodynamics history. https://wolfsonunit.co.uk/ — public contact wumtia@soton.ac.uk.
- **Why it matters:** Accessible UK tank/CFD capability and foiling-craft experience, though no dedicated ventilation programme was verified today. **Relevance: Medium**

## C. Funded projects

### 1. AIRSHIP — Autonomous Flying Ships for Inter-Island and Inland Waters Transport (EU Horizon Europe)
- **Agency/programme:** European Commission, Horizon Europe HORIZON-RIA; CORDIS project 101096487 — https://cordis.europa.eu/project/id/101096487
- **Amount/dates/status:** Total budget about €5.1M (INESC TEC, Nov 2026); coordinated by Universidad Politécnica de Madrid with INESC TEC, Trisolaris, Tampere, TalTech, University of Luxembourg and La Palma Research Centre. Started 2023 (four-year project); prototype AIRSHIP-1 demonstrated at about 100 km/h close to the water surface off La Gomera in November 2026 and the project has now ended, per INESC TEC: https://inesctecocean.pt/en/flying-boat-has-completed-first-flight-featuring-inesc-tec-technology/
- **Relevance:** Ground-effect, not hydrofoil ventilation — included as adjacent free-surface-proximity flight/control at scale; perception/control stack may inspire foiling-craft control. **Relevance: Low**

### 2. Wave-piercing catamaran transom ventilation collaborative project (Australia)
- **Agency/programme:** Australian Research Council Linkage Projects, LP110100080 (amount and exact dates not verified today — do not quote).
- **Partners:** INCAT, Revolution Design, MARIN and Australian Maritime College/University of Tasmania.
- **Verified findings:** Transom ran dry at transom-draft Froude numbers of 2.5 (model experiment), 2.4 (simulation) and 2.2 (full-scale Reynolds number), via a non-shedding squashed horseshoe vortex.
- **Relevance:** Scale/Reynolds shift in a ventilation boundary, measured across model, CFD and full scale — a useful caution for extrapolating foil inception boundaries. **Relevance: Medium**

### 3. Quantification / control of flow field around a partially submerged body (Canada)
- **Agency/programme:** National Research Council Canada, Collaborative Science, Technology and Innovation Program – Ideation Fund; agreement 172-2018-2019-Q4-00064 — https://search.open.canada.ca/grants/record/nrc-cnrc,172-2018-2019-Q4-00064,current
- **Amount/dates:** CAD $15,000, 15 March 2019 – 31 March 2020; recipient Memorial University of Newfoundland.
- **Objective:** Proof-of-concept physical simulations of whether air bubbles can control vortex-shedding motions of partially submerged marine platforms.
- **Relevance:** Air injection as flow control near a free surface, Canadian entry point; small, completed, indirect. **Relevance: Low**

*Search note: NSERC and MBIE queries again returned no directly hydrofoil-ventilation awards today; patent leads (EP 2259961 B1 ventilated hydrofoils; US 6,901,873 low-drag hydrodynamic surfaces) are queued for detailed review rather than reported unverified.*
