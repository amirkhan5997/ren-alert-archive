# Report 2 — Research Intelligence — 2026-12-30

No new December 2026 surface-piercing ventilation journal paper was found beyond the TU Delft and SJTU work already reported. Today's value is the high-speed elimination mechanism (cavity choking), the Grenoble air-release work that corrects an earlier lead, and spanwise-variation stabilisation of partial cavities.

## A. Literature

### 1. Choking of strut-ventilated foil cavities
- Authors / year: C. Elata, 1967. Hydronautics, Inc. Technical Report 605-2.
- Source: https://onlinebooks.library.upenn.edu/webbin/who/Hydronautics%2C%20inc (bibliographic record; page images at HathiTrust)
- **Relevance:** Tier 1
- Verified findings (via citing sources retrieved today): Cavity choking is classed with washout and rewetting as a ventilation-elimination mechanism, dominant at high speed: a small airway feeding a larger submerged cavity collapses under the very low pressure produced by the constrained airflow (Young et al., wave-effects Part 1, citing Wadlin 1959 and Elata 1967). Baker (1975, item 4 below) records the practical consequence: air supply required to maintain ventilation rises drastically with speed, a parabolic strut alone often cannot hold cavitation number in the ventilated range (σ < 0.03) at high water speeds, and even an AR 3 foil at depth/chord 0.8 and a base-ventilated foil failed to fully ventilate in high-speed tests despite parabolic struts.
- Why it matters: This is the third elimination route alongside re-entrant-jet washout (low speed/moderate α) and turbulent reattachment (lower α/higher speed) — a complete elimination taxonomy for a thesis stability map needs the choking boundary, which is an airway-area / air-demand limit, not a hydrodynamic instability of the cavity itself.
- Gap / interpretation (labelled): Whether choking onset in CFD is captured at all depends on modelling the air path through the free surface with compressibility; an incompressible VOF model with an atmospheric pressure boundary may never choke. Not verified from Elata full text, which was not retrieved.

### 2. Observations on the release of air from the rear end of ventilated cavities
- Authors / year: J. Verron and J.-M. Michel, 1976. Symposium on Two Phase Flow and Cavitation in Power Generation Systems, Grenoble, 30 March–2 April 1976, pp. 359–367 (Société Hydrotechnique de France).
- Source: https://inis.iaea.org/records/6hjr6-hp246
- **Relevance:** Tier 2
- Verified findings: In ventilated cavity flows produced by air injection at the base of two- or three-dimensional foils, the relation between air flow rate and relative cavity underpressure depends particularly on how air is released from the rear end of the cavity. The paper also describes the Grenoble hydrodynamic tunnel units for injecting large air amounts and producing large cavities without modifying velocity, ambient pressure or dissolved air content. Note: this corrects the earlier "Verron & Michel 1984" lead — the retrievable record is 1976.
- Why it matters: Air-demand curves are closure-mode-dependent; a single entrainment correlation cannot span re-entrant-jet, trailing-vortex and pulsating closures. Directly relevant to interpreting any measured or simulated ventilation rate.
- Recommended next action: Cite closure mode alongside any air-demand number taken from the literature.

### 3. Measurement of cavity shapes above ventilated hydrofoils
- Authors / year: R. J. Altmann, 1965. Hydronautics, Inc., Laurel, MD, for the US Office of Naval Research.
- Source: https://onlinebooks.library.upenn.edu/webbin/who/Hydronautics%2C%20inc (bibliographic record; page images at HathiTrust)
- **Relevance:** Tier 2
- Verified findings (via citing sources): Altmann's ventilated-hydrofoil data supplied strut downwash angles (12% parabolic strut, with Elata) and a free-surface upwash formula (1.48° at depth/chord 1 for a flat plate, applied linearly over span as depth/chord varies) still used in the 1975 DTNSRDC TAP design (item 4). Baker notes a persistent need, as of 1975, for three-dimensional cavity surface locations above ventilated and supercavitating hydrofoils to check theory.
- Why it matters: Historical cavity-shape measurements are exactly the validation data modern interface-capturing CFD lacks for ventilated foils; if the HathiTrust copy is accessible, it is a candidate benchmark geometry.
- Gap: Full text not retrieved today; foil geometries and test matrix not stated in sources retrieved.

