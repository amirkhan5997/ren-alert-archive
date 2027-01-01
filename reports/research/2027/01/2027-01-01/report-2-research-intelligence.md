# Report 2 — Research Intelligence — 2027-01-01

No new January 2027 (or late-December 2026) surface-piercing ventilation journal paper was found beyond the TU Delft and SJTU work already reported, and the December flapping-foil arXiv items surfaced today were already reported. Today's value is the gravity/free-surface theory thread and a designed stable partial-cavitation foil.

## A. Literature

### 1. The effect of gravity and cavitation on a hydrofoil near the free surface
- Authors / year: Odd M. Faltinsen and Yuriy A. Semenov, 2008, Journal of Fluid Mechanics 597, 371–394.
- Source: DOI 10.1017/S0022112007009822
- **Relevance:** Tier 1
- Verified findings: Nonlinear analysis of steady cavity flow past a shaped hydrofoil beneath a free surface, with a closed cavity wake model, solved across a wide range of Froude numbers and submergence depths and validated against cavitating flat-plate and non-cavitating shaped-foil data. As submergence decreases or gravity increases, cavity length decreases; a limiting cavity size at zero cavitation number in the presence of gravity is found for various initial parameters.
- Why it matters: Gravity is not a small correction near the surface — it caps cavity size even at σ=0. That is a direct check on any CFD that treats a ventilated cavity as unbounded as Froude number falls.
- Gap: Steady, inviscid formulation; unsteady ventilation inception/washout is outside its scope.

### 2. Hydrofoil Drag Reduction by Partial Cavitation
- Authors / year: Eduard Amromin, Roger E. A. Arndt and Martin Wosnik, 2006, Journal of Fluids Engineering 128(5), 931–936. Companion: Amromin et al., "High-Performance Partially Cavitating Hydrofoils".
- Source: https://asmedigitalcollection.asme.org/fluidsengineering/article-abstract/128/5/931/477789/Hydrofoil-Drag-Reduction-by-Partial-Cavitation?redirectedFrom=PDF
- **Relevance:** Tier 2
- Verified findings: An inviscid-theory design procedure suppresses partial-cavity oscillations by tuning the local pressure gradient at cavity closure. The resulting OK-2003 foil (modified NACA-0015 suction side) showed, in water-tunnel tests, drag reduction and up to a 100% increase in lift-to-drag ratio versus noncavitating conditions, retained within a 3° angle-of-attack range and cavitation-number variation of about ±0.2, with force pulsations reduced to noncavitating levels and performance retained at 15° sweep. Later work found both natural and ventilated cavities stable near α=6°, σ=1.04, and comparative tests proved general similarity between natural and ventilated partial cavitation on this foil.
- Why it matters: This is the counterpoint to ventilation-as-failure: a section deliberately shaped so the cavity closure pressure gradient stabilises the cavity. The closure-gradient criterion is testable in CFD section sweeps.
- Interpretation (labelled): Designed for submerged partial cavitation, not surface-piercing atmospheric ventilation; transfer of the closure-gradient idea to ventilated surface-piercing foils is interpretation.

### 3. Nonlinear calculation of arbitrarily shaped supercavitating hydrofoils near a free surface
- Authors / year: Osamu Furuya, 1975, Journal of Fluid Mechanics 68, 21–40.
- Source: https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/nonlinear-calculation-of-arbitrarily-shaped-supercavitating-hydrofoils-near-a-free-surface/3DA320124584543294B23F66B9A0E98B
- **Relevance:** Tier 2
- Verified findings: A nonlinear exact solution for two-dimensional, gravity-free, incompressible potential flow around an arbitrarily shaped supercavitating hydrofoil near a free surface, solved by Newton's method with functional iteration. Force coefficients, pressure distribution and cavity free-streamline shapes were computed for practical foils with general camber and leading-edge thickness.
- Why it matters: The gravity-free baseline that Faltinsen–Semenov (item 1) later corrects; comparing the two isolates exactly what gravity changes.
- Gap: Gravity neglected by construction.

