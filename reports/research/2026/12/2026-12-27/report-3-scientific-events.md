# Report 3 — Scientific Events — 27 December 2026

Four new events found today, all methods/training-leaning rather than hydrofoil-specific. The nearest actionable deadline is MPT 2027, the 22nd International Conference on Multiphase Production Technology, whose title-and-abstract submission closes **29 January 2027** — but it is an industry multiphase-production meeting (subsea/oil-and-gas leaning) and its conference date, location and fees are not stated on the official page checked, so it is a marginal fit. Two HLRS (Stuttgart) CFD trainings follow in March 2027: a five-day on-site OpenFOAM workshop (registration closes 7 February 2027) and a five-day online Introduction to CFD covering finite-volume/finite-element/discontinuous-Galerkin/lattice-Boltzmann methods, turbulence modelling and HPC parallelisation (registration closes 21 February 2027); both charge €430 for PhD students outside the EU/EU-associated countries. A free-standing online NHR4CES turbulence-modelling training (RANS/LES/hybrid in OpenFOAM) on 4 May 2027 rounds out the list, with its registration link not yet provided and cost not stated. Deadline reminders due today: 14-day reminders for three 10 January 2027 deadlines (Salt Intrusion summer-school application, FEniCS 2027 travel support, IUTAM multiphase registration) and a 30-day reminder for the 26 January 2027 Coastal Resilience Talks webinar.

## 1. MPT 2027 — 22nd International Conference on Multiphase Production Technology

