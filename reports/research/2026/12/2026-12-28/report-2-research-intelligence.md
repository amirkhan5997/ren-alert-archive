# Report 2 — Research Intelligence — 2026-12-28

No new December 2026 surface-piercing ventilation journal paper was found beyond the TU Delft and SJTU work already reported. Today's value is historical canon (Brentjes, Acosta–Wade), a June 2026 TU Delft thesis on automated ventilation image classification, and surface-wetting routes to ventilation control.

## A. Literature

### 1. Measurements of the Water Surface Contour Behind a Hydrofoil of Moderate Aspect Ratio
- Authors / year: J. Brentjes, 1964. Caltech Hydrodynamics Laboratory Report E-110.4, ONR Contract Nonr 220(43).
- Source: https://ia802802.us.archive.org/35/items/DTIC_AD0600066/DTIC_AD0600066.pdf
- **Relevance:** Tier 1
- Verified findings: NACA 16-206 rectangular hydrofoil, chord 3 in, aspect ratio 1.33, on a NACA 16-006 strut. Downwash creates a long narrow surface depression extending many chords aft; when trailing-vortex cores come close enough to that depression, "flash ventilation" of the vortices and entire upper surface occurs abruptly. Air entrained downstream travels forward helically inside the vortices to the model. Distance between vortex core and lowest point of depression identified as an important onset parameter; speed, angle of attack, submergence and flap angle varied.
- Why it matters: A mechanistic precursor to modern tip-vortex-induced ventilation — onset framed as vortex-core proximity to a deformed free surface, not just foil-surface pressure. Directly testable in CFD by tracking core-to-surface distance against inception.
- Interpretation (labelled): The trough geometry may explain why some stability maps fail at shallow submergence where the surface is strongly drawn down.

### 2. Selectively Ventilated Ring Wing Hydrofoils
- Authors / year: A. J. Acosta and R. B. Wade, 1967 (Caltech Hydrodynamics Laboratory monograph; companion 1965 measurements on fully wetted and ventilated ring-wing hydrofoils).
- Source: https://feeds.library.caltech.edu/groups/Hydrodynamics-Laboratory/monograph.html
- **Relevance:** Tier 1
- Verified findings: Bibliographic record verified; full text not retrieved today. Acosta's 1973 review frames the question this work addressed experimentally: a ventilated state used for lift control must be established or removed rapidly to be useful dynamically.
- Why it matters: Early deliberate-ventilation-as-control work — the inverse of suppression — relevant to washout/formation timescales and hysteresis width.
- Gap: Retrieve full text via Caltech library / DTIC before citing quantitative results.

### 3. Experimental Observations on the Flow Past a Plano-Convex Hydrofoil
- Authors / year: R. B. Wade and A. J. Acosta, 1966.
- Source: https://explore.openaire.eu/search/publication?pid=10.1115%2F1.3645828 (DOI 10.1115/1.3645828)
- **Relevance:** Tier 2
- Verified findings: Under some partial-cavitation conditions, strong periodic oscillations in cavity length and forces; reduced frequency depends on cavitation number and angle of attack, weakly on tunnel speed at low angle and substantially speed-independent at the highest angle. Peak-to-peak force oscillation up to about 20% of mean force.
- Why it matters: Canonical cavity-length oscillation band (later summarised as roughly 3/4–4/3 chord) — a benchmark for unsteady ventilated/cavitating CFD force spectra.

### 4. Image processing for hydrofoil strut ventilation at moderate Froude number
- Author / year: Mees de Graaf, TU Delft MSc thesis (AE5222), June 2026.
- Source: https://repository.tudelft.nl/file/File_d0117b7b-531a-411a-ae22-4456b9845c6c
- **Relevance:** Tier 1
- Verified findings: Quasi-automated framework combining unsupervised clustering and image processing (modified Hough Gradient Method) to extract cavity closure angle and classify ventilated-strut flow features from high-speed towing-tank imagery at yaw, moderate Froude number. Cases with a laminar separation bubble show more forward free-surface drawdown and steeper depth gradient than other ventilation cases.
- Why it matters: A ready-made analysis pipeline idea for classifying ventilation regimes from imagery, and a physical marker (drawdown position/gradient) distinguishing separation-bubble-triggered cases.
- Recommended next action: Skim methods chapter for feature definitions reusable on any towing-tank/CFD image set.

