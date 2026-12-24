# Report 2 — Research Intelligence — 16 December 2026

## A. Literature

### 1. Experimental investigation of ventilated partial cavitation — Qin, Wu, Wu & Hong (2019) — Relevance: Tier 1
- **Source:** *International Journal of Multiphase Flow* 113, 153–164. DOI: 10.1016/j.ijmultiphaseflow.2019.01.007 — https://experts.umn.edu/en/publications/experimental-investigation-of-ventilated-partial-cavitation/
- **Verified findings:** In the Saint Anthony Falls Laboratory high-speed water tunnel, ventilated partial cavitation behind a backward-facing cavitator falls into four regimes — foamy cavity, transition cavity, open cavity and two-branch cavity — mapped over Froude number and ventilation coefficient, with foamy and two-branch cavities occupying most of the map. With increasing ventilation at fixed Froude number, cavity length grows linearly in the open-cavity regime but stays unchanged in the two-branch regime; maximum open-cavity length is about seven cavitator heights.
- **Relevance:** This is the regime-map companion to yesterday's internal-flow paper (Yoon et al. 2020). Together they give a closure/regime taxonomy in Froude–ventilation space that parallels, but is not identical to, the Delft nose/tail/base trigger map for surface-piercing foils — useful for framing how cavity regime, not just inception, should be classified.
- **Gap/idea (interpretation):** No equivalent four-regime map exists for a naturally ventilated surface-piercing foil where the gas supply is the atmosphere through the free-surface seal rather than a controlled injection rate; the ventilation coefficient there is an output, not an input.

### 2. On the internal flow of a ventilated supercavity — Wu, Liu, Shao & Hong (2019) — Relevance: Tier 1
- **Source:** *Journal of Fluid Mechanics* 862, 1135–1165. DOI: 10.1017/jfm.2018.1006 — https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/on-the-internal-flow-of-a-ventilated-supercavity/D9678D88D84447A1BE79255A8C6F4C7E
- **Verified findings:** Fog visualisation and PIV inside a ventilated supercavity revealed three regions: a ventilation-influence region near the cavitator, an extended internal boundary layer along the liquid–gas interface, and a large central reverse-flow region. Twin-vortex closure gives a thinner internal boundary layer and stronger reverse flow than re-entrant-jet closure. Two gas-leakage mechanisms (toroidal-vortex shedding and entrainment into the twin-vortex tubes) explain why supercavity length grows with ventilation under re-entrant-jet closure but not under twin-vortex closure.
- **Relevance:** Provides the gas mass-balance mechanism behind cavity-length saturation — directly relevant to washout/stability arguments where a ventilated cavity on a foil either persists or collapses depending on leakage at closure versus supply at the surface.
- **Gap/idea (interpretation):** Applying this leakage-balance framing to a surface-piercing foil, with supply through the pierced surface and leakage at the cavity tail, could yield a washout criterion distinct from inception criteria.

### 3. On the unsteady behaviour of cavity flow over a two-dimensional wall-mounted fence — Barbaca, Pearce, Ganesh, Ceccio & Brandner (2019) — Relevance: Tier 1
- **Source:** *Journal of Fluid Mechanics* 874, 483–525. DOI: 10.1017/jfm.2019.455
- **Verified findings:** High-speed imaging, X-ray densitometry and dynamic surface-pressure measurement in two facilities showed both ventilated and natural cavities over a 2-D fence have re-entrant-jet closure without large-scale oscillations, but with irregular small-scale shedding at closure. The size and number of shed wake structures increased with free-stream velocity for the ventilated case while remaining nominally constant for natural cavitation, attributed to condensation of vapour structures.
- **Relevance:** The fence is the canonical model for base-ventilated hydrofoils and interceptors; the ventilated-versus-natural contrast isolates what the non-condensable gas phase itself does to closure unsteadiness — a distinction often blurred when ventilation and cavitation co-exist on a foil.
- **Gap/idea (interpretation):** Whether a surface-piercing foil's ventilated cavity shows the same velocity-dependent shedding growth, and how that feeds unsteady lift, is not established.

