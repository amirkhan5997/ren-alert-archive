# **Report 2 — Research Intelligence** — 25 December 2026

No new December 2026 surface-piercing hydrofoil ventilation journal paper was found beyond the TU Delft and SJTU papers already reported. Today's literature closes three historical leads carried over from earlier runs (Yim, Hsu & Chen, Moeny), adds the October 2026 holographic NACA66 paper and a December 2026 groove-control CFD paper, and adds Song's 1969 cavity-vibration report.

## A. Literature
### 1. Linear theory on water entry and exit problems of a ventilating thin wedge — Yim (1974)
- **Relevance:** Tier 1
- Organization/location: Journal of Ship Research; author affiliation not stated in the record retrieved (related NSRDC Report 3171, 1969, cited in later literature).
- Official source URL: https://onepetro.org/JSR/article/18/01/1/175368/Linear-Theory-on-Water-Entry-and-Exit-Problems-of
- Publication date: Journal of Ship Research 18(1), 1–11, 1 March 1974. DOI: not stated in the record retrieved.
- Verified findings: A simplified model of the ventilating blade of a partially submerged propeller — a two-dimensional flat-sided wedge and a cambered wedge entering a free surface and exiting at another free surface a circular-path length away — with pressure and drag calculated at each instantaneous position by conformal mapping. The central result is a great difference in pressure distributions between the entry and exit phases. Related earlier work: Yim (1969) on linearized water entry/exit with ventilation, and Yim (1971, IUTAM Leningrad) on gravity and ventilation effects in water entry of thin foils.
- Why it matters: Entry/exit asymmetry is the unsteady ancestor of ventilation hysteresis: a foil section that has ventilated on entry does not retrace its pressure distribution on exit, so inception and washout thresholds should not be expected to coincide even in inviscid theory.
- Gap/idea: *Interpretation:* compare Yim's entry-vs-exit pressure split against modern CFD of a surface-piercing foil cycled in immersion at fixed angle of attack, to separate the inviscid history effect from viscous separation-trigger effects.
- Eligibility/deadline/funding: not applicable / not stated. Recommended next action: retrieve via library and extract the flat-plate vs cambered-wedge pressure curves.

### 2. On the pulsation of finite, ventilated cavities — Hsu & Chen (1962)
- **Relevance:** Tier 1
- Organization/location: Hydronautics, Incorporated, USA; prepared under Bureau of Ships Fundamental Hydromechanics Research Program SR 099-01-01.
- Official source URL: https://archive.org/download/DTIC_AD0294802/DTIC_AD0294802.pdf
- Publication date: Hydronautics Technical Report 115-4, November 1962 (DTIC AD0294802).
- Verified findings: Linearized theory of a symmetrical forebody in harmonic motion with harmonically varying cavity pressure, applied in detail to cavity resonance behind a stationary slender wedge in an infinite medium. Self-excited pulsations at discrete frequencies are possible through interaction between the surrounding liquid flow and compression/expansion of the contained gas; resonance frequencies are independent of the actual wedge size, and occurrence depends on the gas property through an equivalent Mach number defined from liquid density, gas density, flow speed and gas sound speed. The first four predicted resonance frequencies are somewhat higher than Silberman & Song's free-jet-tunnel observations, with a similar trend; the free jet surface is shown not to be a necessary condition for self-excited pulsation.
- Why it matters: This is the gas-compressibility mechanism behind ventilated-cavity resonance, complementing Woods (1966, reported 24 December): cavity pressure is not a passive boundary condition but a dynamic state variable, which matters for any CFD that imposes atmospheric cavity pressure rigidly.
- Gap/idea: *Interpretation:* test whether adding a lumped compressible-gas cavity-pressure equation to a ventilation CFD model reproduces discrete pulsation frequencies that fixed-pressure cavity models miss.
- Eligibility/deadline/funding: not applicable. Recommended next action: extract the equivalent-Mach-number criterion and Table I frequency comparison.