### 5. When superhydrophobicity can be a drag: ventilated cavitation and splashing effects in hydrofoil and speed-boat model tests
- Authors / year: I. U. Vakarelski, F. Kamoliddinov, A. Jetly and S. T. Thoroddsen, 2021, Colloids and Surfaces A, 127344.
- Source: https://repository.kaust.edu.sa/items/7f86ea8b-07fa-4bb0-976c-8704386b3eb2 (DOI 10.1016/j.colsurfa.2021.127344)
- **Relevance:** Tier 2
- Verified findings: Nanoparticle superhydrophobic coating on a hydrofoil boat caused plastron-enhanced ventilated cavitation and water jets, reducing speed by more than 30%; on a speed-boat propeller it inhibited surface piercing and prevented planing transition, up to three times lower speed.
- Why it matters: Counterexample to "air layer = drag reduction": a sustained plastron can seed ventilation. Relevant caution for any coating/fence suppression concept.

### 6. Modified Contact Line Dynamics about a Surface-Piercing Hydrofoil
- Authors / year: Morgane Grivel, David Jeon and Morteza Gharib (Caltech), APS DFD 2016.
- Source: https://meetings-archive.aps.org/dfd/2016/g14/8
- **Relevance:** Tier 2
- Verified findings: Alternating hydrophobic/hydrophilic bands (perpendicular or parallel to flow) on one side of a surface-piercing hydrofoil, other side uniformly hydrophilic; Re 10^4–10^5, angle of attack −10° to 10°, free to move side-to-side on air bearings. Wave trains and altered free-surface elevation observed; lateral forces from asymmetric wetting measured.
- Why it matters: Surface patterning as a passive contact-line / bow-wave control lever — adjacent to ventilation inception, where contact-line behaviour gates air ingress.

## B. Research groups and collaborations

### 1. Laboratory of Hydraulic Machines / Cavitation Research Group, EPFL
- Organisation / location: EPFL, Lausanne, Switzerland. PI: Mohamed Farhat.
- Source: https://sp80.ch/focus-on-foils-and-superventilation/ ; https://www.epfl.ch/research/technology-transfer/mitigation-of-vortex-induced-vibration-through-a-new-passive-control/
- **Relevance:** Tier 2
- Verified: High-speed cavitation tunnel exceeding 50 m/s, used to optimise Hydroptère foils and, from fall 2019, SP80 superventilating fins (first superventilation work in that tunnel). Research includes tip-vortex cavitation hysteresis vs dissolved gas content (desinence threshold can reach atmospheric pressure via outgassing) and Euler–Lagrangian non-condensable-gas cavitation modelling on an elliptical NACA 16020 hydrofoil.
- Why it matters: Gas-content/outgassing mechanism for cavity persistence is a plausible contributor to ventilation hysteresis that pure VOF CFD misses.
- Contact: not stated in sources retrieved.

### 2. University of British Columbia — Jaiman group
- Organisation / location: University of British Columbia, Canada. PI: Rajeev K. Jaiman.
- Source: https://meetings-archive.aps.org/dfd/2021/m29/8 ; https://meetings-archive.aps.org/dfd/2023/l36/8/
- **Relevance:** Tier 2
- Verified: NSERC-supported finite-element framework for cavitating flows with fluid-structure interaction; unsteady cavitation over a pitching NACA66 hydrofoil at Re 800,000 with drag reduction from controlled pitching; dynamic subgrid-scale modelling of tip-vortex cavitating flow over an elliptical NACA66_2-415 at Re 8.95×10^5.
- Why it matters: Computational FSI + cavitation capability in Canada, complementary to experimental ventilation groups.
- Contact: not stated in sources retrieved.