### 4. Propulsion of a flexible foil in a wavy flow: resonance, antiresonance and destructive self-interference — Rehman & Floryan (2025) — Relevance: Tier 2
- **Source:** *Journal of Fluid Mechanics* 1023, A11. DOI: 10.1017/jfm.2025.10825; arXiv:2505.15723 — https://arxiv.org/abs/2505.15723v2
- **Verified findings:** A linear inviscid model of an elastically mounted, passively pitching foil heaving in a travelling-wave disturbance shows, beyond the known resonance, an antiresonant response at non-dimensional phase velocities near unity where non-circulatory forces oppose circulatory forces. The wavy flow destructively interferes with itself, making the foil act as a low-pass filter; waviness always improved thrust and efficiency when its frequency differed from the heaving frequency.
- **Relevance:** A clean theoretical complement to the irregular-motion simulations reported yesterday: wave disturbance is not purely a penalty for flapping foils, and phase velocity near unity is a specific condition to avoid or exploit.
- **Gap/idea (interpretation):** The model has no free surface; combining wavy inflow, flexibility and shallow submergence (where ventilation risk appears) remains open.

### 5. A predictive framework for energy harvesting based on four canonical modes of vortex–foil interaction — Ren, Wang, Young & Tian (2026) — Relevance: Tier 2
- **Source:** *Journal of Fluid Mechanics* 1034 (May 2026). DOI: 10.1017/jfm.2026.11519 — https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/predictive-framework-for-energy-harvesting-based-on-four-canonical-modes-of-vortexfoil-interaction/86B8693C8A2C904E3C288066EC77A481
- **Verified findings:** For two tandem/staggered flapping foils, four canonical vortex–foil interaction modes are classified by vortex rotation and interaction position relative to the leading-edge vortex. The most effective mode — a counter-rotating vortex on the pressure side strengthening the leading-edge vortex, with merging near stroke reversal — gives maximum efficiency; two destructive modes are identified. Reynolds number had only a slight effect compared with kinematics.
- **Relevance:** John Young (Michigan) is a co-author, linking the surface-piercing ventilation cluster to tandem flapping-foil energy harvesting; the mode taxonomy is citable for any multi-foil or foil–wake interaction discussion.
- **Gap/idea (interpretation):** Interaction modes when the trailing foil is shallow enough for its leading-edge vortex to interact with the free surface are outside this framework.

### 6. CFD Simulations of Basic Stepped-Hull Configurations in Planing Regime Using Star-CCM+ Software — Matveev (2025) — Relevance: Tier 2
- **Source:** *Journal of Marine Science and Engineering* 13, 1217. DOI: 10.3390/jmse13071217 — https://www.mdpi.com/2077-1312/13/7/1217
- **Verified findings:** Star-CCM+ simulations of one- and two-step prismatic planing hulls gave reasonable agreement with experiments but underestimated drag and overpredicted air-ventilated zones. Increasing step forward sweep, using multi-step configurations and shallow-water operation further reduced wetted area and raised lift-to-drag ratio.
- **Relevance:** A neighbouring-discipline cautionary result for your CFD: standard VOF setups systematically overpredict ventilated area ("numerical ventilation") in naturally ventilated planing flows — the same bias to watch for in surface-piercing foil simulations near inception.
- **Gap/idea (interpretation):** Quantifying numerical-ventilation bias as a function of mesh/interface-compression settings for a foil geometry would be a publishable verification study in its own right.

## B. Research groups and collaborations