### 4. Notes of the Design of Two Supercavitating Hydrofoils (TAP-1, TAP-2)
- Authors / year: Elwyn S. Baker, July 1975. David W. Taylor Naval Ship Research and Development Center.
- Source: https://archive.org/download/DTIC_ADA030749/DTIC_ADA030749.pdf
- **Relevance:** Tier 2
- Verified findings: Design method for two supercavitating foil models including a dedicated ventilation-door design section. Wadlin's vent wings on the strut enlarged the strut cavity and reduced cavitation number to 0.01 < σ < 0.03 (ventilated range) but not to zero; Boeing annex foils, though doubling strut drag, were effective down to depth/chord 2.2 in 80-knot cavity-pressure measurements. Section shape, spanwise twist, take-off capability and foil performance prediction are treated together.
- Why it matters: A worked example of designing *for* ventilation at high speed — airway sizing, annex/vent-wing trade-offs and take-off — rather than suppressing it; useful counterpoint to suppression-fence literature.
- Interpretation (labelled): The vent-wing/annex solutions are the historical analogue of modern air-supply ducting on foiling craft; the drag penalty quantification is the transferable lesson.

### 5. Partial cavity flows. Part 1 and Part 2
- Authors / year: K. R. Laberteaux and S. L. Ceccio, 2001, Journal of Fluid Mechanics 431, 1–41 (Part 1) and 43–63 (Part 2).
- Source: DOI 10.1017/S0022112000002925 (Part 1); DOI 10.1017/S0022112000002937 (Part 2)
- **Relevance:** Tier 2
- Verified findings: Part 1 (no spanwise variation): unsteady re-entrant partial cavities on a 2-D NACA 0009; the closed-cavity interface curves smoothly into a re-entrant jet directed upstream, which impinges on the cavity interface and produces periodic cloud cavitation. Part 2 (spanwise variation, wedge vertex and hydrofoil leading edge): the re-entrant flow is directed spanwise, preventing impingement on the cavity interface, and the cavities are steady — despite cavity shape and closure pressure gradients being qualitatively similar to Part 1.
- Why it matters: Spanwise variation alone can stabilise a partial cavity by redirecting the re-entrant jet sideways. For a surface-piercing foil, spanwise pressure gradients (free surface to tip) may similarly divert the jet — a mechanism to check before attributing washout or its absence to closure pressure gradient alone (cf. Callenaere et al. 2001, reported yesterday).
- Gap / interpretation (labelled): Vapour cavitation, not air ventilation; transfer to ventilated cavities is interpretation, not verified.

### 6. Experimental study on characteristics of ventilated cavities under streamwise gravity using multiphysics measurements
- Authors / year: Chang Shu, Zhewei Dong, Siyan Li, Qian Wang, Tianqing You and Hua Liu, 2026, Physics of Fluids 38(1), 013334.
- Source: https://ouci.dntb.gov.ua/en/works/986OLNz1/
- **Relevance:** Tier 2
- Verified findings: Ventilated cavities around an axisymmetric body in a gravity-driven vertical water tunnel, measured simultaneously by high-speed camera, PIV, pressure-sensor arrays and dual-sensor conductivity probe. Four cavity-dimension definitions are quantified: shedding point (closure, Lc), pure-gas length (re-entrant jet tip, Lg), maximum cavity thickness (Hm) and equivalent length (Lm). The four independent methods agree excellently in the re-entrant-jet-dominant closure mode (Fr = 4.29, 5.57) but diverge significantly in the interface-instability-dominant condition (Fr = 3.13).
- Why it matters: A caution with numbers attached — "cavity length" is definition-dependent precisely in the unstable regime most relevant to washout; CFD validation should state which definition is being matched.
- Recommended next action: Adopt the Lc/Lg distinction when reporting simulated cavity extent.

## B. Research groups and collaborations

### 1. Hydronautics, Inc. (historical), Laurel, Maryland
- Organisation / location: Hydronautics, Inc., founded 1959 in Rockville, Maryland by Phillip Eisenberg and Marshall Tulin, later Laurel, Maryland. Eisenberg was president until selling his interest in April 1983.
- Source: https://www.nae.edu/File.aspx?id=189235 ; https://onlinebooks.library.upenn.edu/webbin/who/Hydronautics%2C%20inc
- **Relevance:** Tier 2
- Verified: Within five years it had become a national resource for naval hydrodynamics with an international reputation, despite starting with an experimental tank that was a plastic backyard swimming pool. Its ONR-funded report series includes Altmann 1965 (cavity shapes), Elata 1967 (choking), Hsieh 1967–68 (entrained-bubble trajectories; cavitation inception with free surface), Eisenberg 1969 (cavitation erosion) and Chen 1961 (second-order supercavitating hydrofoil theory).
- Why it matters: A large share of the ventilated/supercavitating canon traces to this one contractor's report series; the HathiTrust/DTIC copies are the retrieval route for items 1 and 3 above.
- Contact: not stated (historical organisation).

