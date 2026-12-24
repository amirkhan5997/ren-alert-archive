# Report 2 — Research Intelligence — 17 December 2026

## A. Literature

### 1. An Experimental Hydrodynamic Investigation of the Inception of Vortex Ventilation — Ramsen, J. A. (1957) — Relevance: Tier 1
- **Source:** NACA Technical Note 3903, 1 April 1957. NASA Technical Reports Server record: https://ntrs.nasa.gov/citations/19930084786
- **Verified findings:** Tests on modified-flat-plate rectangular lifting surfaces of aspect ratio 0.25, differing in scale and thickness ratio. Two types of bubble-formation processes are described. Inception speeds were correlated by Froude number in the high angle-of-attack range, and by expressing speed as a function of thickness ratio in the low angle-of-attack range.
- **Relevance:** This is the long-sought primary source for tip-vortex ventilation, cited by the 2026 TU Delft study as a trigger mechanism that did *not* emerge in their semi-ogive / NACA 0010-34 tests. The split correlation — Froude-scaled at high incidence, thickness-ratio-controlled at low incidence — is a concrete, testable claim about which parameter governs vortex-ventilation inception in each regime.
- **Gap / idea (interpretation):** Modern TVIV work (Zhi et al. 2023; Xiao et al. 2025, both previously reported) rarely benchmarks against Ramsen's inception-speed correlations. Re-plotting Ramsen's boundary against sweep-angle TVIV maps would show whether sweep simply shifts his thickness-ratio branch. The full PDF is public via NTRS.

### 2. Air-drawing and Flow Separation Characteristics of a Shallowly Submerged Hydrofoil Section — Nishiyama, T. (1960) — Relevance: Tier 1
- **Source:** Journal of the Society of Naval Architects of Japan, 1960, issue 106, pp. a9–a17. DOI: 10.2534/jjasnaoe1952.1960.a9 — https://www.jstage.jst.go.jp/article/jjasnaoe1952/1960/106/1960_106_a9/_article/-char/en
- **Verified findings:** NACA 4112 and a 12%-thick ogival section held stationary in an open flume; air-drawing inception, flow separation and cavity form observed, with pressure distributions measured over submergence, speed and angle of attack. The paper derives necessary and sufficient conditions for air-drawing-induced separation, discusses surface tension and stall, quantifies effects on pressure distribution, lift and drag, and proposes a criterion for the occurrence of flow separation with a worked example.
- **Relevance:** A shallow-submergence, two-dimensional complement to the three-dimensional surface-piercing literature: it isolates the section-level air-drawing mechanism from tip and free-surface-piercing effects, and its separation criterion predates the nose/tail/base trigger taxonomy by six decades.
- **Gap / idea (interpretation):** Worth checking whether Nishiyama's criterion predicts the nose-ventilation inception angles in the 2026 Delft dataset for the comparable ogival section, or whether three-dimensional relief invalidates it.

