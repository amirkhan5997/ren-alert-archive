# Report 5 — Hydrofoil Research News — 13 December 2026

No new ventilation-specific paper or announcement dated 12–13 December 2026 was found. Today's six items are previously unreported developments from late November–December 2026, ordered by relevance tier. (Report 2 today already covers the May 2026 *Ocean Engineering* fence-formation and T-foil-yaw papers, so they are not repeated here.)

## 1. Near a free surface, an undulating hydrofoil has an optimal submergence — and is pulled towards the surface
- **Relevance tier:** High
- **Date:** published online 3 November 2026, *Journal of Fluid Mechanics* 1046, A36
- **Authors:** Tian-Yu Gao, Peng-Nan Sun, Kai-Jun Huang and Yuan-Sen Liu
- **Summary:** Smoothed-particle-hydrodynamics simulations of a self-propelled undulating hydrofoil held at fixed submergence near a free surface, varying submergence depth and body-wave wavelength. Cruising speed falls monotonically as submergence decreases, but propulsive efficiency is non-monotonic, giving an optimal submergence depth for maximum efficiency. Efficiency falls monotonically with increasing wavelength, though at shallow submergence an optimal wavelength maximises cruising speed. Close to the surface the foil feels an attractive force towards it, so a negative angle of attack is needed to hold depth; wave generation intensifies at shallow depth and long wavelength, yet under mild wave-breaking the near-surface efficiency can still exceed deep-water operation.
- **Significance:** A clean statement that free-surface proximity is not simply a penalty for undulating propulsion: there is an efficiency optimum, bought at the cost of a surface-attraction force that must be trimmed out.
- **Relevance to your doctoral research:** Directly relevant to the flapping/undulating-foil strand near a free surface, and the surface-attraction/trim result is a useful analogue for depth-keeping of surface-piercing foils approaching ventilation conditions (interpretation).
- **Potential implications / questions:** Where does the efficiency optimum sit relative to the submergence at which ventilation inception becomes likely, and does wave breaking at the optimum already entrain air?
- **Source:** https://www.cambridge.org/core/search?filters%5BauthorTerms%5D=Peng+Liu&eventCode=SE-AU (publisher listing for *J. Fluid Mech.* 1046, A36)
- **Source type:** peer-reviewed

## 2. Flapping-foil wake turbulence peaks at the free surface, measured by acoustic Doppler velocimetry
- **Relevance tier:** High
- **Date:** 8 December 2026, ASME IMECE-INDIA 2026 proceedings (V001T01A002)
- **Authors / organisations:** ASME Digital Collection listing (authors not shown in the abstract record retrieved)
- **Summary:** A 3D-printed flapping hydrofoil in a laboratory tank was characterised with acoustic Doppler velocimetry at 10 Hz over 20 minutes, at three depths. Vertical velocity fluctuations dominated: near the free surface peak-to-peak fluctuations reached about 0.55 m/s vertically versus 0.40 m/s streamwise and 0.18 m/s transverse, while near the bottom fluctuations fell by 35–45%. Turbulence intensity peaked near the surface (~170%), dipped at mid-depth (~80%) and rose again near the bottom (~120%); turbulent kinetic energy near the surface (~15 cm²/s²) was about 2.5 times the mid-depth value, with vertical fluctuations contributing 45–55% of the total.
- **Significance:** Quantifies how strongly a flapping foil's wake is amplified by the free surface and damped by a nearby boundary — the depth-dependence any near-surface flapping-foil model has to reproduce.
- **Relevance to your doctoral research:** A compact experimental reference for free-surface amplification of flapping-foil wake unsteadiness, relevant when judging whether measured surface effects in your own configuration are foil-driven or boundary-driven (interpretation).
- **Potential implications / questions:** Does the surface turbulence peak coincide with surface deformation/breaking that could feed air entrainment at higher flapping amplitudes?
- **Source:** https://asmedigitalcollection.asme.org/imece-india/proceedings-abstract/IMECE-INDIA2026/90042/V001T01A002/1238820
- **Source type:** preliminary (conference paper)

## 3. Operator-inference reduced-order model for two-phase free-surface flows, 100–10,000× faster in interpolation
- **Relevance tier:** General
- **Date:** submitted 7 December 2026 (arXiv:2612.10711)
- **Authors:** Cyrille Allery, Carlos Núñez Fernández and Erwan Liberge
- **Summary:** A non-intrusive reduced-order model based on operator inference for two-phase volume-of-fluid simulations of water waves. Because density and viscosity are affine in volume fraction, the governing equations are polynomial (at most cubic) in volume fraction and velocity, and the reduced model's linear/quadratic/cubic structure is derived directly from that; operators are inferred from projected snapshots by regularised least squares, solved in dual form because unknowns outnumber snapshots. Trained on olaFlow snapshots and assessed on a parametric 2D wave flume and a 3D wave tank with a pile, it gives small relative errors in wave-height interpolation with speed-ups of two to four orders of magnitude over the full-order model.
- **Significance:** Structure-preserving ROMs for two-phase free-surface flow are exactly what fast parameter sweeps (inception maps, stability boundaries) would need, if they extrapolate reliably.
- **Relevance to your doctoral research:** Methodologically relevant to ventilation parameter-space exploration, where full CFD per operating point is expensive; the cubic volume-fraction coupling is the feature that distinguishes this from single-phase ROMs (interpretation).
- **Potential implications / questions:** Can the approach survive the sharp, topology-changing interface of a ventilated cavity, and how does it behave in extrapolation rather than interpolation?
- **Source:** https://arxiv.org/abs/2612.10711
- **Source type:** preprint

