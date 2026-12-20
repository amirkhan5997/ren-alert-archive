# Report 5 — Hydrofoil Research News — 20 December 2026

No new hydrofoil-ventilation paper was found for 19–20 December 2026; Candela's €25m raise, Vessev's VS-12 unveil and the *Rigel* investigation update were already reported, with no further *Rigel* development beyond 18 December, and Report 2 today covered the SJTU ventilated-cavity paper. Seven new items follow, highest relevance first.

## 1. Review of hydrofoil drag reduction for high-performance sailing: free-surface, cavitation and air-lubrication strategies in one framework
- **Relevance tier:** High
- **Date:** 28 August 2026 (not previously reported); *Physics of Fluids* 38, 081305
- **Author:** Mark W. Muller
- **Summary:** The review synthesises 136 peer-reviewed studies from 2006–2026 spanning biomimetic surface modifications, cavitation management, free-surface interaction control, advanced materials and manufacturing, machine-learning-assisted optimisation, air lubrication and practical sailing applications. It proposes a unifying classification by dominant mechanism — viscous drag, pressure drag, cavitation-related losses and free-surface-induced drag. Reported drag reductions range from about 4–8% for riblet surfaces to up to 80% for air-lubrication systems under favourable conditions, with strong sensitivity to Reynolds number, cavitation number, angle of attack, submergence depth and implementation. The author identifies a marked imbalance between computational studies and full-scale validation, with most technologies at intermediate maturity, and names Reynolds-number scaling, turbulence–cavitation interaction, durability, multiphysics coupling and the lack of standardised validation as key challenges.
- **Significance:** A single current map of where foil drag-reduction claims sit against validation evidence — useful for discounting headline percentages that have no full-scale backing.
- **Relevance to doctoral research:** Directly adjacent: its free-surface and cavitation categories frame the same loss mechanisms that ventilation triggers, and its scaling/validation critique applies to towing-tank ventilation data extrapolated to full-scale foils.
- **Implications/questions:** Where does deliberate or tolerated ventilation sit in this taxonomy — purely a loss, or, as in trans-cavitating concepts, a controllable state? Does the review's validation gap argue for standardised ventilation reporting (Froude, submergence, inception/washout angles) alongside drag claims?
- **Link:** https://pubs.aip.org/aip/pof/article-abstract/38/8/081305/3403294/Drag-reduction-of-hydrofoils-for-high-performance?redirectedFrom=fulltext
- **Source type:** peer-reviewed (review)

## 2. TEAMER modelling of the Pterofin Skimmer: near-surface flapping-foil power extraction, with report and data released
- **Relevance tier:** High
- **Date:** 18 November 2026 (post-access report and associated data published; not previously reported)
- **Organisations:** Pterofin; US National Laboratory of the Rockies (NLR, formerly NREL), via TEAMER RFTS-15
- **Summary:** The Skimmer harnesses energy near the water surface with an oscillating hydrofoil that flaps and pitches. NLR ran a large design-parameter sweep with a reduced-order blade-element-momentum (BEMT) model, then higher-fidelity CFD on selected regions. BEMT assumptions limited accuracy, especially for unsteady flow separation: as flap frequency grew, the CFD–BEMT discrepancy grew, and CFD total power coefficient was lower than BEMT in all cases, with the highest CFD value 0.177. The work points to large pitch amplitude and a non-sinusoidal motion profile as performance levers, while noting CFD covered only a few operating conditions from a large parameter space. The submission includes the post-access report, all associated data and scripts to replicate its plots.
- **Significance:** A documented mid- versus high-fidelity error budget for a near-surface flapping foil, released openly rather than held as company data.
- **Relevance to doctoral research:** Methodological and physical: quantified BEMT overprediction for unsteady near-surface foils is a caution for low-order flapping-foil models, and the frequency-dependent error growth mirrors unsteady free-surface effects in his own regime.
- **Implications/questions:** How much of the BEMT error is free-surface proximity versus separation modelling? Would a non-sinusoidal profile that helps power extraction also change ventilation or air-entrainment risk at shallow submergence?
- **Links:** https://www.geoplatform.gov/search?filters=keyword:|:post-access report ; https://www.pterofin.com/national-laboratory-of-the-rockies.html
- **Source type:** announcement (technical report and dataset release; preliminary modelling results)