### 3. SP80 hydrodynamics team
- Organisation / location: SP80 (Switzerland), with EPFL and METAS towing tank, Bern.
- Source: https://sp80.ch/focus-on-foils-and-superventilation/
- **Relevance:** Tier 3
- Verified: Industrial team optimising superventilating/hyperventilating foils for an 80-knot sailing record attempt; combined EPFL cavitation tunnel (no free surface) with METAS 142 m towing tank (40+ runs in a day) because foil–surface interaction cannot be modelled in the tunnel alone; parallel numerical models for design sweeps.
- Why it matters: A live industrial test case where ventilation is the operating regime, not a failure mode; their tunnel-vs-tank validation split mirrors CFD validation needs.
- Contact: not stated in sources retrieved.

## C. Funded projects

### 1. Fluid-structure interactions of non-cavitating and cavitating lifting surfaces
- Organisation / location: Australian Maritime College, University of Tasmania, Launceston. Primary supervisor: James Venning.
- Source: https://www.utas.edu.au/research/degrees/available-projects?id=12209
- **Relevance:** Tier 2
- Verified: PhD project in the Cavitation Research Laboratory; unsteady FSI of hydrofoils/propellers/control surfaces under turbulent inflow and cavitation (sheet/cloud cavitation altering pressure distribution, added mass, forcing, noise); novel instrumentation including a smart shape-sensing backbone for live hydrofoil deflection monitoring. Status: closed / under assessment (apply-by was 1 October 2026). Scholarship $34,315 per annum for 3.5 years if RTP/TGRS awarded; tuition offset domestic only.
- Why it matters: Shape-sensing backbone is directly transferable to flexible surface-piercing hydrofoil experiments.

### 2. Microbubble size distributions in the wake of cavitating flows
- Organisation / location: Australian Maritime College, University of Tasmania, Launceston. Primary supervisor: James Venning.
- Source: https://www.utas.edu.au/research/degrees/available-projects?id=12214
- **Relevance:** Tier 2
- Verified: PhD project on microbubble formation (~0.1 mm) from cavitation on lifting surfaces via dissolved-gas diffusion into vapour cavities, plus modification of pre-existing bubble populations (nuclei activation, rectified diffusion, turbulent fragmentation). Closing date 1 March 2027; scholarship $34,315 per annum for 3.5 years if RTP/TGRS awarded.
- Why it matters: Gas-diffusion pathway parallels the EPFL outgassing finding — dissolved gas as an active player in cavity persistence and wake bubbles.

### 3. Mitigation of vortex induced vibration through a new passive control
- Organisation / location: EPFL Cavitation Research Group. Project leader: Mohamed Farhat.
- Source: https://www.epfl.ch/research/technology-transfer/mitigation-of-vortex-induced-vibration-through-a-new-passive-control/
- **Relevance:** Tier 3
- Verified: Trailing-edge passive device to prevent coherent vortex structures, reducing flow-induced vibration/noise and flutter risk; applications include lifting foils for high-speed boats. Budget CHF 27,400. Dates: not stated.
- Why it matters: Trailing-edge treatment is also where base ventilation initiates; interaction worth watching.

### 4. Modified contact line dynamics about a surface-piercing hydrofoil (ONR N00014-11-1-0031)
- Organisation / location: Caltech (Gharib group). Funding: Office of Naval Research grant N00014-11-1-0031, plus NSF GRFP DGE-1144469.
- Source: https://meetings-archive.aps.org/dfd/2016/g14/8
- **Relevance:** Tier 2
- Verified: Historical funded programme behind Literature item 6; amount and dates not stated in source retrieved.
- Why it matters: Shows ONR has funded contact-line/wetting control for surface-piercing bodies — a framing for future proposals.

## Notes
- Searches today covered Brentjes/Acosta–Wade canon, December 2026 new papers (none new beyond Delft/SJTU already seen), flapping-foil arXiv, EPFL/UBC/SP80 groups, and ARC/NSERC/CORDIS/NSF project angles (direct hydrofoil grants remain weak via general search; projects sourced via university pages and grant acknowledgements).
- Next leads: Brentjes 1962 base-ventilated family full text, Huang 1965, Verron & Michel 1984, Franc & Michel 2004, SP80 recent trials.
