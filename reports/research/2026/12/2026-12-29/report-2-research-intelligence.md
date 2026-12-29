# Report 2 — Research Intelligence — 2026-12-29

No new December 2026 surface-piercing ventilation journal paper was found beyond the TU Delft and SJTU work already reported. Today's value is a Stevens Davidson Laboratory historical report on variable-sweep ventilation, the Grenoble re-entrant-jet canon that underpins washout physics, and base-ventilation interaction CFD.

## A. Literature

### 1. Tests of a Variable Sweep Hydrofoil with Cavitation and Ventilation
- Authors / year: John A. Mercier, January 1969. Davidson Laboratory (Stevens Institute of Technology) Letter Report 1332, DL Project 3374/310, for Department of the Navy, Contract N600(19)62108 Task Order 10 (contract number as OCR-read in source; verify before citing).
- Source: https://foils.org/wp-content/uploads/2017/11/0157-Tests-of-a-Variable-Sweep-Foil-with-Cavitation.pdf
- **Relevance:** Tier 1
- Verified findings: Tapered-planform subcavitating foil on a base-ventilated strut, rotated to vary sweep, tested in Davidson Laboratory variable-pressure circulating water channel at reduced ambient pressure. Lift/drag measured vs angle of attack, sweep, submergence depth and cavitation index, steady and with continuously varying sweep/attack. At 1-inch submergence in the low-aspect-ratio attitude, a discontinuous lift change at 11.5° attack was associated with sudden ventilation — bursting connection of wing-tip vortices with the atmosphere over the free surface; below that angle the tip vortices were not connected to the surface. Lift-curve slope about 0.020/deg in all three tests vs 0.017/deg theory for deeply submerged AR 1.
- Why it matters: A home-institution (Stevens) historical dataset directly on tip-vortex-to-surface connection as a discrete inception event, with sweep as a control variable — sweep modulation is still an active lever (Xiao et al. 2025, reported earlier).
- Gap / interpretation (labelled): Whether continuously varying sweep delays inception vs steady sweep at same instantaneous geometry is extractable from the report figures and would be a clean hysteresis test; not verified from abstract alone.

### 2. The cavitation instability induced by the development of a re-entrant jet
- Authors / year: M. Callenaere, J.-P. Franc, J.-M. Michel and M. Riondet, 2001, Journal of Fluid Mechanics 444, 223–255 (some citations give 223–256).
- Source: DOI 10.1017/S0022112001005420 (as cited in ASME reference list retrieved today)
- **Relevance:** Tier 2
- Verified findings (via citing sources retrieved today): Systematically varying the adverse pressure gradient showed a pressure gradient at cavity closure is necessary for the instability — transition from stable sheet cavity to periodic cloud cavitation. Re-entrant jet thickness measured at 15–35% of cavity thickness (Michel 1978; Callenaere et al. 2001). Re-entrant flow speed often below free-stream, shifting cavity-length Strouhal scaling from ~1/3 toward ~1/4.
- Why it matters: Washout of a ventilated cavity is attributed to upstream re-entrant jet flow (Harwood et al. 2016, reported earlier); Callenaere gives the closure pressure-gradient condition and jet-thickness ratio to check in CFD when a simulated cavity will not wash out.
- Recommended next action: Use jet-thickness/cavity-thickness ratio as a diagnostic in any washout simulation.

### 3. Fundamentals of Cavitation (ventilated supercavities chapter)
- Authors / year: Jean-Pierre Franc and Jean-Marie Michel, Kluwer 2004 / Springer 2005–2006, Fluid Mechanics and Its Applications Vol. 76. Print ISBN 1-4020-2232-8.
- Source: https://link.springer.com/content/pdf/bfm:978-1-4020-2233-3/1.pdf
- **Relevance:** Tier 2
- Verified findings: Chapter 9 is devoted to ventilated supercavities (9.1 two-dimensional ventilated cavities); chapter 7 treats partial sheet/cloud cavitation, re-entrant jets and instabilities; chapters 10–11 vortex and shear cavitation. Book distils ~40 years of Grenoble cavitation research, historically supported notably by the French Navy. Base-ventilated hydrofoils are classed in citing literature with Lang & Daybell 1961, Huang 1965, Verron & Michel 1984 and Franc & Michel 2004 as the canonical lineage: wedge profile, air injected through thick trailing edge, cavity detaching from trailing-edge discontinuities.
- Why it matters: The standard reference framing for distinguishing natural ventilation, base ventilation and ventilated supercavitation in a thesis literature review.
- Gap: Verron & Michel 1984 full text still not retrieved; remains a next lead.

