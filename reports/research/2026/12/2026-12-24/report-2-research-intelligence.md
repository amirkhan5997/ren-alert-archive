# **Report 2 — Research Intelligence** — 24 December 2026

No new December 2026 surface-piercing hydrofoil ventilation journal paper was found beyond the TU Delft and SJTU papers already reported; today's literature rotates to two 2026 ventilated-cavity papers not previously reported and to the historical instability/scaling canon.

## A. Literature
### 1. Interfacial instabilities and thermo-hydrodynamic mechanisms in high-temperature vapour-ventilated supercavitation — Liu, Xiong, Wang, Zhang, Wang & Dong (2026) — **High**
- Organization/location: College of Shipbuilding Engineering, Harbin Engineering University, Harbin, China (with Nanhai Institute, Sanya, and College of Aerospace and Civil Engineering affiliations).
- Official source URL: https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/interfacial-instabilities-and-thermohydrodynamic-mechanisms-in-hightemperature-vapourventilated-supercavitation/3AE0666F1840CD6C2A42730A4FCE85EC
- Publication date: Journal of Fluid Mechanics 1042, A1, published online 1 September 2026. DOI: 10.1017/jfm.2026.11897.
- Verified findings: High-speed imaging with AI-based segmentation gives a regime map including a distinct "rough supercavity" regime from phase-change/turbulence interaction. Cavity length responds non-monotonically to vapour supply: at high flow, condensation mass loss acts as an internal sink that can exceed supply and cause cavity regression — mechanistically different from air-ventilation leakage/closure. Diameter stays inertially constrained while length is thermodynamically sensitive. Instability is initiated by droplet impingement, under-expanded jet expansion and contact condensation, convected downstream Kelvin–Helmholtz-type; gravity preferentially amplifies long-wave perturbations on the upper interface (Rayleigh–Taylor-type) and damps the lower.
- Relevance: The cleanest recent demonstration that cavity length is a source–sink balance, not a supply-only quantity, and that gravity selects the upper interface — directly analogous to air ingress/washout balance and upper-surface cavity behaviour on a surface-piercing foil, even though the ventilating gas here is condensable vapour, not air.
- Gap/idea: *Interpretation:* an equivalent source–sink budget for natural ventilation (free-surface air supply vs tip-vortex/re-entrant-jet leakage) would formalise why inception and washout thresholds differ; the rough-regime map is a template for classifying partially ventilated states.
- Eligibility/deadline/funding: not applicable / not stated. Recommended next action: read the regime-map construction and upper/lower asymmetry analysis.

### 2. Revealing the bridge from surface pressure to ventilated cavity dynamics via a pressure distribution-informed neural network — Chen, Bai, Huang, Shao, Kong, Liu & Hao (2026) — **High**
- Organization/location: School of Mechanical Engineering, Beijing Institute of Technology, Beijing, China (corresponding author Biao Huang).
- Official source URL: https://pubs.aip.org/aip/pof/article-abstract/38/3/033341/3384685/Revealing-the-bridge-from-surface-pressure-to?redirectedFrom=fulltext
- Publication date: Physics of Fluids 38, 033341, 24 March 2026. DOI: not stated in the record retrieved.
- Verified findings: Water-tunnel measurements of ventilated cavities around an axisymmetric body link fluctuating surface-pressure distribution to cavity evolution. Pressure near the cavity interface alternates periodically in sign, from which physically admissible cavity-length intervals are inferred; a pressure distribution-informed neural network (PDINN) uses those intervals for uncertainty-constrained cavity-length prediction under high-frequency shedding. Accuracy improves with shedding scale and sensor density; when shedding scale is not smaller than sensor spacing, relative errors stay below 10% through all evolution stages in non-violation regions.
- Relevance: A sensing route to ventilation state without imaging — surface pressure taps on a foil could in principle detect cavity extent, inception and washout in real time, which is exactly what ventilation-margin control needs.
- Gap/idea: *Interpretation:* transfer test is unproven for a lifting, surface-piercing geometry where the cavity is fed from the free surface and pressure sign-alternation may be spanwise non-uniform; a CFD-generated synthetic tap dataset could test PDINN-style interval inference before any experiment.
- Eligibility/deadline/funding: not applicable / not stated. Next action: extract sensor-spacing vs shedding-scale criterion and compare with feasible tap spacing on a model foil.