- **Organising institution / location:** ISAVFT; conference date and location not stated on the official page checked
- **Official source URL:** https://isavft.co.uk/multiphase-home/
- **Relevance:** Tier 3
- **Date and time:** Conference date/time not stated on the page checked (the series' previous edition was Lisbon, September 2025 — do not assume the 2027 venue or month)
- **Location and format:** Not stated; online option not stated
- **Speakers and topics:** Multiphase production technologies across energy, process and minerals industries: subsea/onshore/unconventional production, flow assurance, long-distance tiebacks and deepwater developments, multiphase flow modelling, simulation and field validation, data-driven analytics and automation, pumping/boosting/separation, plus carbon capture, hydrogen and geothermal flow characterisation. Priority is explicitly given to field applications and case studies with measurable business value. Named speakers not stated
- **Abstract / paper submission deadlines:** **Title and abstract due 29 January 2027**, submitted by email to the organiser (address on the official page); time of day and time zone not stated
- **Registration deadline and cost:** Registration deadline, fees, student discounts and travel funding not stated on the page checked
- **Opportunities to present research:** Yes — contributed papers/case studies, peer-reviewed per the organiser, with proceedings historically on OnePetro
- **Why it matters:** The multiphase modelling/simulation and subsea-production scope touches ventilated/cavitating-flow methods only indirectly, and the field-case-study priority makes a hydrofoil-ventilation contribution a poor fit; included mainly because the abstract deadline is near and the modelling track exists, not as a recommended target
- **Recommended next action:** No action recommended unless a multiphase-modelling angle with field validation is available; if considered at all, confirm date, location and fees with the organiser before drafting anything

## 2. CFD with OpenFOAM — HLRS Training Workshop

- **Organising institution / location:** HLRS (High Performance Computing Center Stuttgart), University of Stuttgart, Germany
- **Official source URL:** https://www.hlrs.de/training/2027/of1
- **Relevance:** Tier 2
- **Date and time:** 1–5 March 2027, starting 08:45 CET on 1 March (02:45 EST) and ending 16:15 CET on 5 March (10:15 EST); all times Central European Time (Berlin) per the official page
- **Location and format:** On-site in Stuttgart (classroom course with paper slide copies, group exercises and a social event); online option not stated. English language, 33 hours of content
- **Speakers and topics:** Five-day workshop for beginners and those with CFD background: OpenFOAM case setup, meshing with snappyHexMesh and cfMesh, pre-/post-processing utilities and libraries such as swak4Foam, basic solvers, code structure and first steps in own coding, with lectures and hands-on CFD examples. Linux knowledge advised; programming basics required for some exercises. Named instructors not stated on the page checked
- **Abstract / paper submission deadlines:** None — training workshop, no contribution call
- **Registration deadline and cost:** **Registration closes 7 February 2027.** Fees: €430 for PhD students/employees at a university or public research institute outside the EU or EU-associated countries (the applicable category from Stevens); €215 EU/EU-associated outside Germany; €110 German institutions; €50 students without a master's. Travel funding not stated
- **Opportunities to present research:** None stated
- **Why it matters:** OpenFOAM case setup, meshing and solver-code structure are directly transferable to free-surface/ventilated hydrofoil CFD workflows, but five days on-site in Stuttgart at the €430 non-EU rate plus travel is a significant cost for introductory-to-intermediate material; most valuable if OpenFOAM becomes a primary solver
- **Recommended next action:** Decide by late January only if OpenFOAM adoption is planned and the trip can combine with other European travel; otherwise prefer the online HLRS course below or the May NHR4CES session

## 3. Introduction to Computational Fluid Dynamics — HLRS Online Training Programme

- **Organising institution / location:** HLRS and IAG, University of Stuttgart, taught with DLR (German Aerospace Center) Institute of Software Methods for Product Virtualisation; online
- **Official source URL:** https://www.hlrs.de/training/2027/cfd1
- **Relevance:** Tier 2
- **Date and time:** 8–12 March 2027, starting 09:15 CET on 8 March (03:15 EST) and ending 15:30 CET on 12 March (09:30 EST); daily sessions run on Central European Time, so live attendance from New York/New Jersey means early mornings
- **Location and format:** Online via Webex, in English; 30 hours of content, with hands-on cluster sessions (APES-Suite tools: Seeder grid generation, ParaView, Ateles/Musubi parallel solvers). Slides, exercises and recordings of the 2024 online edition are available in HLRS self-study materials
- **Speakers and topics:** Numerical methods for CFD in an HPC context: compressible and incompressible flows, finite-element, finite-volume and discontinuous-Galerkin methods, lattice-Boltzmann method, grid generation, turbulence modelling, higher-order discretisations and parallelisation (final day). Main instructor Dr.-Ing. Harald Klimach, with contributors from DLR, TU Dresden (Prof. Jochen Fröhlich), IAG Stuttgart and HLRS. Prerequisites: PDEs and physics basics; shell/Unix experience recommended
- **Abstract / paper submission deadlines:** None — training programme, no contribution call
- **Registration deadline and cost:** **Registration closes 21 February 2027** (extended registration phase; late registrations still possible subject to capacity, possibly with late/no cluster access). Fees: €430 for PhD students outside the EU, EU-associated or PRACE countries (the applicable category from Stevens); €215 EU/EU-associated/PRACE outside Germany; €110 German institutions; €50 students without a master's. Travel funding not applicable / not stated
- **Opportunities to present research:** None stated
- **Why it matters:** A broad, methods-level survey (FV/FE/DG/LBM, turbulence, HPC scaling) from a major European HPC centre, attendable online without travel; the compressible-flow emphasis and 03:15 EST starts reduce its value, and the free 2024 recordings may cover much of the same ground
- **Recommended next action:** Check the free 2024 self-study recordings first; register by 21 February 2027 only if the live cluster hands-on sessions justify €430 and the early-morning schedule

## 4. Introduction to Turbulence Modeling and Numerical Implementation — NHR4CES Online Training Programme

- **Organising institution / location:** NHR4CES SDL Fluids (contact: Louis Krüger, TU Darmstadt); online
- **Official source URL:** https://www.nhr4ces.de/2027-05-04-training-introduction-to-turbulence-modeling-and-numerical-implementation/
- **Relevance:** Tier 2
- **Date and time:** 4 May 2027, 13:00–17:00; time zone not stated on the official page (if Central European Summer Time, that is 07:00–11:00 EDT — verify when registering)
- **Location and format:** Online, in English; beginner level, aimed at students, doctoral researchers and early-career scientists; capacity stated as no limit. A working OpenFOAM and ParaView installation is recommended for the practical examples
- **Speakers and topics:** Fundamental concepts and governing equations of turbulence modelling in CFD: RANS, LES and hybrid RANS/LES approaches compared (assumptions, capabilities, limitations, selection guidance), with OpenFOAM numerical setup of representative turbulent cases covering pre-processing, simulation setup/execution and post-processing. Named speakers beyond the contact person not stated
- **Abstract / paper submission deadlines:** None — training session, no contribution call
- **Registration deadline and cost:** Registration is online but the link is "soon to be provided" on the official page; registration deadline, cost, student discounts and travel funding not stated — do not assume it is free
- **Opportunities to present research:** None stated
- **Why it matters:** A compact, online RANS/LES/hybrid refresher with OpenFOAM practice is a low-commitment way to sanity-check turbulence-model choices for ventilated/free-surface simulations, provided the cost (once stated) is modest and the time zone works from the US East Coast
- **Recommended next action:** Revisit the official page in early 2027 for the registration link, cost and time zone; register only if free or low-cost

## Deadline reminders

- **Deadline reminder (14 days):** Summer School on Salt Intrusion in Estuaries — application submission due **10 January 2027**. https://scor-int.org/2026/12/03/summer-school-on-salt-intrusion-in-estuaries/
- **Deadline reminder (14 days):** FEniCS 2027 — travel support application due **10 January 2027**. https://fenicsproject.org/fenics-2027/
- **Deadline reminder (14 days):** IUTAM Symposium on Environmental and Extreme Multiphase Flows — registration closes **10 January 2027**. https://conf.code.iitm.ac.in/conf/IUTAM_EEMF/
- **Deadline reminder (30 days):** Coastal Resilience Talks webinar (CMCC) — webinar / register before **26 January 2027**. https://www.cmcc.it/lectures_conferences/exploring-depth-dependent-coastal-transport-and-dispersion-through-lagrangian-observations-in-the-baltic-sea

Near-term deadlines already reminded and still open: WAC CFD Semester 2027 R1 registration 30 December 2026; ICBEOS 2027 early-bird registration, SPH Winter School registration, ML4Fluids 2027 abstract, Philip Roe Award nomination and ICNMMF-6 registration all 31 December 2026.