## 3. BUET team wins First Prize in the 2026 IHS Mandles Prize with ANN-surrogate hydrofoil shape optimisation
- **Relevance tier:** General
- **Date:** 2026 (university announcement; page undated, not previously reported)
- **Organisations/people:** Bangladesh University of Engineering and Technology (BUET), Department of Naval Architecture and Marine Engineering; Nayma Hassan Emu, Minhazul Islam, Tayyib Ahsan, Md. Abdul Kader, Tajimur Rafi, Muztaba Rafid Rhythm and Md. Ebrahim Hossen, supervised by Prof. Dr. Z. I. Awal; prize awarded by the International Hydrofoil Society (IHS)
- **Summary:** The winning entry, "Efficient Hydrodynamic Shape Optimization Using Artificial Neural Network-Based Surrogate Model with Adaptive Sampling Strategy", grew from an undergraduate thesis and an IEEE-published adaptive-sampling refinement. Using an ANN surrogate with constrained optimisation, the team reports a 58.68% increase in lift coefficient using 173 samples, against 28.16% from one-shot Sobol sampling under the same sample budget.
- **Significance:** Shows what won the most recent Mandles Prize — surrogate-based shape optimisation with a clear sample-efficiency comparison — ahead of the 2027 cycle (expression of interest due 1 February 2027, per Report 1).
- **Relevance to doctoral research:** Directly relevant as competitive intelligence for a possible 2027 Mandles entry, and methodologically: adaptive sampling is the same efficiency question that arises when mapping a ventilation stability boundary with expensive CFD or tank runs.
- **Implications/questions:** Would a ventilation-constrained objective (inception margin, not just lift) with adaptive sampling near the bistable boundary be a stronger 2027 entry than a pure performance optimisation?
- **Link:** https://name.buet.ac.bd/news/buet-wins-first-prize-in-the-2026-mandles-prize-for-hydrofoil-excellence
- **Source type:** announcement (university report of award; performance figures as reported by the team)

## 4. Plastron stability of superhydrophobic post textures in turbulent flow: three-stage wetting transition and optimal dimensions
- **Relevance tier:** General
- **Date:** 15 December 2026; *Physics of Fluids* 38, 125153
- **Author:** Foram S. Fanasia et al.
- **Summary:** Experiments in a turbulent channel (mean-flow Reynolds number 3,300–28,800) with a 50 mm superhydrophobic surface of post geometries (diameter, height and spacing varied over 100–600 µm), monitored by reflected-light and bright-field microscopy. With increasing Reynolds number the trapped gas layer passed through three stages — Cassie–Baxter, partially wetted with the interface pinned to texture sidewalls, then fully wetted Wenzel. Transition occurred at higher Reynolds number with smaller texture spacing and greater texture height; post diameter had little effect. The critical Reynolds number for the Wenzel transition agreed with a model balancing pressure fluctuations against surface tension, and combining that stability model with a slip-length model yields optimal texture dimensions maximising drag reduction while keeping the plastron stable at a given Reynolds number.
- **Significance:** Predictive design rules for keeping an air layer alive under turbulent pressure fluctuations, rather than reporting drag reduction at a single condition.
- **Relevance to doctoral research:** Adjacent air-layer physics: the pressure-fluctuation-versus-surface-tension balance governing gas-layer collapse is the microscale counterpart of ventilated-cavity stability and washout, and relevant to any surface treatment intended to delay or promote ventilation.
- **Implications/questions:** Could a texture optimised for plastron stability on a foil suction surface either suppress ventilation inception (stable thin air layer, no cavity growth) or seed it (ready air path) — and which way does the transition scaling point at foil Reynolds numbers?
- **Link:** https://pubs.aip.org/aip/pof/article/38/12/125153/3410394/Plastron-stability-and-optimal-texture-dimensions
- **Source type:** peer-reviewed

