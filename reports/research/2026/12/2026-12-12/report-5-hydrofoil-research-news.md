# Report 5 — Hydrofoil Research News — 12 December 2026

No new ventilation-specific paper or announcement dated 11–12 December 2026 was found. Today's four items are previously unreported developments from late November–early December 2026, ordered by relevance tier.


## 1. America's Cup teams now instrument foils specifically to watch ventilation and cavitation
- **Relevance tier:** High
- **Date:** November 2026 (America's Cup feature; recon observations October 2026)
- **Organisations:** Louis Vuitton 38th America's Cup; Emirates Team New Zealand, Luna Rossa, La Roche-Posay Racing Team
- **Summary:** AC75 teams are fitting foil-arm cameras that can reveal flap movement, vibration, twisting, ventilation and, in suitable conditions, cavitation, alongside fibre-optic strain sensing, Pitot tubes on foil bulbs, ride-height sensors and IMUs. Emirates Team New Zealand runs a camera and telltales at the port foil T-junction and a dual-sensor setup (T-section plus tip) to starboard; Luna Rossa has GoPros mid-span pointing at the bulb; La Roche-Posay uses bulb-shaped leading-edge cameras and painted deflection marks. Class rules restrict how sensor data may feed control systems, so most gains come from post-sailing correlation against simulation.
- **Significance:** The highest-budget foiling programme in sailing treats ventilation/cavitation observation as a first-class measurement problem, with T-junction flow a specific focus.
- **Relevance to your doctoral research:** Methodologically relevant: camera/telltale placement at the strut–foil T-junction mirrors where ventilation inception is expected, and their sensor-vs-simulation workflow is a model for validating inception predictions (interpretation).
- **Potential implications / questions:** Will any recon-visible ventilation events be published with conditions, giving rare full-scale inception data points?
- **Source:** https://www.americascup.com/news/4444_INSIDE-THE-AC75-HOW-SENSORS-ARE-TRANSFORMING-THE-AC75-INVISIBLY
- **Source type:** announcement / technical feature

## 2. Porous trailing edge delays stall and suppresses separation on a NACA0018 hydrofoil
- **Relevance tier:** General
- **Date:** 9 December 2026, *Physics of Fluids* 38, 125136
- **Authors / organisations:** Yu Sun, Jiangtao Cui, Xiangxi Bu, Yuting Mao and Huan Ping (Shanghai Maritime University)
- **Summary:** Three-dimensional unsteady LES (Smagorinsky–Lilly, Re = 5.9×10⁵, 0–12°) of a symmetric NACA0018 with the last 20% of chord replaced by metal-foam porous material. At 0° peak wake vorticity fell by up to 53.84% and the dominant suction-surface pressure spectral peak by 72–80% (still 29–30% at 12°). At 9° the separation point moved from X/C = 0.31 to 0.55 with a sharply smaller separation region; near 12° stall was significantly delayed. The trade-off is lower lift-to-drag at low-to-medium angles for a wider stable range near stall.
- **Significance:** A passive, no-power stall-margin treatment quantified across wake, boundary layer and loads — relevant where foils must tolerate excursions toward stall without active control.
- **Relevance to your doctoral research:** Adjacent rather than direct (fully submerged, no free surface), but separation state on the suction side is a precursor condition for ventilation inception; a porous section that postpones separation could plausibly shift inception boundaries (interpretation).
- **Potential implications / questions:** Would porosity vent or ingest air differently once the foil pierces the surface, and does it help or hinder cavity washout?
- **Source:** https://pubs.aip.org/aip/pof/article/38/12/125136/3410063/Numerical-investigation-of-stall-delay-and
- **Source type:** peer-reviewed

## 3. A one-constant universal law for flapping-foil thrust, from 1,776 data points
- **Relevance tier:** General
- **Date:** submitted 5 December 2026 (arXiv:2612.09171)
- **Authors / organisations:** Khemraj Shukla and George Em Karniadakis
- **Summary:** Symbolic regression proposes law ingredients, a quantum-inspired evolutionary algorithm selects terms under cross-laboratory scoring and physical constraints, and QUBO fixes constants exactly. Using 1,776 mean-thrust values from eleven studies (Re = 500–4×10⁴), starting from Garrick's potential-flow thrust, the most robust one-constant law is C_T = s·C_T^G − C_D0 − 2⟨sin²θ⟩ with s = 0.75, holding on three blind datasets. Nektar++ 2D Navier–Stokes checks give s = 0.72 ± 0.03 (R² rising 0.81 → 0.91 → 0.975 as terms are added); s grows with Re (0.44 at Re = 500 to 0.83 at 32,000), and 3D runs at Re = 32,000 differ from 2D by <0.4% for spans of one and four chords.
- **Significance:** A compact, physically constrained thrust scaling that survives blind cross-laboratory data is exactly what flapping-foil design and comparison studies usually lack.
- **Relevance to your doctoral research:** Directly relevant to your flapping-foil work as a baseline/check for thrust predictions and for framing how free-surface or ventilation effects would appear as departures from the law (interpretation).
- **Potential implications / questions:** How does s degrade as submergence decreases toward the free surface, and can a ventilation-loss term be identified in the same framework?
- **Source:** https://arxiv.org/abs/2612.09171
- **Source type:** preprint

## 4. Canada funds a two-metre, 25-knot hydrofoiling micro-USV
- **Relevance tier:** General
- **Date:** 1 December 2026
- **Organisations:** Canada's Ocean Supercluster; ENVGO (Kitchener, Ontario) with Pegasus Aeronautics and Mostar Labs
- **Summary:** A $2.1 million project (Ocean Supercluster investing $864,751, balance from partners) to develop and demonstrate a two-metre, single-person-launchable hydrofoiling uncrewed surface vehicle reaching 25 knots, in electric and hybrid-electric versions for defence, maritime security, environmental monitoring and offshore work. Operational demonstrations with maritime, port and defence stakeholders are planned; the project is expected to support four new commercial products.
- **Significance:** Hydrofoiling is being pushed down to man-portable autonomous craft, where foilborne efficiency buys sprint speed and range that small displacement USVs cannot reach (speed figure is a project target/claim, not yet demonstrated in the announcement).
- **Relevance to your doctoral research:** Contextual: small, fast, lightly loaded foils operate at Froude/Reynolds regimes where ventilation and free-surface effects are proportionally larger, a useful applied counterpoint to large ferry foils (interpretation).
- **Potential implications / questions:** What sea state can a 2 m foiling USV actually sustain foilborne, and how is ride-height controlled autonomously in chop?
- **Source:** https://covesolutions.com/news/canadas-ocean-supercluster-announces-project-to-advance-canadian-built-micro-usvs-and-maritime-autonomy/
- **Source type:** announcement