### 1. FLOW Laboratory, University of California, Berkeley — Simo Mäkiharju — Relevance: Tier 1
- **Activity:** Multiphase Flow and Nondestructive Testing Lab working on high-Reynolds-number single- and multiphase flows, air-layer/partial-cavity drag reduction, cavitation damage/noise mitigation, and high-speed X-ray measurement techniques (http://birc.berkeley.edu). Mäkiharju's earlier Michigan work established air-entrainment scaling from ventilated partial cavities across a 14:1 scale range and Reynolds numbers up to 80 million in the Navy Large Cavitation Channel.
- **Why it matters:** The scaling authority for ventilated cavities — Froude scaling matched cavity shape but required air flux varied by an order of magnitude with Reynolds number. That result bears directly on extrapolating model-scale ventilation behaviour, and Berkeley is a plausible collaboration/postdoc target.

### 2. Computational Flow Physics and Modeling Lab, University of Wisconsin–Madison — Jennifer Franck — Relevance: Tier 2
- **Activity:** CFD of unsteady/turbulent flows, oscillating-foil marine energy harvesting, leading-edge-vortex formation and wake–foil interactions in foil arrays, including reinforcement-learning approaches to cooperative foils (https://engineering.wisc.edu/directory/profile/jennifer-franck/). Franck was promoted to associate professor with tenure; current funding includes NSF CAREER, AFOSR, DOE and ARPA-E.
- **Why it matters:** The leading US computational group on oscillating-foil arrays and wake–foil interaction modelling; their wake-phase/LEV models complement the Mittal group covered yesterday.

### 3. Department of Mechanical and Aerospace Engineering, University of Houston — Daniel Floryan — Relevance: Tier 2
- **Activity:** Theoretical fluid mechanics of flexible/flapping foils, resonance and distributed flexibility in inertial swimmers; joined Houston in 2021 after a Wisconsin–Madison postdoc and Princeton PhD (2019). Public contact on the 2025 paper: dfloryan@uh.edu.
- **Why it matters:** A theory-first counterpoint to the CFD/experimental flapping-foil groups already covered; his resonance/antiresonance framing (item A4) is the kind of reduced-order result that strengthens a thesis discussion.

## C. Funded projects

### 1. NSF CAREER Award — oscillating-foil marine energy, Jennifer Franck (University of Wisconsin–Madison) — Relevance: Tier 2
- **Agency/status:** National Science Foundation CAREER award announced April 2024 (https://engineering.wisc.edu/news/with-nsf-career-award-jennifer-franck-aims-to-advance-renewable-marine-energy/). Award number, amount and end date were not verified from the sources retrieved.
- **Objectives:** Unsteady flow physics of multiple closely spaced oscillating foils cooperating constructively as hydrokinetic turbines for rivers/tidal channels, including machine-learning approaches to synergistic cooperation.
- **Relevance:** Signals sustained NSF support for flapping/oscillating-foil fundamentals in an energy-harvesting framing — a funding-direction data point for positioning flapping-foil work.

### 2. Mitigation of Vortex–foil Interactions through Passive Shape Control — DoD DEPSCoR, Franck (UW–Madison) with Breuer (Brown) — Relevance: Tier 2
- **Agency/amount:** US Department of Defense, Defense Established Program to Stimulate Competitive Research (DEPSCoR); $600,000 over three years (https://engineering.wisc.edu/blog/depscor-award-for-jennifer-franck/). A federal-award aggregator lists grant FA95502310486 running July 2023–June 2026, so on that duration it may recently have concluded; current status not verified against an official source.
- **Objectives:** Whether passive shape control (flexibility) mitigates undesirable vortex–foil interactions, via Franck's computation and Kenny Breuer's experiments at Brown.
- **Relevance:** Connects passive flexibility, vortex gusts and foil response — adjacent to hydroelastic surface-piercing foil work, and maps another DoD-funded foil cluster.

### 3. Jet Impingement on Complex Surfaces — NSF 2514794, Simo Mäkiharju (UC Berkeley) — Relevance: Tier 3
- **Agency/amount:** National Science Foundation award 2514794; an award aggregator lists $446,443 to UC Berkeley with Mäkiharju as PI (https://ops.opengrants.io/grants/jet-impingement-on-complex-surfaces). Amount, dates and status were not verified against NSF Award Search in this run, and the aggregator labels it a past award.
- **Objectives:** Universal dependencies for liquid-jet impingement on well-characterised textured/engineered surfaces — boundary-layer growth, wetting and dewetting.
- **Relevance:** Only indirectly relevant (wetting/contact-line physics on engineered surfaces), but it shows the current funding line of the Berkeley FLOW Lab in item B1; contact-line behaviour is part of ventilation inception at a pierced surface.

*No deadlines fall within the next 7 days for this report.*