### 3. Ventilated cavities on submerged three-dimensional hydrofoils — Schiebe & Wetzel (1961) — **High**
- Organization/location: St. Anthony Falls Hydraulic Laboratory, University of Minnesota, USA (Project NR 062-192, Contract Nonr 710(04)).
- Official source URL: https://conservancy.umn.edu/items/31ac3421-738c-4159-88ea-f329d43921cd
- Publication date: 1961 (technical report; exact report number not stated in the record retrieved).
- Verified findings: Experimental air-entrainment rates for ventilated cavities on finite-span hydrofoils submerged below a free surface, split into re-entrant-jet cavities and pulsating/trailing-vortex cavities. Entrainment depended on velocity at given cavitation number and ambient pressure, with some aspect-ratio dependence; thin cavities pulsated at high air-injection rates, thick cavities formed trailing vortices at higher rates. Lift/drag showed little free-surface effect at submergence ratios of 1–3 chords; σ→0 data agreed with Johnson's theory and higher-σ data correlated with Cumberbatch's theory.
- Relevance: Foundational entrainment-rate data for the sink side of the ventilation balance in entry 1 — how much air a ventilated foil cavity actually leaks, by closure type — and an early bound on when the free surface stops mattering for forces (1–3 chords) even while it supplies the air.
- Gap/idea: *Interpretation:* re-plot entrainment rate against modern ventilation-coefficient definitions to check whether re-entrant-jet vs trailing-vortex closure still separates the data, as in the December 2025 closure-sequence paper reported yesterday.
- Eligibility/deadline/funding: not applicable. Next action: obtain full text from the Minnesota conservancy record for the entrainment tables.

### 4. On the instability of ventilated cavities — Woods (1966) — **Medium**
- Organization/location: not stated in the record retrieved (Journal of Fluid Mechanics, Cambridge University Press).
- Official source URL: https://core-varnish-new.prod.aop.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/on-the-instability-of-ventilated-cavities/E53CC030CD7B9BEBE6B47CC0FF84C152
- Publication date: Journal of Fluid Mechanics 26(3), 437–457, November 1966. DOI: not stated in the record retrieved.
- Verified findings: Ventilated cavities behind hydrofoils, plates and other 2D bodies oscillate once air supply reduces cavitation number to about one-fifth of its natural value; further supply excites higher modes, with interface waves convected downstream and pinching-off replacing the entrainment sink, leaving a sequence of large bubbles. The theory — convected cavity velocity fluctuations plus bubble-volume transport, with a phenomenological re-entrant-jet pressure relation — predicts Silberman & Song's (1961) resonance frequencies; the body is shown unstable in all cases examined. Silberman & Song's experiments (J. Ship Res. 5, 13–33, 1961) found σ fell near-linearly with air supply until a critical value, beyond which σ stayed near-constant, cavities vibrated with one/two/more surface waves, and σ could only drop further discontinuously by jumping wave number; for finite-span lifting bodies near a free surface, air entered through the trailing vortices rather than leaving.
- Relevance: The theoretical root of ventilated-cavity pulsation/resonance and of discontinuous regime jumps — the unsteady counterpart to steady bistability, and a warning that "more air" does not monotonically deepen a cavity.
- Gap/idea: *Interpretation:* check whether Woods-type resonance frequencies scale to surface-piercing foil cavity lengths at model scale, i.e. whether observed load oscillations could be cavity resonance rather than vortex shedding.
- Eligibility/deadline/funding: not applicable. Next action: read alongside Hsu & Chen (1962) on pulsation of finite ventilated cavities, still unretrieved in full.