### 4. Three-dimensional theory on supercavitating hydrofoils near a free surface
- Authors / year: Osamu Furuya, 1975, Journal of Fluid Mechanics 71, 339–359.
- Source: DOI 10.1017/S0022112075002613
- **Relevance:** Tier 2
- Verified findings: Large-aspect-ratio supercavitating hydrofoils near a free surface, inviscid and irrotational with gravity and surface tension neglected. The near-foil flow is solved two-dimensionally by nonlinear free-streamline theory, then a three-dimensional downwash correction is applied via Prandtl lifting-line theory. The method handles arbitrary planform/profile, rounded leading edge, twist and small dihedral; pressure distributions and cavity/free-surface shapes are given as functions of spanwise position.
- Why it matters: Spanwise cavity variation near a free surface was already computable in 1975 by strip theory — a cheap sanity model for spanwise ventilation extent in 3D CFD.
- Interpretation (labelled): Lifting-line downwash cannot capture tip-vortex-induced ventilation; that mechanism is outside the model.

### 5. Effects of Ambient Conditions, the Gravity Field, and Struts on Flows over Ventilated Hydrofoils
- Authors / year: R. Altmann and C. Elata, Hydronautics, Inc. Technical Report 605-1, May (year not stated in the citing source retrieved; companion TR 605-2 is Elata 1967, reported 30 December).
- Source: cited in https://archive.org/download/DTIC_ADA030749/DTIC_ADA030749.pdf
- **Relevance:** Tier 1
- Verified findings (via citing source): Baker's TAP-1/TAP-2 design notes took strut downwash angles from Altmann–Elata experimental data for ventilated hydrofoils with a 12% parabolic strut (scaled by 1.5 for TAP-1's 18% strut), and took the free-surface upwash angle (1.48° for a flat plate at depth/chord = 1 at design lift coefficient, applied linearly spanwise) from Altmann's report.
- Why it matters: This is the experimental source behind the strut–foil interference corrections actually used in a naval foil design — strut downwash and free-surface upwash were treated as first-order, spanwise-varying inputs, not afterthoughts.
- Gap: Full text not retrieved today; quantitative curves not extracted.

### 6. Supercavitating hydrofoil (US Patent 3,498,247)
- Authors / year: Eugene H. Handler, filed 29 November 1967, issued 3 March 1970, assigned to the United States as represented by the Secretary of the Navy.
- Source: https://patents.google.com/patent/US3498247A/en
- **Relevance:** Tier 3
- Verified findings: The patent addresses unpredictability of lift/drag of supercavitating hydrofoils in waves, attributed to wave-induced pressure variations shifting the cavity detachment line over the upper surface. The invention uses geometry defining a fixed line of detachment so the cavity is stabilised and lift/drag becomes predictable, including under wave motion.
- Why it matters: An early, explicit statement that detachment-line mobility — not just cavity presence — is the source of force unpredictability, which is the same distinction modern ventilation work makes between inception location and regime stability.
- Gap: Patent claims, not peer-reviewed performance data.

## B. Research groups and collaborations

### 1. Center for Ocean Renewable Energy / Atlantic Marine Energy Center, University of New Hampshire
- Organisation / location: University of New Hampshire, Durham, New Hampshire, USA. Director: Martin Wosnik, Professor of Mechanical and Ocean Engineering (joined UNH faculty spring 2008; previously SAFL, University of Minnesota).
- Source: https://CEPS.UNH.EDU/mechanical-engineering/research/fluids-research
- **Relevance:** Tier 2
- Verified: Wosnik's lineage runs directly through the SAFL ventilated-supercavity and OK-2003 programmes (Literature item 2) into marine hydrokinetic turbines, cavitation inception criteria for hydrokinetic turbine blades, and flexible-hydrofoil FSI in cavitating flow. At UNH he directs the Center for Ocean Renewable Energy and the Atlantic Marine Energy Center (AMEC), a DOE-funded consortium with Stony Brook University, Lehigh University and the Coastal Studies Institute.
- Why it matters: A US group where ventilated/partial cavitation expertise now sits inside a funded marine-energy centre — relevant both as a collaboration target and as a model of where cavitation skills are being redeployed.
- Contact: not stated in sources retrieved.

### 2. Mechmath LLC (Eduard Amromin)
- Organisation / location: Mechmath LLC, USA (location not stated in sources retrieved). Principal: Eduard L. Amromin.
- Source: https://meetings.aps.org/Meeting/DFD05/Session/GE.1
- **Relevance:** Tier 3
- Verified: Amromin appears as the theory partner to SAFL experiments across the OK-2003 design (Literature item 2), ventilated partially cavitating hydrofoils in periodic gusts (Kopriva, Arndt, Amromin & Wosnik, APS DFD 2005 — gust generated by upstream oscillating NACA flaps, ±10°, lift/drag and ventilation flowrate measured versus steady inflow), and later cavity-content/pulsation analysis (2018).
- Why it matters: A rare example of a small specialist theory outfit embedded in a university experimental programme; the gust work is directly relevant to ventilation under unsteady inflow.
- Contact: not stated in sources retrieved.

