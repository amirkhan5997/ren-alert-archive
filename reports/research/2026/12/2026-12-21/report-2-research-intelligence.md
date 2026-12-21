# **Report 2 — Research Intelligence** — 21 December 2026

## A. Literature
### 1. Zero-emission fast ferries: technical feasibility of catamarans and hydrofoil vessels — Godø, Thorne, Sundvor & Steen (2026) — **High**
- Organization/location: NTNU Department of Marine Technology, Trondheim, Norway, with Institute of Transport Economics and Institute for Energy Technology.
- Official source URL: https://www.sciencedirect.com/science/article/pii/S0029801826022481 ; NTNU summary via https://techxplore.com/news/2026-11-high-ferries-reclaim-environmental-credentials.pdf
- Publication date: 2026, *Ocean Engineering* (announced November 2026); DOI not stated in sources retrieved.
- Verified findings: Using real 2019 data from 85 high-speed ferries on 95 Norwegian routes, both battery-electric and hydrogen fuel-cell vessels fit the feasibility criterion for all routes if two battery swaps per route are allowed. With hydrofoil technology energy demand drops about 46% fleet-average (about 38% per vessel quoted by Godø) and only one battery swap is required; without swapping, 98% of a hydrofoil fleet vs 78% of a catamaran fleet fall within the criterion, mitigating 88% vs 31% of direct CO2 respectively. Lift-off extra power is only a few percent of total energy.
- Relevance: Quantifies why foiling — and therefore foil loading, take-off and ventilation margin at hump speed — is now an energy-system design variable, not only a hydrodynamics one. *Interpretation:* the 46% figure is the number to cite when framing ventilation research for ferry operators/funders.
- Gap/idea: High-level assessment; foil-system hydrodynamic losses, ventilation events in waves, and control energy are not resolved — a coupled FASTSHIPS-type simulation with a ventilation-loss model would close that loop.
- Eligibility/deadline/funding: not applicable / not stated. Recommended next action: obtain full text and extract the hydrofoil resistance model assumptions for comparison with your foil-loading estimates.