### 5. Forces on surface-piercing propellers with inclination — Vorus (1991) — **Medium**
- Organization/location: not stated in the records retrieved (Journal of Ship Research; Vorus & Associates, Michigan, USA, per a related patent record).
- Official source URL: https://www.mdpi.com/2077-1312/13/6/1169 (2025 review citing and summarising the 1991 paper; original full text not retrieved)
- Publication date: Journal of Ship Research 35, 210–218, 1991. DOI: not stated in the records retrieved.
- Verified findings: As summarised in later literature: Vorus extended Lewis's propeller theory to stable forces and moments on partially submerged (surface-piercing) propellers, assuming a linear relation between steady sectional lift-coefficient increment and sectional attack-angle increment, as for a fully ventilated flat plate from the leading edge; the model includes pitch, skew and rake and serves as a design/comparison tool, but its simplifications preclude accurate dynamic blade loads. It predicts considerable vertical-force fluctuations from asymmetric loading and ventilation.
- Relevance: The classic reduced-order statement that a ventilated section behaves like a flat plate with cavity from the leading edge — a useful null model against which CFD lift loss on a ventilated foil can be benchmarked, and the SPP counterpart to foil hysteresis empirics already reported.
- Gap/idea: *Interpretation:* quantify where the flat-plate ventilated-section assumption breaks as immersion/aspect ratio vary, using the Delft 2026 dataset already reported.
- Eligibility/deadline/funding: not applicable. Next action: retrieve original via library; note the related hybrid sub-/supercavitating propeller patent EP0300683A1 (1989, withdrawn) as design context only.

### 6. Scale effects on various types of limited cavitation — Billet & Holl (1981) — **Medium**
- Organization/location: Applied Research Laboratory, Pennsylvania State University, USA (1.22 m water tunnel at ARL/PSU).
- Official source URL: https://asmedigitalcollection.asme.org/fluidsengineering/article/103/3/405/409545/Scale-Effects-on-Various-Types-of-Limited
- Publication date: ASME Journal of Fluids Engineering 103(3), 405–414, September 1981. DOI: 10.1115/1.3240800.
- Verified findings: Geometrically similar hydrofoil families (modified Joukowski 10.6% thick, NACA 0015, cambered NACA 0010; chords 38.1–304.8 mm) plus axisymmetric headforms, measuring sheet, bubble and tip-vortex cavitation over a Reynolds-number range. Scale effects split into type #1 (pressure-field changes) and type #2 (bubble-dynamic/nuclei effects); fixed-patch/sheet cavitation appeared controlled by surface roughness. Approximate analyses are given for bubble-ring, band, tip-vortex and sheet cavitation. Note: this resolves the earlier "Rains 1981" lead — the 1981 scale-effects paper is Billet & Holl, not Rains.
- Relevance: A disciplined taxonomy for why model-scale inception (cavitation or ventilation-triggering separation) need not extrapolate to full scale, separating pressure-field similarity (Fr/σ/Re) from nuclei/roughness effects that CFD usually omits.
- Gap/idea: *Interpretation:* apply the type #1/#2 split explicitly when comparing towing-tank ventilation inception angles with CFD — CFD captures type #1 only, so residual mismatch is a candidate nuclei/roughness signature, not automatically a turbulence-model error.
- Eligibility/deadline/funding: not applicable. Next action: note the roughness-controlled sheet-cavitation conclusion for leading-edge finish sensitivity.