### 3. Impact of CFD simulation parameters in prediction of ventilated flow on a surface-piercing hydrofoil — Andrun, M., Blagojević, B., Bašić, J. & Klarin, B. (2021) — Relevance: Tier 1
- **Source:** Ship Technology Research, 68, 1–13 (journal version of the group's 2016 SORTA conference work on a small autonomous surface vehicle's centreboard foil; abstract via author profile: https://independent.academia.edu/MAndrun). DOI not verified in sources retrieved.
- **Verified findings:** RANS finite-volume solver with volume-of-fluid free-surface capturing; momentum, gradient and interface-capturing schemes, turbulence intensity, acceleration and time-stepping scenarios tested over 10 Froude numbers and 2 angles of attack. Simulations are consistent and comparable with experimental data only if a proper free-surface capturing scheme and very low Courant numbers are used.
- **Relevance:** Directly practical for any CFD ventilation work: it quantifies how numerical choices, not just physics modelling, decide whether a ventilated cavity appears, grows correctly, or is numerically suppressed. Cited by the 2026 Delft paper among RANS studies that reproduced Harwood et al. (2016).
- **Gap / idea (interpretation):** The study varies numerics at fixed geometry; a useful extension is whether the same Courant/interface requirements hold in the bistable regime, where Charlou & Wackers showed the path to steady state matters.

### 4. An Investigation into the Design of Surface Piercing Super Cavitating Hydrofoils — Dutton, T. (2017) — Relevance: Tier 1
- **Source:** IHS Mandles Prize submission, MIT Department of Mechanical Engineering, supervised by Stefano Brizzolara. Open PDF: https://foils.org/wp-content/uploads/2017/10/IHS-Dutton-Corrected.pdf
- **Verified findings:** Three-dimensional multiphase RANSE simulations of surface-piercing super-cavitating hydrofoils over cavitation numbers σ = 0.05 to 2.37, mapping the relative formation of ventilation and cavitation regions and their dependence on cavitation number, angle of attack and distance from the free surface; the relative size and location of the two regions significantly affect lift and drag. The work originated in an ONR grant to design a "Vee" surface-piercing foil stabilising a stepped planing hull at well over 50 knots (see Section C).
- **Relevance:** Bridges ventilation and supercavitation in one design framework at very low σ — the regime where a ventilated cavity and a vapour cavity compete for the same suction side, complementing Brizzolara's 2019 coupling study (previously reported).
- **Gap / idea (interpretation):** The σ-sweep framing invites a regime map in (σ, submergence) space showing where ventilation displaces cavitation entirely; that boundary is still usually reported case-by-case rather than as a map.

### 5. On the scaling of air entrainment from a ventilated partial cavity — Mäkiharju, S. A. et al. (2013) — Relevance: Tier 2
- **Source:** Journal of Fluid Mechanics, 732, 47–76. DOI: 10.1017/jfm.2013.387
- **Verified findings:** Nominally two-dimensional ventilated partial cavity examined over wide size and speed ranges in two geometrically similar experiments at 14:1 length-scale ratio, compared with a semi-analytical model. Froude scaling suffices to match basic cavity shapes, but the air flux required to maintain a stable cavity does not scale with Froude number alone: cavity-closure dynamics change with Reynolds number, and required air flux differed by over an order of magnitude between the lowest and highest Reynolds-number flows, approaching Reynolds independence only at sufficiently high Reynolds number. Weber-number effects mattered only at the lowest speeds and smaller scale. Modest inflow unsteadiness significantly increased required air flux, with excess flux nominally proportional to perturbation amplitude.
- **Relevance:** The clearest experimental demonstration that cavity *shape* and cavity *gas budget* scale differently — directly relevant when extrapolating model-scale ventilated-cavity behaviour (including washout and elimination) to full scale, and when interpreting why CFD at model Reynolds number may misjudge cavity persistence.
- **Gap / idea (interpretation):** Natural ventilation has no imposed air flux, so the analogue of "required flux" is the entrainment rate at closure; whether natural-ventilation washout boundaries show the same Reynolds-number drift is an open, measurable question.

### 6. On the scaling of air layer drag reduction — Elbing, B. R., Mäkiharju, S., Wiggins, A., Perlin, M., Dowling, D. R. & Ceccio, S. L. (2013) — Relevance: Tier 2
- **Source:** Journal of Fluid Mechanics, 717, 484–513. DOI: 10.1017/jfm.2012.588 (as listed on the author's Oklahoma State page: https://ceat.okstate.edu/mae/faculty-staff/faculty-bios/brian-elbing)
- **Verified findings:** Air injection behind a 13 mm backward-facing step on a 12.9 m flat plate at 6.3 m/s, downstream Reynolds numbers above 80 million, with vortex-generator perturbations upstream. Air-layer drag reduction is sensitive to upstream disturbances, but a clean separation line reduces that sensitivity. A critical-air-flux scaling derived from balancing shear-induced lift and buoyancy on a single bubble collapses results across studies and configurations. The air layer had average void fraction ≈0.75 and velocity ≈0.2 of free-stream speed; transitional regime behaviour is intermittent layer generation and fragmentation, with drag reduction set by the fraction of time a layer is present.
- **Relevance:** Adjacent rather than core — a wall-bounded air layer, not a foil cavity — but the critical-flux balance and the intermittency picture are useful analogues for ventilated-cavity stability margins, and the disturbance-sensitivity result parallels wave effects on ventilation inception.
- **Gap / idea (interpretation):** The lift-versus-buoyancy bubble balance could be adapted to estimate when a ventilated cavity's closure can retain gas against the oncoming flow — a candidate scaling for washout that the foil literature currently treats empirically.

## B. Research groups and collaborations

### 1. FESB, University of Split (Croatia) — Martina Andrun, Branko Blagojević, Josip Bašić — Relevance: Tier 2
- **Activity:** CFD prediction of ventilated flow on surface-piercing hydrofoils, including spontaneous inception on a small autonomous unmanned surface vehicle's centreboard foil (30° dihedral, fence variants, panel method plus VOF), and systematic numerical-parameter sensitivity (Section A.3).
- **Capabilities:** RANS/VOF multiphase CFD; small-craft hydrofoil design context. Experimental facilities and current funding were not verified in sources retrieved.
- **Why it matters:** A European group working specifically on the numerics of ventilation inception — a useful methodological counterpoint to the Delft experimental programme and a potential collaborator on CFD validation benchmarks. Public contact details were not verified from an official page in this run, so none are listed.

### 2. University of Southampton — Melike Kurt, Gabriel Weymouth and colleagues — Relevance: Tier 2
- **Activity:** Bio-inspired flapping-foil propulsion and control: efficient manoeuvres for vortex–foil interactions (model-based prediction and control of coordinated multiple flapping foils, sensing plus machine learning), passive propulsion in vortex wakes (tandem foils leveraging wakes), ray-inspired sensing and morphing, and high-Reynolds-number oscillatory-foil performance combining Boldrewood Towing Tank and recirculating water tunnel data.
- **Facilities:** Maritime Robotics Lab and Experimental Fluids Lab (Highfield and Boldrewood Innovation campuses), Boldrewood Towing Tank, recirculating water tunnel/flume; in-house distributed-actuation flapping rigs. (Distinct from the Wolfson Unit, previously reported.)
- **Source:** https://www.southampton.ac.uk/study/postgraduate-research/projects/efficient-manoeuvres-for-vortex-foil-interactions and linked project pages.
- **Why it matters:** The vortex–foil interaction and gust-robustness framing transfers directly to flapping foils near a free surface, where the "upstream disturbance" is the surface itself; their sensing/prediction approach is a model for ventilation-aware control.

### 3. Oklahoma State University, School of Mechanical and Aerospace Engineering — Brian R. Elbing — Relevance: Tier 2
- **Activity:** High-Reynolds-number multiphase flow and flow control with emphasis on ship drag reduction (air-layer and bubble drag reduction, polymer drag reduction), plus flow-induced noise and atmospheric turbulence. Tom J. Cunningham Chair and Professor (2024–present); Moore Foundation Experimental Physics Investigator (2022–present).
- **Track record:** Co-author of the 2008 abrupt-transition-to-air-layer paper and the 2013 scaling papers (Section A.5–A.6), based on US Navy Large Cavitation Channel experiments at Reynolds numbers to 220 million.
- **Source / public contact:** https://ceat.okstate.edu/mae/faculty-staff/faculty-bios/brian-elbing (email listed there: elbing@okstate.edu).
- **Why it matters:** One of the few groups with genuine large-scale, high-Reynolds-number gas–liquid layer data; valuable perspective on scaling ventilated cavities beyond towing-tank Reynolds numbers.

## C. Funded projects

### 1. Bio-inspired uncrewed underwater vehicle and propulsion PhD cohort programme — DSTL / NavyX (UK) — Relevance: Tier 2
- **Agency/programme:** Defence Science and Technology Laboratory with NavyX, the Royal Navy's accelerator; PhD packages offered to UK academic institutions, details via the Dstl R-Cloud marketplace.
- **Scope:** Novel modes of underwater propulsion and platform design taking cues from nature. The University of Southampton received 3 PhD studentships in bio-inspired underwater propulsion under this programme (passive propulsion in vortex wakes; ray-inspired sensing and morphing; cohort reporting to DSTL), as part of a UK-wide cohort.
- **Amount / dates:** Award amounts and exact programme dates not verified in sources retrieved; Southampton project pages indicate studentships advertised for 2024/25 entry, so the cohort is recently launched or still active. Status beyond that is unverified.
- **Sources:** https://www.gov.uk/government/news/inspired-by-nature-chance-to-collaborate-on-underwater-technology ; https://www.southampton.ac.uk/study/postgraduate-research/projects/passive-propulsion-in-vortex-wakes
- **Relevance:** Signals sustained UK defence funding for flapping/vortex-foil propulsion science — the community and facilities in Section B.2 exist because of it.

### 2. "Vee" surface-piercing hydrofoil for a stepped planing hull — ONR Grant N00014-13-1-0332 — Relevance: Tier 1
- **Agency:** US Office of Naval Research. Grant number as cited in Dutton (2017), Section A.4.
- **Objectives:** Optimise and design a Vee-shaped surface-piercing hydrofoil to stabilise a stepped planing hull, providing approximately 10% of vessel weight in lift at design speeds well in excess of 50 knots, necessitating super-cavitation on the foil; supervised by Stefano Brizzolara at MIT.
- **Amount / dates / status:** Not verified in sources retrieved; the work was reported in 2017, so the award is historical rather than active. No amount is stated here because none was verified.
- **Source:** https://foils.org/wp-content/uploads/2017/10/IHS-Dutton-Corrected.pdf
- **Relevance:** A concrete example of ONR funding the ventilation–supercavitation design problem as an applied stabilisation device, and the funding origin of the Dutton σ-sweep results.

### 3. Two-Phase URANS/DES Simulations of Large Scale / High-Reynolds-Number Air Layer Drag Reduction — ONR Grant N00014-08-1-0620 — Relevance: Tier 2
- **Agency:** US Office of Naval Research (administered by Dr Patrick Purtell, per the acknowledgement retrieved).
- **Objectives:** URANS simulation of air-layer formation in a high-Reynolds-number flat-plate turbulent boundary layer (Re = 7.37×10⁷ in the reported study, University of Iowa group), using the Elbing et al. Large Cavitation Channel data for validation.
- **Amount / dates / status:** Not verified in sources retrieved; reported in a 2010 AIAA paper, so historical.
- **Source:** https://user.engineering.uiowa.edu/~yng/papers/AIAA-2010-4276.pdf
- **Relevance:** Shows ONR's parallel investment in *simulating* gas layers at full-scale Reynolds number — the CFD counterpart to the experimental scaling laws in Section A.5–A.6, and a reminder that air-layer/ventilated-cavity CFD validation at high Re has an established funding lineage.

---
*Search rotation today: historical inception sources (Ramsen, Nishiyama), CFD-parameter sensitivity (Andrun), supercavitating surface-piercing design (Dutton), and air-entrainment/air-layer scaling (Mäkiharju, Elbing), with groups and projects followed from those citation and funding trails. Verified findings are stated as such; interpretations are labelled.*
