# **Report 2 — Research Intelligence** — 2026-12-27

No new December 2026 surface-piercing hydrofoil ventilation journal paper was found beyond the TU Delft and SJTU items already reported. Today's value is a historical superventilated finite-aspect-ratio experiment, a quantitative gas-leakage hysteresis model, and a patent that deliberately uses air supply to cut lift.

## A. Literature

### 1. An experimental study of a superventilated finite aspect ratio hydrofoil near a free surface
- **Relevance:** Tier 1
- Authors/year: O. Furuya and A. J. Acosta (1976), 11th Symposium on Naval Hydrodynamics, University College London, 28 March–2 April 1976, p. 415 (DTIC ADA055859).
- Organization/location: California Institute of Technology, Pasadena, USA (authors' institution; not stated in the retrieved contents listing).
- Official source URL: https://archive.org/stream/DTIC_ADA055859/DTIC_ADA055859_djvu.txt
- Verified findings: Only the title, authors and placement in the symposium proceedings were verified from the retrieved source; detailed results were not retrieved, so no findings are claimed here. Companion verified context: Furuya (1975, *J. Fluid Mech.* 68, 21–40) gave a nonlinear exact solution for two-dimensional supercavitating hydrofoils near a free surface, and a later three-dimensional theory matched existing experimental data well even at large angle of attack and relatively low aspect ratio.
- Why it matters: *Interpretation:* this is one of the few early experiments explicitly combining finite aspect ratio, superventilation and free-surface proximity — the three effects that still separate two-dimensional cavity theory from a real surface-piercing foil. A candidate validation set for three-dimensional ventilated CFD if the full text can be obtained.
- Gap/idea: Retrieve the symposium paper and check submergence, aspect ratio and cavity-pressure reporting against modern Delft/Michigan datasets.
- Deadline/eligibility/funding: not stated / not applicable. Next action: obtain DTIC ADA055859 full text.

### 2. Parametric analysis of the hydrodynamic performance of the T-shaped hydrofoil
- **Relevance:** Tier 2
- Authors/year: Xiao et al. (2025), *Journal of Hydrodynamics*; DOI: 10.1007/s42241-025-0064-8. Full author list not stated in the source retrieved.
- Organization/location: not stated in the source retrieved.
- Official source URL: https://link.springer.com/article/10.1007/s42241-025-0064-8?error=cookies_not_supported&code=1664c44d-22e3-4430-9b4e-23394262c303
- Verified findings: Towing tests plus large-eddy simulation of a surface-piercing strut with submerged foil, in good agreement. Lift and drag coefficients rise with angle of attack; drag coefficient falls with Reynolds number while lift is comparatively stable. Winglets redistribute tip vortices and reduce spiral motion. Strut interference enhances both lift and drag of the submerged foil but may cause earlier cavitation inception.
- Why it matters: The strut is not a passive support: its interference shifts inception. *Interpretation:* for a T-foil, ventilation/cavitation margin should be assessed at the strut–foil junction, not from the isolated foil section.
- Gap/idea: Whether the same interference advances ventilation inception (not only cavitation) at the free-surface piercing point is not stated.
- Deadline/eligibility/funding: not stated / not applicable. Next action: note junction inception as a CFD check.

### 3. Transition and gas leakage mechanisms of ventilated cavities around a conical axisymmetric body
- **Relevance:** Tier 2
- Authors/year: Liang Hao, Decai Kong, Yue Wu, Taotao Liu and Guoyu Wang (2022), *Physical Review Fluids* 7, 123901; DOI: 10.1103/PhysRevFluids.7.123901.
- Organization/location: Beijing Institute of Technology, Beijing, China (closed-loop water tunnel, Laboratory of Fluid Machinery and Engineering).
- Official source URL: https://pure.bit.edu.cn/en/publications/transition-and-gas-leakage-mechanisms-of-ventilated-cavities-arou/
- Verified findings: Three cavity patterns — foamy, intermittent/transitional, and continuous transparent — as Froude number and ventilation coefficient vary. Hysteresis of the transitional-to-transparent transition is quantitatively explained by a gas-leakage model assuming foam is shed periodically as a vortex ring; the model predicts the ventilation rate required for transition and was validated against current and prior measurements. Streamwise adverse pressure gradient for the transparent cavity is estimated at 6.8 times that of a free-standing supercavity, so recirculating-vortex closure persists after hysteresis instead of vortex-tube closure.
- Why it matters: A predictive, mechanism-based hysteresis criterion rather than an empirical loop. *Interpretation:* the vortex-ring leakage bookkeeping could be adapted to a ventilated foil cavity to estimate the air-supply rate at which washout/re-formation hysteresis closes.
- Gap/idea: Transfer from an axisymmetric body to a lifting, surface-piercing foil — where air ingress is through the free surface, not a supply line — is unproven.
- Deadline/eligibility/funding: not stated / not applicable. Next action: extract the leakage-model equations for comparison with foil hysteresis data.

### 4. Pressure distribution on a hydrofoil running near the water surface
- **Relevance:** Tier 2
- Authors/year: Blaine R. Parkin, Byrne Perry and T. Yao-tsu Wu (1956), *Journal of Applied Physics* 27, 232–240; earlier Caltech Hydrodynamics Laboratory Report No. 47-2 (April 1955).
- Organization/location: California Institute of Technology, Pasadena, USA.
- Official source URL: https://pubs.aip.org/aip/jap/article-abstract/27/3/232/161096/Pressure-Distribution-on-a-Hydrofoil-Running-near?redirectedFrom=fulltext
- Verified findings: Considers the effect of the free surface on pressure distribution on the upper side of a shallow-running hydrofoil, develops a qualitative theoretical expression for the pressure, and compares it qualitatively with previous experiments and new free-surface pressure measurements.
- Why it matters: An early measured baseline for how free-surface proximity reshapes suction-side pressure — the quantity that sets both ventilation inception and lift loss. Useful as a low-Froude sanity check for CFD pressure fields before cavity formation.
- Gap/idea: *Interpretation:* revisit whether the qualitative expression captures the pressure relief that precedes base/tail ventilation in the Delft trigger taxonomy.
- Deadline/eligibility/funding: not stated / not applicable. Next action: cite as historical pressure-distribution baseline.

### 5. Control assembly for a hydrofoil craft (WO/2024/153819)
- **Relevance:** Tier 2
- Authors/year: Patent application WO/2024/153819, published 25 July 2024; international application PCT/EP2024/051324, filed 19 January 2024. Applicant not stated in the source retrieved.
- Organization/location: not stated in the source retrieved.
- Official source URL: http://patentscope.wipo.int/search/en/WO2024153819
- Verified findings: The assembly covers a flow-exposed body (hydrofoil, tail assembly or propulsion device) subject to dynamic lift, plus an air-supply assembly designed to deliver air to that body in order to reduce dynamic lift; it can form part of an altitude-limiting assembly for a hydrofoil craft.
- Why it matters: Ventilation treated as a deliberate control effector for ride-height limiting, inverting the usual failure-mode framing. *Interpretation:* if air-induced lift loss is fast and repeatable enough for altitude limiting, the transient lift-drop rate — not only the steady ventilated state — becomes the design quantity, which connects directly to unsteady ventilation modelling.
- Gap/idea: No measured response time, lift-drop magnitude or hysteresis behaviour is stated in the abstract; patent claims are not experimental evidence.
- Deadline/eligibility/funding: not stated / not applicable. Next action: note as prior art for ventilation-as-control; verify applicant in PatentScope if needed.

## B. Research groups and collaborations

### 1. Yacht Research Unit, University of Auckland
- **Relevance:** Tier 3
- Organization/location: University of Auckland, Auckland, New Zealand; hosted by Mechanical Engineering, established 1987 by Professor Peter Jackson.
- Official source URL: https://www.cloud.test.auckland.ac.nz/en/engineering/our-research/engineering-research/research-areas-and-facilities/yacht-research-unit.html
- Verified activities: Coordinates yacht-related research across Mechanical Engineering, Engineering Science, Biomedical Engineering, Civil and Environmental Engineering, and Physics; historical strengths in mast, sail and hull design, velocity prediction, and CFD. Current named people in retrieved sources include Dr Stuart Norris (yacht aerodynamics and hydrodynamics, CFD, turbulence) and Associate Professor Tom Allen (composite hydrofoils that change shape under load; hull slamming of foiling yachts with Professor Mark Battley). A student project under Norris proposed analytic hydrofoil models with a newly hypothesised free-surface boundary condition, validated against published data and CFX/Fluent CFD for T- and L-foils.
- Capabilities/facilities: Two purpose-built wind tunnels at Newmarket Campus; CFD computing; Faculty of Engineering and Design water-impact testing facilities (one-metre, 30 kg sections above 30 kph in the slamming work). No cavitation tunnel or ventilation facility was stated.
- Why it matters: A New Zealand group combining foil CFD, load-adaptive composite foils and foiling-yacht structural impact — adjacent rather than ventilation-focused, but relevant to foil flexibility and free-surface modelling.
- Contact: public profile pages only (e.g. Stuart Norris profile); no email stated here. Deadline/eligibility/funding: not stated. Next action: monitor for foil free-surface publications; no outreach without approval.

### 2. INESC TEC ocean and maritime robotics teams, Porto
- **Relevance:** Tier 3
- Organization/location: INESC TEC, Porto, Portugal, including the Tec4Sea infrastructure at Porto de Leixões.
- Official source URL: https://inesctec.pt/en/research-infrastructures/tec4sea--technologies-for-the-sea-11
- Verified activities: Maritime robotics, underwater monitoring, acoustic/optical/radio communications, and support for ocean R&D testing; partner in the FLYPASS foiling-ferry project (automatic docking, energy management; researcher Bruno Ferreira named) and in the AIRSHIP ground-effect vehicle perception system. Tec4Sea is recognised in Portugal's National Roadmap of Strategic Research Infrastructures.
- Capabilities/facilities: Research vessel Mar Profundo, laboratories in Porto and Faro, access at Porto de Leixões. No hydrofoil hydrodynamics or cavitation facility was stated.
- Why it matters: The systems/control side of European foiling craft — docking, perception, energy management — rather than foil hydrodynamics; useful context for where control requirements on foils originate.
- Contact: not stated. Deadline/eligibility/funding: not stated. Next action: background monitoring only.

### 3. Solent University yacht engineering and marine sustainability group
- **Relevance:** Tier 3
- Organization/location: Solent University, Southampton, United Kingdom.
- Official source URL: https://www.solent.ac.uk/media-hub/news/1.86m-funding-for-zero-emissions-high-speed-passenger-ferries-project
- Verified activities: Originated the Zero Emission Solent Tri Foiler concept; Dr Laurie Wright (Associate Professor of Marine Sustainability) leads the project and Giles Barkley leads the yacht-engineering degrees. Earlier towing-tank work (Dewavrin and Souppez, 2018) compared Dynamic Stability System, Dali-Moustache and Chistera foils on a 1:10 model of a 50 ft racer-cruiser.
- Capabilities/facilities: Towing-tank testing evidenced by the 2018 study; facility specifications not stated in retrieved sources.
- Why it matters: Applied foiling-vessel design with experimental foil-assist data; a possible source of practical foil loading and ride-height constraints.
- Contact: not stated. Deadline/eligibility/funding: not stated. Next action: background monitoring only.

## C. Funded projects

### 1. Trans-cavitating hydrofoils for high-performance sailing (University of Tasmania / AMC)
- **Relevance:** Tier 1
- Organization/location: Australian Maritime College Cavitation Research Laboratory, University of Tasmania, Launceston, Australia; primary supervisor Dr James Venning.
- Official source URL: https://www.utas.edu.au/research/degrees/available-projects?id=12401
- Verified details: PhD project developing an experimental and numerical programme on novel hydrofoil concepts, optimising transition between sub- and super-cavitating regimes for high-performance sailing; air ventilation studied experimentally as a mechanism for a controlled, smooth transition in the AMC cavitation tunnel, described by the university as uniquely advanced for air-ventilation work. Scholarship $34,315 per annum for 3.5 years plus up to $2,000 relocation; tuition offset for domestic applicants only. Status in source: closed, applications under assessment; apply prior to 1 October 2026.
- Funding agency/amount: University of Tasmania Research Training Program / Tasmania Graduate Research Scholarship as above; total project amount not stated. Start/completion dates: not stated.
- Eligibility/sponsorship: Australian citizenship and ability to obtain and maintain Baseline security clearance are stated requirements — on that basis this is not an opportunity to pursue; reported as a research-direction signal only.
- Why it matters: A funded programme explicitly using ventilation to manage the sub-to-supercavitating transition — the same transition physics, framed as a design feature. Outputs from this project would be directly relevant validation/comparison material.
- Deadline: 1 October 2026 per source (closed/under assessment). Next action: watch for publications; do not apply.

### 2. FLYPASS — electric foiling passenger ferry integration
- **Relevance:** Tier 3
- Organization/location: MobyFly with INESC TEC, Catana Group Portugal and Corvus; Portugal/Switzerland.
- Official source URL: https://bip.inesctec.pt/en/noticias/inesc-tec-takes-part-in-a-project-to-develop-more-efficient-electric-passenger-ferry/
- Verified details: European project integrating Corvus battery technology and INESC TEC automatic docking into MobyFly's MBFY10 10 m hydrofoil prototype, including testing of the foiling control system; tests completed and the project moved toward commercial manufacture of pre-series vessels in Portugal. Funded through the EEA Grants (Blue Growth Programme, reference PT_INN_0095, operated by DGPM, per an INESC TEC grant call).
- Funding amount: not stated. Start/completion dates: not stated (prototype developed since 2022; culminating tests reported September 2024).
- Eligibility/sponsorship: not stated / not applicable.
- Why it matters: Shows foiling-control integration reaching production intent in Europe; control-system requirements will increasingly set foil operating envelopes.
- Deadline: none stated. Next action: background monitoring only.

### 3. Zero Emission Solent Tri Foiler
- **Relevance:** Tier 3
- Organization/location: Chartwell Marine (lead), Solent University and Newcastle Marine Services, United Kingdom.
- Official source URL: https://gtr.ukri.org/find-research-and-innovation/project/43447cc1-48d4-46c7-bfd8-8a829801d85b
- Verified details: £1.86 million project funded by Innovate UK under the Clean Maritime Demonstration Competition Round 3 (Department for Transport, UK SHORE) to develop and build a 12 m electric hydro-foiling trimaran demonstrator for up to 40 passengers on coastal routes, targeting 28 knots on 250 kW; demonstration period was rescheduled to April 2025 in the project record. One partner award record gives 1 April 2023 to 31 March 2025.
- Funding agency/amount: Innovate UK / Department for Transport, £1.86 million total as reported by Solent University.
- Eligibility/sponsorship: not stated / not applicable.
- Why it matters: A publicly funded foiling-ferry demonstrator at passenger scale; any published performance data would indicate practical foil loading and sea-state limits.
- Deadline: none (project period ended March 2025 per partner record; final outcomes not stated). Next action: check for demonstrator results if they appear.

## Notes
- Searches today covered December 2026 ventilation literature, historical superventilated/free-surface work, gas-leakage hysteresis, patents, and New Zealand, Australian, Canadian, EU and US funding sources. No new eligible funded project with a near-term deadline was found for this report; the Tasmania project above is citizenship-gated and closed.
- Interpretations are labelled as such; patent and project claims are reported as stated by their sources, not as verified performance.