## B. Research groups and collaborations
### 1. Harbin Engineering University — ventilated supercavitation groups (Zhang, Xiong, Wang; Xu) — **Medium**
- Organization/location: Harbin Engineering University, Harbin, China — College of Shipbuilding Engineering (A-Man Zhang, Chengwang Xiong, Shiping Wang), Nanhai Institute in Sanya, and College of Aerospace and Civil Engineering / Key Laboratory of Vehicle Transmedia Technology, Ministry of Industry and Information Technology (Jiangtao Xu and co-workers).
- Official source URL: https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/interfacial-instabilities-and-thermohydrodynamic-mechanisms-in-hightemperature-vapourventilated-supercavitation/3AE0666F1840CD6C2A42730A4FCE85EC
- Current activities: Vapour-ventilated supercavitation interfacial instability (JFM, September 2026, entry A1); ventilated-supercavitating vehicle control during depth-change manoeuvres with unsteady cavity/planing-force coupling (J. Mar. Sci. Eng., October 2025); water-exit ventilation-mode experiments (Physics of Fluids, August 2024); gas-jet ventilated supercavitation with SAFL co-authors (Physics of Fluids, 2018).
- Capabilities: High-speed imaging with AI segmentation; vacuum/decompression water-tank facilities for cavity experiments (as described in their papers); unsteady cavity modelling (independent cross-sectional expansion).
- Relevance: A large, currently publishing ventilated-cavity programme spanning experiment, instability theory and control — worth tracking for cavity-regime maps and source–sink modelling, though much work is vehicle/defence-adjacent and collaboration practicality for a US-based international student is not stated and should not be assumed.
- Eligibility/deadline/funding: not stated; no open opportunity identified. Recommended next action: monitor publications only; no contact made.

### 2. Beijing Institute of Technology, School of Mechanical Engineering — Biao Huang / Guoyu Wang multiphase-flow group — **Medium**
- Organization/location: Beijing Institute of Technology, Beijing, China (also Chongqing Innovation Center and Zhuhai affiliations in recent papers). PI: Biao Huang (permanent professor, doctoral supervisor; public profile on the official BIT site).
- Official source URL: https://pure.bit.edu.cn/en/persons/biao-huang/
- Current activities: Ventilated partial cavitation regimes and unsteady shedding around axisymmetric bodies and hydrofoils; air-injection effects on sheet/cloud cavity behaviour; flexible-hydrofoil cloud cavitation; data-driven cavity-state prediction (PDINN, entry A2); holographic multiscale cavitating-flow measurement around a NACA66 hydrofoil (Experiments in Fluids version of record, October 2026, per preprint record).
- Capabilities: Closed-loop cavitation water tunnel (rectangular test section 0.7 × 0.19 × 0.07 m, speeds to 20 m/s, bubble-separation tank, multi-field synchronised measurement) and a Chongqing high-speed cavitation tunnel platform, as described in their papers.
- Relevance: One of the most productive ventilated-cavitation experimental groups, now adding pressure-based cavity sensing and holography — methods directly transferable to ventilation detection on foils. Same collaboration-practicality caveat as entry B1.
- Eligibility/deadline/funding: group funding listed on the official profile includes a National Key R&D Program project, four National Natural Science Foundation projects and equipment pre-research funds (amounts/dates not stated). Next action: track the holographic NACA66 paper and PDINN follow-ups; no contact made.

### 3. Penn State Applied Research Laboratory — Garfield Thomas Water Tunnel — **Medium**
- Organization/location: Pennsylvania State University Applied Research Laboratory, State College, PA, USA. Named researchers in retrieved sources: Timothy A. Brungart, Jules W. Lindau, Michael J. Moeny, Grant M. Skidmore.
- Official source URL: https://www.psu.edu/news/research/story/innovative-approach-makes-smoother-ride
- Current activities: Ventilated/supercavitating flow physics including cavity pulsation suppression by modulating ventilation rate (analytic + experimental, Int. J. Multiphase Flow, reported 2016; ONR-supported), jet–supercavity closure interaction experiments (CAV2015), and the historical limited-cavitation scale-effects programme (entry A6).
- Capabilities: 48-inch (1.2 m) diameter closed-circuit water tunnel (max ~18.3 m/s, pressures ~20.7–413.7 kPa per facility summaries), plus 12-inch and 6-inch tunnels and an ultra-high-speed cavitation tunnel; dynamometers, LDV/pressure/hydrophone instrumentation.
- Relevance: A principal US Navy hydrodynamic facility with deep ventilated-cavity and scale-effects heritage — valuable as a literature/facility reference. It is a defence laboratory: access, collaboration and any role would very likely carry citizenship/export-control restrictions, so treat as intelligence only unless eligibility is explicitly confirmed.
- Eligibility/deadline/funding: not stated; ONR support noted for the pulsation work (amount/dates not stated). Next action: mine its published ventilated-cavity papers (Moeny et al. 2015 next); no contact made.