## 5. Cavitation-performance optimisation of a Clark-Y hydrofoil for grid fins, extended to a foil cascade (preprint)
- **Relevance tier:** General
- **Date:** Posted 26 November 2026 (not previously reported)
- **Authors:** As listed on the preprint record (not retrieved in full here)
- **Summary:** CST geometric parameterisation with Latin-hypercube sampling and a Kriging surrogate mapping geometry to cavitating hydrodynamic performance, based on two-dimensional transient simulations. The optimised foil has increased leading-edge camber and thickness, shifting the low-pressure region toward the trailing edge; maximum lift-to-drag ratio rises by 16%, with performance improved under most operating conditions. Applied to a three-foil unit cascade representing grid-fin elements, the optimised section is reported to improve both isolated-foil and cascade performance.
- **Significance:** Another data point in the surrogate-optimisation line (cf. items 1 and 3), here with cavitation behaviour rather than lift alone as the design concern, and with cascade interference explicitly checked.
- **Relevance to doctoral research:** Low–moderate: leading-edge geometry changes that move the suction peak are exactly the kind of change that would move ventilation inception on a surface-piercing foil, though that is untested here (submerged, cavitating, two-dimensional).
- **Implications/questions:** Does the thicker, more cambered leading edge that helps cavitation performance raise or lower the ventilation inception angle at moderate Froude number?
- **Link:** https://www.preprints.org/manuscript/202611.2862
- **Source type:** preprint (not peer-reviewed)

## 6. Tudor Team Alinghi christens its modified AC75 and opens Naples base
- **Relevance tier:** General
- **Date:** 18 December 2026
- **Organisation:** Tudor Team Alinghi
- **Summary:** The Swiss team christened its AC75 *Alinghi*, returned to the team's original black livery, and opened its new waterfront base in Bagnoli, Naples. Modification work began in April when the boat moved from Barcelona to Genoa: structural tests to check Barcelona repairs were passed, the previous blue paint stripped, cockpits modified to the new rule and obsolete equipment removed or modernised. The boat travelled from Genoa to Naples in stages in early November, mainly at night. Nathalie Brugger, who will be the first woman to sail on board the AC75, performed the christening. No sailing was reported; the team signed off until 2027.
- **Significance:** Another AC75 programme reaches the Naples venue with a rule-modified boat; the structural-test pass after repair is the technically notable step.
- **Relevance to doctoral research:** Background full-scale foiling context only; no foil or ventilation detail was disclosed.
- **Implications/questions:** When Alinghi starts sailing from Bagnoli, recon coverage may add a further data point on foil behaviour in Naples conditions.
- **Link:** https://www.alinghi.com/news/391_Tudor-Team-Alinghi-christens-its-AC75-and-opens-new-Team-Base
- **Source type:** announcement (team press release)

## 7. Open CC0 carbon T-foil blade dataset: parametric geometry, 22-ply laminate schedule and layup screening
- **Relevance tier:** General
- **Date:** 7 December 2026 (updated 8 December 2026; not previously reported)
- **Organisation:** Addcomposites
- **Summary:** A public-domain (CC0-1.0) open engineering study of an 840 mm swept T-foil blade (22 plies, six zones, 0.42 kg): parametric OpenCascade.js NURBS geometry (210 mm root chord tapering to 95 mm tips, 72 mm tip sweepback, NACA-0012-inspired profile), the full laminate schedule, flat-coupon classical-laminate-theory screening, and automated-fibre-placement course verification in simulation. The article argues that 0-degree spars fail without a torsion-box layup.
- **Significance:** A freely reusable foil geometry-plus-laminate benchmark, of the kind usually proprietary, suitable for structural or manufacturing method comparisons.
- **Relevance to doctoral research:** Low and practical: a documented composite foil layup is a reference if flexible-foil structural modelling or specimen design is needed; hydrodynamic performance was not assessed.
- **Implications/questions:** Could the open geometry serve as a shared benchmark for coupled hydroelastic foil simulations?
- **Link:** https://www.addcomposites.com/post/carbon-fiber-hydrofoil-layup-design-22-ply-torsion-box
- **Source type:** announcement (open dataset / commercial engineering blog; claims not independently verified)