## C. Funded projects

### 1. ONR grant N00014-18-1-2333 — hydrofoil performance and hysteresis in ventilated flows
- Organisation / location: University of Michigan group (Damley-Strnad, Harwood, Young and co-workers; work already reported 2019). Programme contacts named in acknowledgements: Kelly Cooper and Ki-Han Kim.
- Funding: US Office of Naval Research grant N00014-18-1-2333, acknowledged alongside N00014-16-1-2433 (already reported). Amount: not stated. Start/completion dates: not stated.
- Source: https://www.marinepropulsors.com/proceedings/2019/WA2-2.pdf
- **Relevance:** Tier 1
- Verified: This grant supported quantification of hydrodynamic performance and hysteresis response of hydrofoil geometries in ventilated flows, explicitly framed as a proxy for surface-piercing and supercavitating propulsors and control fins. Reported results include ventilation incepting at lower angle of attack as depth Froude number increases, and lift coefficient decreasing with speed in fully ventilated flow due to effective-camber reduction as the cavity lengthens.
- Why it matters: It completes the ONR funding lineage behind the Michigan ventilation/hysteresis dataset, which is the main US experimental reference for regime boundaries.
- Status: outputs published 2019; current status not stated.

### 2. Atlantic Marine Energy Center (AMEC) for Advancing the Marine Renewable Energy Industry and Powering the Blue Economy
- Organisation / location: University of New Hampshire (lead), with Stony Brook University, Lehigh University and Coastal Studies Institute, USA. Principal investigator: Martin Wosnik.
- Funding: US Department of Energy, Office of Energy Efficiency and Renewable Energy, Water Power Technologies Office, Award DE-EE0009450. Amount: $9.7 million over four years as announced 2 November 2021; UNH's scholar record lists AMEC as 2021–2027 (a later award number DE-EE0011379 is also cited). 
- Source: https://www.eurekalert.org/news-releases/933493
- **Relevance:** Tier 3
- Verified: AMEC is a university-led consortium advancing wave, tidal and ocean-current energy research, development and testing, including a tidal test site at Portsmouth, New Hampshire. UNH department highlights for 2025 report three further DOE grant awards to AMEC totalling $2.4 million.
- Why it matters: Contextual, not ventilation-specific — but it shows the funding vehicle now sustaining a leading cavitation researcher's group, and the marine-energy direction his hydrofoil work has taken.
- Status: active per UNH records to 2027; exact current phase not stated.

### 3. DARPA-supported low-drag partially cavitating hydrofoil programme (OK-2003)
- Organisation / location: Saint Anthony Falls Laboratory, University of Minnesota, with Mechmath LLC, USA. Researchers: Eduard Amromin, Roger E. A. Arndt, James Kopriva, Martin Wosnik.
- Funding: Supported by DARPA (stated in APS DFD 2004 abstract). Amount: not stated. Dates: not stated; outputs span Cav-2003 through the 2006 journal papers and 2005 gust experiments.
- Source: https://flux.aps.org/meetings/YR04/DFD04/baps/abs/S250002.html
- **Relevance:** Tier 2
- Verified: The programme designed and tested the OK-2003 low-drag partially cavitating hydrofoil (Literature item 2), including ventilated operation in steady flow and periodic gusts.
- Why it matters: Identifies the funder behind the stable-partial-cavitation design concept — a defence drag-reduction programme, which explains the emphasis on retained performance across angle and cavitation number rather than peak performance.
- Status: completed (outputs to 2006).

## Notes
- Searches today covered January 2027 new papers (none new beyond Delft/SJTU already seen), Dobay–Baker 1974 (bibliographic record only: AIAA/SNAME Advanced Marine Vehicles Conference, San Diego, February 1974 — full text not retrieved), Wosnik/OK-2003, Altmann–Elata TR 605-1, Furuya 1975, Faltinsen–Semenov 2008, UNH/AMEC, ONR N00014-18-1-2333, and Horizon Europe waterborne calls (open calls noted only; funding opportunities belong to Report 1).
- Next leads: Gedney 1977 MIT thesis on spanwise gravity effect (full text); Agrawal & Cheng 1977 non-linear transverse-gravity cavity flow (DTIC ADA039780, ONR N00014-75-C-0679); Street 1965 gravity-effects note; Lee et al. 2016 cavitator-configuration comparison.