### 4. Interaction between Natural and Ventilated Cavitation around a Base Ventilated Hydrofoil
- Authors / year: H. Zhou, M. Xiang, W. Zhang, X. Xu, K. Zhao and S. Zhao, 2019, Journal of Applied Fluid Mechanics 12(6), 1873–1883.
- Source: https://www.jafmonline.net/article_884_170c944978496731ba71f34c25826a34.pdf (DOI 10.29252/jafm.12.06.29876)
- **Relevance:** Tier 2
- Verified findings: OpenFOAM multi-phase cavitation solver with Partially-Averaged Navier–Stokes turbulence. Base ventilation tends to depress natural cavitation on the hydrofoil surface; with increasing angle of attack, shedding natural cavity strongly deforms the ventilated-cavity interface; re-entry jet causes natural-cavity shedding, and interface deformation arises from vortex structures induced by that shedding.
- Why it matters: Direct CFD evidence for two-way coupling — ventilation suppresses vapour cavitation while vapour shedding destabilises the air cavity — relevant to high-Froude cases where both coexist.
- Interpretation (labelled): PANS resolution of the shedding vortices is likely decisive; a RANS model may show suppression without the interface deformation.

### 5. Ventilated Cavitation around a sphere through surface air injection at Re = 10,000
- Authors / year: Soundararajan R. and Anikesh Pal (IIT Kanpur), arXiv:2609.02279, submitted 2 September 2026 (date as listed by secondary index retrieved today; verify on arXiv before citing).
- Source: http://arxiv.org/pdf/2609.02279
- **Relevance:** Tier 2
- Verified findings: DNS, homogeneous mixture VOF, air injected from circular surface strip at front/mid/back locations, ventilation coefficients Cq = 0.2 and 0.4. Front injection: unsteady bubbly cavity, vigorous puffing, drag +~56%. Mid injection: stable cavity with re-entrant jet closure, drag −35% at Cq 0.2 and −25% at Cq 0.4. Back injection: maximum drag reduction 46%. Injection location governs inception/stability and alters separation.
- Why it matters: Clean DNS demonstration that where air enters relative to separation decides stable cavity vs puffing fragmentation — analogous to nose/tail/base trigger location on a surface-piercing foil.
- Gap: Sphere, no free surface, no gravity in companion APS abstract; transfer to foil geometry is interpretation, not verified.

### 6. Improved Ventilated Hydrofoils for Water Craft (patent)
- Publication: WO/2009/118508, published 1 October 2009, filed 6 March 2009.
- Source: http://patentscope.wipo.int/search/en/WO2009118508
- **Relevance:** Tier 2
- Verified findings: Hydrofoil section whose two faces create, above a ventilation speed, a ventilated cavity defined by a first cavity face departing from the first hydrofoil face and a second cavity face departing from the second hydrofoil face — i.e. deliberate two-sided ventilation by section design. Inventor/assignee: not stated in source retrieved.
- Why it matters: Design-intent counterpart to suppression patents reported earlier; useful prior-art framing for ventilated-section design claims.

## B. Research groups and collaborations

### 1. LEGI (Laboratoire des Écoulements Géophysiques et Industriels), Grenoble — Cavitation axis
- Organisation / location: LEGI UMR 5519, Grenoble INP / Université Grenoble Alpes, France. Historical PIs Jean-Pierre Franc, Jean-Marie Michel; current names in sources include Régiane Fortes Patella.
- Source: https://www.legi.grenoble-inp.fr/web/spip.php?article1588&lang=en
- **Relevance:** Tier 2
- Verified: Hydrodynamic cavitation at all scales, from laminar microfluidic to very high Reynolds number turbulent macroscopic; erosion modelling applicable to hydrofoils, pumps and turbomachinery using single-bubble-scale analysis with compressibility and phase change; Prevero loop experiments with PVDF pressure sensors and acoustic emission; collaborations listed include Michigan and Office of Naval Research (USA); candidate to join CNRS GDR Cavitation (timing as stated on page, date not stated).
- Why it matters: Origin of the Franc–Michel / Callenaere re-entrant-jet canon in Literature items 2–3; erosion/FSI bubble-collapse modelling complements ventilation performance work.
- Contact: not stated in sources retrieved.