### 3. Vibration of cavitating hydrofoils — Song (1969)
- **Relevance:** Tier 1
- Organization/location: St. Anthony Falls Hydraulic Laboratory, University of Minnesota, USA.
- Official source URL: https://experts.umn.edu/en/publications/vibration-of-cavitating-hydrofoils-2/
- Publication date: October 1969 (report; http://purl.umn.edu/108329 as cited in the record retrieved).
- Verified findings: Primarily experimental free-jet water-tunnel study of force and moment fluctuations on cavitating two-dimensional hydrofoils. Force and moment were quite steady if the cavity was longer than two chords, unless excessive ventilation caused cavity pulsations; shorter cavities were generally very unstable with severe vibrations. A cavity of any length was basically unstable, oscillating at a characteristic frequency primarily a function of cavity length. Largest-amplitude vibration often occurred when cavity length was approximately one chord; flutter-like vibrations appeared in the first and second natural modes of the two-degree-of-freedom elastic support, at frequencies practically independent of cavity length, with the severest first-mode response near one-chord cavity length and second-mode response more likely for very short cavities.
- Why it matters: A concrete danger map — cavity length near one chord is the worst case for load fluctuation and hydroelastic excitation — directly relevant to partially ventilated states, where cavity extent is intermediate rather than fully developed.
- Gap/idea: *Interpretation:* plot modern partially ventilated CFD/experimental load spectra against cavity-length-to-chord ratio to check whether the one-chord maximum persists for air-ventilated (not only vapour-cavitating) cavities near a free surface.
- Eligibility/deadline/funding: not applicable. Recommended next action: obtain full text from the Minnesota record for the fluctuation amplitudes by cavity length.

### 4. Jet–supercavity interaction: insights from experiments — Moeny, Krane, Kirschner & Kinzel (2015)
- **Relevance:** Tier 2
- Organization/location: Applied Research Laboratory, Pennsylvania State University, USA (Kirschner: Applied Physical Sciences).
- Official source URL: https://beta.iopscience.iop.org/article/10.1088/1742-6596/656/1/012162/pdf
- Publication date: Journal of Physics: Conference Series 656, 012162, 2015 (CAV2015). DOI: 10.1088/1742-6596/656/1/012162.
- Verified findings: Experiments in the 1.22 m Garfield Thomas Water Tunnel at Froude numbers 14.5 and 26.2, with a converging nozzle at the base of a 27.9 mm, 37° cone cavitator, testing Paryshev's (2006) claims on jet interaction with the ventilated-cavity closure region. Overall predicted trends were observed but data did not fully collapse on Paryshev's two parameters (jet thrust-to-drag ratio and stagnation-pressure ratio), indicating neglected effects are measurable. In the regime where jet stagnation pressure exceeds exterior pressure, the jet penetrates closure, increases gas leakage and shrinks the cavity. The companion CFD paper (Kinzel et al., same proceedings, 012133) found jet and ventilation gas mix poorly, the jet can transition the cavity from recirculating to axial internal flow (extra leakage), can lengthen the cavity, and can invoke wake instabilities driving pulsation.
- Why it matters: Closure-region momentum input controls gas leakage — the sink side of the ventilation balance. For a surface-piercing foil, spray/root flows and tip-vortex suction play an analogous closure-forcing role, so leakage need not scale with cavity size alone.
- Gap/idea: *Interpretation:* a closure-forcing parameter for natural ventilation (e.g. tip-vortex circulation relative to cavity pressure head) could explain why washout is abrupt once leakage overwhelms free-surface air supply.
- Eligibility/deadline/funding: not applicable / not stated. Recommended next action: extract the regime map in thrust-to-drag vs stagnation-pressure-ratio space.

### 5. From millimeters to microns: holographic decoding of multiscale cavitating flows — Wang, Tian & Huang (2026)
- **Relevance:** Tier 2
- Organization/location: Beijing Institute of Technology, Beijing, China.
- Official source URL: https://link.springer.com/article/10.1007/s00348-026-04324-w
- Publication date: Experiments in Fluids, version of record 15 October 2026. DOI: 10.1007/s00348-026-04324-w.
- Verified findings: High-speed imaging combined with digital in-line holography around a NACA66 hydrofoil (85 mm chord, 8° incidence per the preprint record) at inflow velocities 6.0–9.5 m/s, resolving sequential inception, sheet and cloud cavitation regimes. Sauter mean diameter shows a critical spatial transition around U = 7.5 m/s. Microbubble size probability densities follow a double power law: −10/3 scaling for super-Hinze bubbles and −4/3 for sub-Hinze microbubbles. The Hinze scale acts as a dynamic indicator of local turbulent intensity, shifting from 80–110 μm in the shedding zone to 55–80 μm in the wake.
- Why it matters: Quantifies the dispersed-bubble population that ventilation and cavitation models usually lump into a single void fraction — relevant to air-entrainment leakage estimates and to how bubbly wake water changes re-inception downstream.
- Gap/idea: *Interpretation:* check whether ventilated-cavity leakage bubbles obey the same double power law; if the sub-Hinze population dominates number density, optical void-fraction estimates of entrained air will be biased.
- Eligibility/deadline/funding: not applicable / not stated. Recommended next action: note the holography setup parameters as a diagnostic template for microbubble measurement.

### 6. The influence of local groove structure on the cavitation dynamics and unsteady flow mechanism of hydrofoils on the suction surface — Wang, Lu, Huang & Dong (2026)
- **Relevance:** Tier 2
- Organization/location: affiliations not stated in the record retrieved (9th International Conference on Pumps and Fans, ICPF2026).
- Official source URL: https://iopscience.iop.org/article/10.1088/1742-6596/3347/1/012139
- Publication date: Journal of Physics: Conference Series 3347, 012139, 2026. DOI: 10.1088/1742-6596/3347/1/012139.
- Verified findings: Large-eddy simulation with the Zwart–Gerber–Belamri cavitation model for a NACA66 hydrofoil with suction-surface grooves of varying depth. Grooves have limited effect on time-averaged cavity volume but transform large-scale periodic cloud-cavitation shedding into multi-scale dispersed cavitation. Best performance at groove depth 0.010c: drag reduced 7.14% and lift-to-drag ratio increased 5.52% versus the ungrooved foil. Mechanism given: grooves enhance shear-layer instability, break down large vortical structures, and weaken cavitation–vortex coupling.
- Why it matters: A passive surface-geometry lever on cavity coherence, in the same family as fences and obstacles already reported — but note this is vapour cavitation on a submerged foil, not air ventilation at a free surface, so transfer is unproven.
- Gap/idea: *Interpretation:* a groove/fence that disperses a vapour cavity might instead provide an air-ingress path on a surface-piercing foil; the sign of the effect could reverse, which is a testable CFD question.
- Eligibility/deadline/funding: not applicable / not stated. Recommended next action: note the 0.010c optimum only as a starting parameter for any surface-modification study.

## B. Research groups and collaborations
### 1. IIHR—Hydroscience & Engineering, University of Iowa — Stern Lab and Harwood ventilation work
- **Relevance:** Tier 1
- Organization/location: University of Iowa, Iowa City, IA, USA. Named researchers in retrieved sources: Frederick Stern (director, Stern Lab), Casey M. Harwood (IIHR affiliation on the 2017/2019 surface-piercing hydrofoil papers).
- Official source URL: https://stern.lab.uiowa.edu/personnel/frederick-stern
- Current activities: Experimental and computational naval ship hydrodynamics — free-surface waves and turbulence, propulsors and cavitation, viscous flow, uncertainty analysis; archived experimental validation datasets from the IIHR towing tank. Harwood's IIHR-affiliated work includes dynamic-load/vibration measurement and inverse modelling on a flexible surface-piercing hydrofoil (SMP'17, with CNR-INSEAN) and hydrodynamic performance/hysteresis empirics for ventilated hydrofoils (SMP'19, with Michigan): lift coefficient roughly speed-independent fully wetted but decreasing with speed fully ventilated as the cavity lengthens, and ventilation incepting at lower angle of attack as Froude number rises.
- Capabilities: IIHR towing tank with archived EFD benchmark datasets for CFD validation; CFDShip-Iowa lineage including sharp-interface cavitation modelling (Michael, Yang & Stern, 2017).
- Why it matters: Harwood's hysteresis empirics and inverse load reconstruction are among the most directly reusable results for ventilation modelling, and the archived validation data are a rare public benchmark source.
- Eligibility/deadline/funding: not stated; no open opportunity identified. Recommended next action: mine the EFD dataset index for ventilated-foil validation cases; no contact made.

### 2. Caltech GALCIT — Brennen/Acosta cloud-cavitation and air-injection programme (historical)
- **Relevance:** Tier 2
- Organization/location: California Institute of Technology, Pasadena, CA, USA. Named researchers: Christopher E. Brennen, A. J. Acosta, Garrett E. Reisman.
- Official source URL: https://thesis.caltech.edu/1201/
- Current activities: Historical programme (1990s) rather than a verified current group: dynamics and acoustics of cloud cavitation on three-dimensional oscillating hydrofoils (Hart, Brennen & Acosta; Reisman, Wang & Brennen, JFM 1998), showing bubbly shock-wave structures in collapsing clouds dictate noise/damage; air injection into cloud cavitation on an oscillating hydrofoil (Reisman, Duttweiler & Brennen, 1997; Reisman PhD thesis 1997, DOI 10.7907/48X3-7X08) reducing radiated noise by a factor greater than 200 at sufficient air flow rates.
- Capabilities: Low Turbulence Water Tunnel (30.5 × 30.5 cm × 2.5 m test section per the 1997 paper), oscillating-foil apparatus to 50 Hz, surface-pressure and hydrophone instrumentation.
- Why it matters: The clearest quantification that adding non-condensable gas transforms cavity collapse dynamics — the physical reason a ventilated cavity is cushioned relative to a vapour cavity, and a caution that air content changes load spectra, not only mean lift.
- Eligibility/deadline/funding: not stated; historical programme, current activity not verified. Recommended next action: read Reisman's thesis air-injection chapter; no contact made.

### 3. Ocean Engineering Research Centre (OERC), Memorial University of Newfoundland
- **Relevance:** Tier 3
- Organization/location: Memorial University of Newfoundland, St. John's, Canada. Named researchers in retrieved sources: David Molyneux (OERC director since 2016), Wei Qiu and Heather Peng (propeller leading-edge defect project).
- Official source URL: https://www.mun.ca/engineering/research/centres-and-facilities/research-centres/oerc/facilities/
- Current activities: Ship and offshore hydrodynamics with emphasis on ice/harsh-environment operations; a Mitacs Accelerate project on leading-edge manufacturing defects on a modified NACA 66 propeller section, examining minimum pressures and cavitation-bucket effects by CFD with cavitation-tunnel testing planned (partner: Dominis Engineering; dates/amount not stated in the record retrieved).
- Capabilities: 54 m towing tank with wavemaker (per Memorial sources), deep tank, advanced marine hydrodynamics laboratory, autonomous oceans systems laboratory, small-vessel simulator; nearby National Research Council facilities in St. John's include larger towing tanks, offshore basin, ice tank and cavitation tunnel (per historical sources — current access not verified).
- Why it matters: A Canadian towing-tank/cavitation ecosystem in the priority geography, and the leading-edge-defect work speaks to roughness sensitivity of inception; direct hydrofoil-ventilation activity was not verified, hence Tier 3.
- Eligibility/deadline/funding: not stated. Recommended next action: monitor only; no contact made.

## C. Funded projects
### 1. Multi-scale modelling of polydisperse cloud cavitation — Chalmers (Bensow)
- **Relevance:** Tier 2
- Organization/location: Chalmers University of Technology, Gothenburg, Sweden (Mechanical Engineering, Marine Technology). Contact: Rickard Bensow.
- Official source URL: https://research.chalmers.se/en/project/11967
- Funding agency/programme: Swedish Research Council (VR), project ID 2024-04704. Amount: not stated in the record retrieved. Dates: 2025–2028 (Chalmers participation). Status: current; page updated 29 May 2026.
- Objectives: Develop a simulation model giving significantly improved accuracy for complex cloud-cavitation dynamics at reasonable computational cost, across applications from rotating machinery to marine flows, to better control vapour-bubble-cloud development and understand underlying mechanisms.
- Why it matters: Polydisperse bubble-population modelling is exactly the missing sub-model between resolved cavity CFD and the microbubble statistics in entry A5; outputs from a group already central to hydrofoil-safety work (Chalmers) are worth tracking.
- Eligibility/deadline: Swedish national research grant, already awarded; not an open call. Recommended next action: watch for 2027 model publications and any open validation cases.

### 2. Predicting turbulent multi-phase flows with high fidelity: a physics-based approach — ONR MURI (Mahesh)
- **Relevance:** Tier 2
- Organization/location: Led from University of Minnesota (Krishnan Mahesh), with Caltech, UC Santa Barbara, University of Iowa, University of Michigan, MIT, Johns Hopkins and the Australian Maritime College among collaborators named in retrieved sources.
- Official source URL: https://experts.umn.edu/en/projects/predicting-turbulent-multi-phase-flows-with-high-fidelit/
- Funding agency/programme: US Office of Naval Research, Multidisciplinary University Research Initiative (MURI), grant N00014-17-1-2676 per a project paper; $6.5 million per UC Santa Barbara's announcement. Dates: 1 August 2017 – 1 July 2023 (Minnesota record). Status: finished.
- Objectives: Physics-based, empiricism-free prediction of cavitation in turbulent flows — high-fidelity simulation of bubble interactions and cavitation inception, building databases from which reduced models can be derived, toward more efficient and quieter marine propulsion.
- Why it matters: The main recent US effort to replace empirical cavitation closures with resolved physics; its publications (e.g. LES of cavitation inception in shear flow, 2022) and any released data are a benchmark lineage for ventilation CFD validation. Defence-funded: treat as literature intelligence, with eligibility for any follow-on work not stated.
- Eligibility/deadline: closed award, not an open call. Recommended next action: mine project publications for inception-prediction methods transferable to ventilation triggers.

### 3. Cavitation control using mesoscale surface structuring in marine engineering and hydraulic systems — University of Duisburg-Essen
- **Relevance:** Tier 2
- Organization/location: University of Duisburg-Essen, Germany (Institute of Mechanics / ship technology). Researcher: Ebrahim Kadivar; supervisor: Bettar el Moctar.
- Official source URL: https://www.uni-due.de/inam/prj_cmp_en.php
- Funding agency/programme: not stated on the project page retrieved. Amount: not stated. Dates: not stated. Status: listed among current cavitation/multiphase projects on the institute page; a related dissertation record is held by TIB Hannover.
- Objectives: Passive cavitation control by mesoscale (≤1 mm) regular/irregular wall structuring — scalloped and sawtooth riblets, finned and roughness structures — tested on benchmark hydrofoils and scaled propeller/hydrofoil prototypes in cavitation tunnels with high-resolution two-phase diagnostics. Reported results: structures were efficient in suppressing/mitigating cavitation, cavitation-induced vibration forces on cylinders and hydrofoils were significantly reduced, and the large-scale cloud cavity on the hydrofoil changed to a small-scale cavity with modified dynamics.
- Why it matters: Experimental counterpart to the groove CFD in entry A6, with measured vibration-force reduction — but again for vapour cavitation; whether structuring helps or harms a surface-piercing foil exposed to air ingress is an open, testable question.
- Eligibility/deadline: not stated; no open opportunity identified. Recommended next action: retrieve the TIB dissertation record for structure geometries and force data.
</content>
</atem:invoke>
</atem:function_calls>