### 2. Performance of partially submerged propellers — Hadler & Hecker (1968) — **High**
- Organization/location: Naval Ship Research and Development Center, US; 7th ONR Symposium on Naval Hydrodynamics, Rome, 25–30 August 1968, pp. 1449–1496.
- Official source URL: not stated (cited in https://www.mdpi.com/2073-4441/11/10/2015 and https://www.nature.com/articles/s41598-022-21959-x )
- Verified findings (as reported by later reviews): Identified partial- and full-ventilation zones in three-blade surface-piercing propellers; in partial ventilation air forms at the blade trailing edge and lift-to-drag/efficiency rise, while in full ventilation the cavity covers the entire blade back and efficiency falls below a submerged propeller. Immersion ratio 30–50% was reported as a suitable range.
- Relevance: The original partial/full ventilation taxonomy that later hydrofoil FW/PV/FV regime language parallels; useful historical anchor for regime-map discussions.
- Gap/idea: *Interpretation:* re-plotting Hadler–Hecker regime boundaries in modern Fr–loading coordinates could test whether propeller and hydrofoil inception collapse onto one criterion.
- Eligibility/deadline/funding: not applicable. Next action: seek DTIC/ONR symposium proceedings copy.

### 3. Olofsson's PSP-841B surface-piercing propeller experiments — Olofsson (1996) — **High**
- Organization/location: KaMeWa free-surface cavitation tunnel, Sweden.
- Official source URL: not stated; described in https://vtechworks.lib.vt.edu/bitstreams/69314f59-b6b3-468b-a0d1-560952dbb0bf/download and https://www.mdpi.com/2073-4441/11/10/2015
- Verified findings: Four-blade model 841-B tested over Froude number, cavitation number, yaw and shaft inclination, with five-component blade loads and flow cameras. For Fr ≥ 4 (as reported in later scaling reviews) Froude effect on cavity shape and mean load coefficients is negligible, though aeration depth decreases at lower Fr. Appropriate yaw can give high efficiency vs submerged propellers, with risk of severe vibration/resonance.
- Relevance: Still the standard validation geometry for surface-piercing CFD (URANS/VOF, BEM); a benchmark dataset for any ventilated-cavity solver validation.
- Gap/idea: *Interpretation:* check whether modern CFD reproduces Olofsson's Fr-independence threshold or merely the mean loads.
- Eligibility/deadline/funding: not applicable. Next action: locate the original 1996 report/geometry data before using PSP-841B as a validation case.

### 4. Control of Marine Propellers: From Normal to Extreme Conditions — Smogeli (2006, NTNU PhD thesis 2006:187) — **High**
- Organization/location: Department of Marine Technology, NTNU, Trondheim, Norway.
- Official source URL: https://folk.ntnu.no/assor/PhD%20Thesis/Smogeli_PhD_Thesis.pdf
- Verified findings: Systematic cavitation-tunnel and towing-tank tests of a ventilating propeller; a load-torque observer estimates torque loss online to detect ventilation, and an anti-spin controller reduces shaft speed until the ventilation incident terminates (i.e. engineered washout). Controllers validated in simulation and model experiments.
- Relevance: Directly transferable washout logic: detect lift/torque loss, back off the operating point, re-approach — the control analogue of ventilation hysteresis management for foils.
- Gap/idea: *Interpretation:* an anti-spin-style observer using foil lift/moment could trigger flap/incidence reduction before full ventilation establishes.
- Eligibility/deadline/funding: not applicable. Next action: read Chapter 2 experimental ventilation model for time constants.

### 5. Ventilated marine propeller performance in regular and irregular waves — Politis (1999) — **Medium**
- Organization/location: Department of Naval Architecture & Marine Engineering, National Technical University of Athens, Greece.
- Official source URL: https://www.witpress.com/Secure/elibrary/papers/CMEM99/CMEM99017FU.pdf
- Verified findings: Towing-tank open-water tests, two propellers (D = 0.2 m, P/D = 0.78 and 1.23), four shaft depths from fully submerged to axis at the undisturbed free surface, in regular and irregular waves at two advance ratios; thrust/torque coefficients reported against shaft depth, wave height, P/D and J.
- Relevance: Early irregular-wave ventilation dataset — complements McGregor et al. (1973, struts) and Young et al. (2023, hydrofoil waves) on the propeller side.
- Gap/idea: *Interpretation:* wave-height vs submergence scaling from Politis could be compared with hydrofoil wave-delayed inception.
- Eligibility/deadline/funding: not applicable. Next action: extract regime boundaries vs wave amplitude.

### 6. Experimental study on propeller air-drawings and bearing forces — Uchida (2006) — **Medium**
- Organization/location: Faculty of Maritime Sciences, Kobe University, Japan; circulating water channel (working section 1.2 m deep × 1.5 m wide × 5.5 m long).
- Official source URL: https://archive.iamu-edu.org/download/aga-7-proceedings/?wpdmdl=6719&ind=1633515489256&refresh=a2a7961c&filename=34_AdvancedEducation.pdf ; related J-STAGE record https://www.jstage.jst.go.jp/article/jime1966/17/6/17_6_445/_article/-char/en
- Verified findings: High-speed video plus four-component shaft-force measurement; partial (unstable) air-drawing — not full sheet ventilation — induces large bearing (perpendicular shaft) forces, in a narrow immersion/slip region; bearing forces exceed hull-wake shear-flow forces and vanish below a critical slip ratio of about 0.3–0.4 in the related experiments.
- Relevance: Shows the damaging regime is partial ventilation, paralleling partially-ventilated hydrofoil flutter/lift-loss concerns; force-fluctuation spectra are a detection signal.
- Gap/idea: *Interpretation:* partial-ventilation force signature could be a classifier target for foil ventilation-state sensing.
- Eligibility/deadline/funding: not applicable. Next action: note the three partial modes (unstable/non-uniform/uniform) from the Japanese companion papers.

## B. Research groups and collaborations
### 1. Laboratory for Ship and Marine Hydrodynamics (LSMH), National Technical University of Athens — **Medium**
- Organization/location: NTUA, Athens, Greece. Official source URL: https://www.mdpi.com/2077-1312/14/24/2441 (14 December 2026 stern-flow paper)
- Current activities: Towing-tank experiments (Politis ventilated-propeller work historically) plus in-house CFD, most recently comparative experimental/numerical stern wake-field evaluation for a bulk carrier (published 14 December 2026).
- Capabilities: Experimental towing tank with open-water propeller dynamometer; five-hole Pitot wake surveys; LSMH-developed CFD tools.
- Relevance: A European group with both wave/ventilation experimental heritage and active CFD — potential comparator for wave-ventilation experiments. PI/contact: not stated in sources retrieved (Politis email in 1999 paper is historical; do not rely on it).
- Eligibility/sponsorship/funding: not stated. Next action: check current LSMH staff/projects page before any approach; no contact made.

### 2. Faculty of Maritime Sciences, Kobe University — Makoto Uchida — **Medium**
- Organization/location: Kobe University, Japan. Official source URL: https://archive.iamu-edu.org/download/aga-7-proceedings/?wpdmdl=6719&ind=1633515489256&refresh=a2a7961c&filename=34_AdvancedEducation.pdf
- Current activities: Propeller air-drawing/ventilation and bearing-force experiments in a circulating water channel with high-speed imaging and multi-component dynamometry (work reported 2006; current status not stated).
- Relevance: Partial-ventilation force-fluctuation expertise complements hydrofoil partially-ventilated regime work. Contact: not stated in sources retrieved.
- Eligibility/sponsorship/funding: not stated. Next action: verify whether the group/facility is still active before treating as a collaboration target.

### 3. Marine Cybernetics Laboratory / Kongsberg University Technology Centre, NTNU — **Medium**
- Organization/location: NTNU, Trondheim, Norway. Official source URL: https://www.mdpi.com/2077-1312/8/1/31
- Current activities: Time-domain propeller ventilation force modelling (Kozlowska et al. 2020, previously reported), experiments in NTNU Marine Cybernetics Laboratories and SINTEF Ocean large towing tank; centre sponsored by Kongsberg Maritime (formerly Rolls-Royce Marine) and SINTEF Ocean.
- Relevance: Industry-sponsored ventilation-modelling pipeline — the route by which ventilation models reach thruster/foil control products. PI/contact: not stated.
- Eligibility/sponsorship/funding: industry-sponsored; amounts not stated. Next action: track Kongsberg UTC publications for foil-relevant control models.

## C. Funded projects
### 1. ZEVS: enabling Zero Emission passenger Vessel Services — Research Council of Norway 320659 — **High**
- Organization/location: Managed by Institute of Transport Economics, Oslo, Norway; partners NTNU, Institute for Energy Technology, KU Leuven, plus Norwegian agencies, counties, Ruter, Skyss/Kringom, Brødrene Aa, Statkraft, Seam, Pascal Technologies, MHTech.
- Official source URL: https://prosjektbanken.forskningsradet.no/en/project/FORISS/320659
- Funding: Collaborative and Knowledge-building project, Research Council of Norway and public/private stakeholders; awarded NOK 16.4 million (Prosjektbanken statistics listing).
- Dates/status: Kicked off February 2021, concluded December 2024 (project period listed 2021–2025); contributed to 3 doctoral and 5 master theses and 10 scientific works, including Godø et al. (2026) above and the FASTSHIPS software.
- Relevance: The funding vehicle behind the current NTNU hydrofoil-ferry evidence base; its successor funding (below) is where new foil hydrodynamics work would attach. Eligibility/deadline: closed; not applicable.
- Next action: use ZEVS outputs (route energy data, FASTSHIPS) as the applied framing for ventilation-margin research.

### 2. Norwegian government NOK 100 million support for zero-emission high-speed passenger ferries — **Medium**
- Organization/location: Norwegian government (administering agency not stated in source retrieved).
- Official source URL: not stated — reported only in a 15 June 2026 post by Sverre Steen: https://www.linkedin.com/posts/sverre-steen-766b136_it-was-recently-announced-that-the-norwegian-activity-7472245637854576641-vWRO
- Funding amount: NOK 100 million, as reported in that post; **not verified against an official announcement** in this run.
- Dates/status/eligibility/deadline: not stated.
- Relevance: If confirmed, a major new funding stream for hydrofoil fast ferries in Norway, reinforcing the SEA MOVE / ZEVS trajectory. Next action: verify via Norwegian government/Enova/Research Council sources before citing the amount.

## Notes
- No new December 2026 surface-piercing hydrofoil paper beyond the already-reported TU Delft JFM 2026 and SJTU 11 December 2026 items was found today; literature above is therefore historical canon (Hadler–Hecker, Olofsson, Politis, Smogeli, Uchida) plus the Godø et al. 2026 assessment.
- Interpretations are labelled as such; all other findings are as reported by the cited sources. Amounts/dates not verified are stated as not stated.
- Next rotation: Kruppa (1972), Hecker & Crown (1970), Rose & Kruppa (1991), Dyson (2000), Peterson (2005) surface-piercing propeller canon; FASTSHIPS non-linear dynamic lifting-line papers when published.