### 2. IIT Kanpur — Anikesh Pal group (ventilated cavitation DNS)
- Organisation / location: Department of Mechanical Engineering, Indian Institute of Technology Kanpur, India. PI: Anikesh Pal.
- Source: https://meetings-archive.aps.org/dfd/2025/k37/9/ ; http://arxiv.org/pdf/2609.02279
- **Relevance:** Tier 2
- Verified: DNS of ventilated cavitation (sphere surface injection, Literature item 5) and aerated supercavity on a backward-facing cavitator at Re 10,000, Cq 0.3, Fr → ∞ (APS DFD 2025, Sharma/Ramanujam/Pal), including cavity-closure turbulence and drag. Correspondence email published in preprint: pala@iitk.ac.in.
- Why it matters: Emerging DNS capability on ventilated-cavity closure at moderate Re — a methods reference for resolving re-entrant jet closure without turbulence modelling.
- Contact: pala@iitk.ac.in (published in source).

## C. Funded projects

### 1. CaFE — Development and experimental validation of computational models for cavitating flows, surface erosion damage and material loss
- Organisation / location: Coordinator City St George's University of London; participants include Chalmers, TU Delft, TU München, Institut Polytechnique de Grenoble (7 participants listed).
- Funding: EU H2020 MSCA-ITN-ETN, grant agreement 642536. Chalmers participation funding 2015–2019; status closed.
- Source: https://cordis.europa.eu/project/id/642536
- **Relevance:** Tier 3
- Verified: Net EU contributions listed include coordinator €1,093,151.52, Chalmers €527,318.64, TU Delft €510,748.56, TU München €498,432.96 (partial list retrieved; total not stated). Aim: new experimental data and open-source simulation tool for hydrodynamic cavitation and erosion, DNS-informed sub-grid models for URANS/LES, validated with X-ray/laser diagnostics and high-speed imaging; applications include marine propellers and hydrofoils.
- Why it matters: Historical network linking several groups already tracked (Chalmers Bensow, Delft, Grenoble); its open-source tooling and datasets are the reusable output.

### 2. CaviPRO — Modelling, Control and Applications of Hydrodynamic Cavitation Phenomena
- Organisation / location: Coordinator University of Limerick (Bernal Institute), PI Vivek V. Ranade; partners across Germany, Italy, Slovenia, France, Switzerland, Austria, Belgium, Netherlands and Ireland.
- Funding: Horizon Europe MSCA Doctoral Network, project 101113564, February 2024 – January 2028; €2.17 million awarded as reported by University of Limerick; 10 doctoral candidates.
- Source: https://www.ul.ie/bernal-mring/cavipro/cavipro ; https://www.ul.ie/research/news/university-of-limerick-to-lead-pan-european-project-to-revolutionise-process
- **Relevance:** Tier 3
- Verified: Controlled hydrodynamic cavitation for process intensification (mixing, reactions, emulsions, particle formation, water treatment, crystallisation), linked to additive manufacturing, advanced process control and machine learning. No hydrofoil/ventilation component stated.
- Why it matters: Context only — shows current EU cavitation funding flowing to process applications rather than marine lifting surfaces; its ML/control methods are the transferable element.
- Status: active to January 2028.

## Notes
- Searches today covered December 2026 new papers (none new beyond Delft/SJTU already seen), Franc–Michel/Verron–Michel/Huang base-ventilation lineage, Callenaere re-entrant jet, LEGI Grenoble, IIT Kanpur DNS, DARPA/SBIR hydrofoil awards (no relevant new award verified), CaFE and CaviPRO EU networks.
- Next leads: Verron & Michel 1984 full text, Laali & Michel 1984 ventilated half-cavity, Altmann 1965 cavity shapes above ventilated hydrofoils (Hydronautics), Elata 1967 choking of strut-ventilated foil cavities.