## C. Funded projects
### 1. Projects in Applied Hydrodynamics — NAISS HPC allocation, Chalmers (Eslamdoost) — **High**
- Organization/location: Chalmers University of Technology, Gothenburg, Sweden. PI: Arash Eslamdoost.
- Official source URL: https://supr.naiss.se/public/project/39702/
- Funding agency/programme: NAISS (National Academic Infrastructure for Supercomputing in Sweden), project NAISS 2026/3-978. Amount: compute allocation, not cash — Arrhenius CPU 130 × 1000 core-hours/month, GPU 250 GPU-hours/month, disk 5000 GiB, as listed. Dates: 1 November 2026 – 1 November 2027. Status: current allocation period.
- Objectives: HPC-based CFD in applied hydrodynamics across interconnected subprojects, explicitly including foiling technology — hydrofoil lift generation, cavitation and dynamic stability simulations to inform control strategies and efficient foil geometries and improve hydrofoil-craft safety (further subprojects listed on the project page).
- Relevance: Confirms the Chalmers Safety of Hydrofoil Vessels programme (reported 12 December) is actively resourced with national HPC through late 2027 and that cavitation/dynamic-stability CFD is a named workstream — a timing signal for when Chalmers foiling results are likely to appear.
- Eligibility/deadline: Swedish national HPC allocation, not an open call for external applicants as stated. Recommended next action: watch for 2027 Chalmers foiling CFD outputs; no application implied.

### 2. Green Maritime Corridor Feasibility Study (Newlyn–St Mary's) — Artemis Technologies — **Medium**
- Organization/location: Artemis Technologies (lead), with Connected Places Catapult, ferry operator FRS and local stakeholders; route Newlyn, Cornwall – St Mary's, Isles of Scilly, UK.
- Official source URL: https://committees.scilly.gov.uk/documents/s31697/Report%20to%20Full%20Council%20-%20Green%20Maritime%20Corridor%20Feasibility%20Study%2016.09.25%20FINAL.pdf
- Funding agency/programme: UK Department for Transport Clean Maritime Demonstration Competition round six, administered by Innovate UK. Amount: £0.7 million total study cost, £0.5 million from DfT, remainder from Artemis/partners, per the Isles of Scilly council report. Dates: funding announced 24 July 2025; study to commence September 2025; completion date not stated in the source retrieved. Status: feasibility study, outcome not stated.
- Objectives: Technical and commercial assessment of whether the Artemis EF-24 electric hydrofoiling passenger ferry can provide a reliable year-round service on an exposed open-sea route.
- Relevance: A publicly funded test of hydrofoiling-ferry operability in rough seas — the operating envelope where foil ventilation/stall margins in waves, not calm-water efficiency, decide viability. *Interpretation:* published feasibility findings on weather limits would be a rare public operability dataset.
- Eligibility/deadline: UK-registered-business competition, already awarded; not an open opportunity. Next action: monitor for published study conclusions.

### 3. Multipurpose eFoiler Platform — Artemis Technologies — **Low**
- Organization/location: Artemis Technologies Ltd, Belfast, UK, with Condor Ferries and Cockwells as demonstration partners per the project summary.
- Official source URL: https://ukgovscan.com/grants/ukri/10060022 (aggregator record of the UKRI/Innovate UK award; official Gateway to Research record not directly retrieved)
- Funding agency/programme: Innovate UK (UK SHORE programme). Amount: £4,857,517.98 as published by the funder via the aggregator. Dates: 4 January 2023 – 31 March 2025 (27 months). Status: closed.
- Objectives: Develop and demonstrate a high-performance multipurpose eFoiler platform (target 40 knots, 70 nautical miles cruising range) and bustle manufacturing concept, via a water-taxi and luxury-tender demonstration.
- Relevance: Historical funding scale for UK electric-foiling platform development — context for how much public money sits behind current Artemis vessels and therefore how much hydrodynamic validation data likely exists unpublished.
- Eligibility/deadline: closed award, not an open call. Next action: note only; prefer the current Green Corridor study (entry C2) for live signals.