## 4. Bureau Veritas grants Approval in Principle for Vessev's VS-9 electric hydrofoil
- **Relevance tier:** General
- **Date:** December 2026
- **Organisations:** Bureau Veritas (Australia & New Zealand); Vessev (Auckland)
- **Summary:** Bureau Veritas has granted Approval in Principle (AiP) for the VS-9 after a formal Technical Qualification Assessment of its novel technologies, opening the way to deliver classed VS-9s for commercial operation worldwide starting in 2027. The 10-passenger vessel cruises at 25 knots with 40 nautical miles range at full load (50 at light load) in Hardtop configuration, with a flight-control system adjusting up to 100 times per second (company/classification-society figures). The first VS-9, *Kermadec*, has been in passenger service with Fullers360 on Auckland's Waitematā Harbour since January 2025 under Maritime New Zealand certification; orders are reported from Australia (Fly Derwent, Hobart), Europe (Finn Lough, Northern Ireland) and the United States (FlyTahoe).
- **Significance:** Classification-society AiP is the gate between national certification and exportable, insurable commercial hydrofoil operation — a maturity signal for the small electric foiling-ferry class.
- **Relevance to your doctoral research:** Contextual: classed operation will generate the in-service reliability and sea-state-limit data that bound where foilborne operation (and its ventilation margins) is actually permitted (interpretation).
- **Potential implications / questions:** What sea-state and ride-height limits does the class notation impose, and are they set by ventilation/foil-emergence criteria?
- **Source:** https://www.bureauveritas.com.au/newsroom/bureau-veritas-grants-approval-principle-vessevs-vs-9-electric-hydrofoil
- **Source type:** announcement

## 5. Yamaha publishes a pair of hydrofoil drive-control patent applications
- **Relevance tier:** General
- **Date:** published 26 November 2026 (US 2026/0374423 A1 and US 2026/0374424 A1; filed May 2026)
- **Organisation:** Yamaha Motor Co., Ltd.
- **Summary:** Two related applications for hydrofoil drive control on a vessel with a left/right pair of hydrofoils whose angle of attack is adjusted by actuators. One uses steering-angle, attitude and speed sensing to command foil rotation; the other calculates hull heave from actual vessel speed, pitch angle, yaw angle and heading, then rotates each foil to achieve a target pitch consistent with that heave.
- **Significance:** A major marine OEM patenting sensor-fused, per-foil incidence control indicates where production foiling craft are heading: continuous incidence management rather than fixed-foil geometry.
- **Relevance to your doctoral research:** Indirect but relevant to ventilation mitigation by control: incidence is the primary lever on inception margin, and these filings show the sensing set industry considers sufficient (interpretation).
- **Potential implications / questions:** Do the control laws include any explicit ventilation or foil-emergence detection, or only attitude/heave regulation?
- **Source:** https://patent.fyi/US20260374423/ and https://patent.fyi/US20260374424/
- **Source type:** announcement (patent applications; not granted patents)

## 6. ARC Team USA's AC75 cracks its foredeck after a third nosedive in three days
- **Relevance tier:** General
- **Date:** 11 December 2026, Pensacola, Florida
- **Organisations:** ARC Team USA (America's Cup challenger, ex-American Magic AC75)
- **Summary:** After a third nosedive in as many sailing days, the US challenger stopped sailing with a crack in the mid-section of the foredeck extending over the sheerline, with a visible deck ripple; damage appeared confined to the starboard side. The cause has not been disclosed and the incident was apparently not captured on video; a full analysis is planned into whether loads were underestimated. Earlier in the week (7 December) a mainsail-traveller release had forced a nosedive, and the team noted the boat pops onto its foils a couple of knots earlier than in 2024, attributed to lighter all-up weight on foils designed for a different displacement.
- **Significance:** A reminder that foilborne stability margins on repurposed AC75s — lighter boat, legacy foils — are being found empirically, with structural consequences.
- **Relevance to your doctoral research:** No ventilation cause is reported and none should be assumed; the value is as a full-scale data point on foil/weight mismatch and pitch-stability limits in the current America's Cup cycle (interpretation).
- **Potential implications / questions:** Will the recon programme publish the foil-loading/ride-height conditions of the nosedives, and was foil emergence or ventilation involved?
- **Source:** https://www.yachtsandyachting.com/news/302131/AC-Recon-Dec-7-US-team-battles-gremlins
- **Source type:** announcement / recon reporting