### 2. MOE Key Laboratory of Hydrodynamics, Shanghai Jiao Tong University
- Organisation / location: Ministry of Education Key Laboratory of Hydrodynamics, Shanghai Jiao Tong University, Shanghai, China. Established 2008; director Hua Liu (hliu@sjtu.edu.cn, published on the laboratory page).
- Source: https://en.oce.sjtu.edu.cn/Hydrodynamics.html
- **Relevance:** Tier 2
- Verified: Research centre for cavitation, water entry/exit, nonlinear water-wave dynamics, multiphase flow and marine environment. Facilities include a gravity-type cavitation tunnel (max 12 m/s), 60 m wave flume, environmental flow basin, LDV/PIV, and — from the group's 2025–2026 papers — a gravity-driven vertical water tunnel (0.30 m × 0.30 m test section) for streamwise-gravity ventilated cavities (Literature item 6; the 11 December 2026 angle-of-attack paper reported earlier).
- Why it matters: Currently the most productive experimental group on ventilated-cavity closure physics, with a facility that removes the buoyant up-float confound; distinct from the SJTU computational marine hydrodynamics group reported earlier.
- Contact: hliu@sjtu.edu.cn (published on official page).

## C. Funded projects

### 1. Ventilated cavities and X-ray tomography of multiphase flows, University of Michigan (ONR N00014-21-1-2456)
- Organisation / location: University of Michigan (Harish Ganesh, Steven Ceccio and co-workers), Michigan 8-inch water tunnel.
- Funding: US Office of Naval Research grant N00014-21-1-2456 (programme managers Julie Young, earlier Ki-Han Kim, as acknowledged); amount not stated in sources retrieved; outputs acknowledged 2021–2024, current status not stated.
- Source: https://meetings-archive.aps.org/dfd/2023/l36/2
- **Relevance:** Tier 2
- Verified: Work includes cavity type, closure mechanism and gas entrainment rates of 2-D ventilated partial- and super-cavities behind a bluff body; gas volume fraction in ventilated supercavity wakes by X-ray densitometry; a high-speed limited-angle Scanning Electron Beam X-ray Tomography system (SEB-XT) measuring 3-D volume fractions at up to 600 images/s (2024 report) at O(1 mm) resolution; and partial-cavity shedding scale/blockage effects on NACA 0015 hydrofoils. One 2023 abstract also acknowledges ERC Consolidator Grant 725183 (project identity not verified today).
- Why it matters: Quantitative gas-fraction data inside ventilated cavities is rare and is the missing validation quantity for multiphase CFD of ventilated foils; this programme is producing it.
- Status: not stated beyond 2024 outputs.

### 2. DTNSRDC TAP high-speed strut-foil programme (1972–1975)
- Organisation / location: David W. Taylor Naval Ship Research and Development Center, Bethesda, Maryland, at the request of the Naval Material Command (NAVMAT, September 1972).
- Funding: US Navy three-year programme; amount not stated in sources retrieved.
- Source: http://foils.org/wp-content/uploads/2017/12/Recent-Studies-of-Struts-and-Foils-For-High-Speed-Hydrofoil-71210.pdf
- **Relevance:** Tier 3
- Verified: Objective was feasibility of a strut-foil system for stable, controllable flight at take-off, moderate and high speeds, identifying quantitative technical problems and new approaches. The programme's design output includes Baker's TAP-1/TAP-2 supercavitating foils (Literature item 4) with ventilation-door design; context included the 200-ton surface-piercing hydrofoil BRAS d'OR and Canadian Navy cavitation-delay work.
- Why it matters: Historical context for why ventilation-door/air-supply design exists in the literature at all; the programme framed ventilation as a system-design constraint, not only a flow phenomenon.
- Status: completed (1970s).

## Notes
- Searches today covered December 2026 new papers (none new beyond Delft/SJTU already seen), the Verron–Michel lead (resolved to 1976, not 1984), Altmann 1965, Elata 1967 choking, Laberteaux–Ceccio 2001, Shu et al. 2026 streamwise gravity, Hydronautics history, SJTU MOE Key Laboratory, ONR Michigan grant acknowledgements, and CORDIS/Horizon Europe (no new hydrofoil project verified; FOREMAST/AUTOFLEX final conference 24 November 2026 noted, both already reported).
- Next leads: Altmann & Elata effects of ambient conditions, gravity and struts on ventilated hydrofoils (full text); Shen & Wermter 1976 recent studies of struts and foils; Lang 1969 hydrofoil section classification; Cox & Clayden / Campbell & Hilborne trailing-vortex air-requirement analysis.
