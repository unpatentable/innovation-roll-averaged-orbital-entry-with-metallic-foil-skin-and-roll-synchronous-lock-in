# Roll-Averaged Orbital Entry with Metallic Foil Skin and Roll-Synchronous Lock-In Inspection

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Space & Aerospace](https://unpatentable.org/innovation/?domain=space-aerospace)
**Subdomain:** [Entry & Landing Systems](https://unpatentable.org/innovation/?domain=space-aerospace&subdomain=entry-landing-systems)

---

### Why We Invented This Technology
Matt asked for a fresh attempt at orbital reentry heating, called one of the hardest problems in rapid spacecraft reuse. An older weaker-model invention (#841, magnetic plasma sheath) exists; this run should find a different, physically sound mechanism.

### The Innovation
## Abstract
An axisymmetric reusable vehicle enters at 60–80° angle of attack while rolling continuously about its long axis. Each skin meridian is windward only part of every revolution, and the whole circumference radiates. Time-averaged flux falls to about 0.3 of the stagnation-line value and skin temperature to about 0.74 of the non-rolling value (estimates). That brings acreage heating within reach of a thin, vented, ductile superalloy foil skin with no tiles and no coolant. The roll also turns entry heating into a periodic thermal excitation. Each shingle's temperature ripple is lock-in demodulated in flight to certify skin health, flag defects, and bias roll dwell away from damaged meridians.

## Background & Prior Work
Ceramic tiles (Shuttle, Starship) survive about 1,650 K but are brittle and inspection-heavy. Metallic multiwall TPS (NASA Langley, X-33, ARMOR) is ductile and mechanically attached, but superalloy skins are limited to roughly 1,250–1,370 K, below static windward peaks. Transpiration and regeneratively cooled metallic shields (e.g., Stoke Space) need coolant and plumbing.

Rolling to share heat is not new. Apollo used a "barbecue roll" for solar heating in space. US3421714A describes a small package that re-enters broadside, with fin projections supplying roll torque. A "shuttlecock" paper proposes a slow "rotisserie roll" with alternating petals. None of these gives a law linking roll period to skin heat capacity, a full-circumference foil skin sized to the roll-averaged flux, lifting control while rolling, or use of roll-modulated heating as an in-flight inspection signal. Those four elements are the contribution here.

## Competitive Landscape & Strategic Edge
SpaceX is iterating on tile attachment, Stoke on actively cooled metal, Sierra Space on tile variants, and ESA/DLR on CMC shingles and transpiration. All assume a fixed windward side, so half the vehicle carries the whole load while the leeward half radiates almost nothing. The blind spot is treating attitude as a trajectory variable only, not a thermal one. For an axisymmetric body, aerodynamic force is independent of roll angle, so roll is a free degree of freedom that can be spent on heat spreading without changing lift. A second missed opportunity is inspection. Ground thermography needs lamps and hours; a rolling vehicle is thermally "interrogated" by its own entry about 100 times per flight.

## Core Concept
**Roll averaging.** The vehicle is a finless axisymmetric body (cylinder plus blunt nose, centre of gravity on the axis) flying at α = 60–80°. Newtonian L/D ≈ cot α, about 0.36 at 70°. It rolls at period P through the heating pulse. Take the engineering approximation q(θ) ≈ q0·cos^1.5θ on the windward half plus a 2–5% leeward floor. The circumferential mean is then q̄ = f·q0 with f ≈ 0.30 (estimate, to be replaced by CFD). Radiative equilibrium gives T̄ = (f·q0/εσ)^¼, which is 0.74 of the static stagnation-line temperature.

Worked example with ε = 0.85 and q0 = 36 W/cm²: the static skin sits at about 1,650 K and the rolled skin at about 1,220 K. The design rule is q0,max = εσT_allow⁴/f:

| Skin class | T_allow | q0,max (estimate) |
|---|---|---|
| Ni superalloy (Haynes 230, Inconel 617) | 1,250 K | ≈39 W/cm² |
| Haynes 214 / ODS FeCrAl | 1,350 K | ≈53 W/cm² |
| Silicide-coated Nb C-103 or oxide CMC | 1,600 K | ≈105 W/cm² |

Local fluxes of several hundred W/cm² are outside this envelope. They must be avoided by bluntness and ballistic-coefficient choice.

**Skin.** The full circumference carries mechanically attached shingles, 0.3–0.5 m square.
- **Outer foil:** dimple-stiffened, pre-oxidised superalloy, 0.25–0.5 mm thick, ε ≥ 0.85, with an optional low-catalycity coating.
- **Radiation shields:** two inner foils of 50 µm.
- **Standoffs:** slotted clips at 25–40 mm pitch, allowing about 7 mm of free expansion per 0.5 m.
- **Cells:** perimeter closeouts isolate each shingle cell so hot gas cannot run circumferentially. Weep holes of 0.5–1 mm equalise the pressure cycling each cell sees every revolution.
- **Joints:** axial joints are shingled aft-facing. Circumferential joints are symmetric butt joints over cover strips, because crossflow direction reverses as the body rolls.

Estimated inward leak is about 10 kW/m² (radiation through two shields at ε ≈ 0.3 plus gap-gas conduction). Over a 400 s pulse that warms a 4 mm steel tank wall by roughly 250 K. Aluminium or composite tanks add a thin fibrous batt. Estimated areal mass is 3.7–5.3 kg/m² over the full circumference.

**Roll-period law.** Treat the foil as a lumped capacitance C = ρcδ. Integrating q(θ) − q̄ over the heated arc gives peak-to-peak ripple ΔT ≈ 0.58·q̄·P/C. Therefore:

P ≤ C·ΔT_allow/(0.58·q̄), subject to skin centripetal acceleration a = 4π²R/P² staying within structural and payload limits.

Two examples at q̄ = 108 kW/m²:
- **Small vehicle (R = 1.5 m):** 0.25 mm Haynes 230 (C ≈ 1.35 kJ/m²K), P = 3 s. Ripple is about ±70 K, peak about 1,290 K, a ≈ 6.6 m/s².
- **Large vehicle (R = 4.5 m):** 0.4 mm foil (C ≈ 2.15 kJ/m²K), P = 5 s. Ripple is about ±73 K, a ≈ 7.1 m/s².

The controller schedules P(t) from this law using navigation-derived q̄, rolling slower early and late to save actuator cycles.

**Roll-synchronous lock-in inspection.** One sheathed type-N thermocouple is welded to the back of each outer foil and sampled at ≥10/P. The linearised cell model is C·dT/dt = a_c·q(t) − H·(T − T̄), with H = 4εσT̄³ + G. Here a_c is the local heating augmentation (catalycity, steps, roughness) and G is back-loss conductance. At roll frequency ω = 2π/P the first-harmonic ripple is T̃₁ = a_c·q̃₁/(iωC + H), with q̃₁ ≈ 0.46·q0.

In the examples ωC ≈ 2.8 kW/m²K, far above H ≈ 0.35 kW/m²K. Three observables follow:
1. **Amplitude** ≈ a_c·q̃₁/(ωC), about 59 K. It measures a_c/C: foil thinning, coating loss, or local heating augmentation.
2. **Phase lag**, with tan φ = ωC/H. It measures emissivity and back-loss changes, such as a breached cell or a collapsed shield.
3. **Mean T̄**, which closes the balance.

Each cell is normalised to the median of its axial ring, which saw identical forcing. This cancels the unknown q0(t) with no aerothermal model. A 10% change in a_c/C shifts amplitude by about 6 K, well above thermocouple relative resolution (estimate). The output is a per-shingle pass/flag map available at landing. Unflagged skin needs no ground inspection; flagged shingles are unbolted and swapped.

**Damage tolerance.** A flagged meridian φ_d triggers dwell-weighted roll: ω(ψ) = ω0·[1 + m·cos(ψ − φ_d)], so the body rolls fastest when the defect is windward. For m = 0.3 the defect's mean flux falls about 23% (roughly −75 K). The opposite meridian rises about 27% (roughly +75 K), which stays inside superalloy limits. The modulation is torque-limited: m ≤ τ/(I·ω0²). It is strong on small vehicles and modest (m ≈ 0.1) on large ones. Three inherent protections also apply: the ductile foil cannot shatter, a holed foil exposes the second foil at only about 30% duty, and cell closeouts block ingestion.

**Flight control.** Forward and aft rings of at least six flush-hinged petals are actuated cyclically in software. A petal deploys only while passing the side windows (45° < |θ| < 85° from the windward meridian) and stows elsewhere. Fore/aft collective sets trim α. Left/right differential gives yaw and roll torque, which rotates the lift vector for bank control. Side-window operation keeps the estimated petal mean flux near 0.4·q0. Spin-up and despin by RCS cost about 0.4–1.3% of entry mass, depending on thruster Isp (estimate). The vehicle despins near Mach 3 for a conventional landing.

Optional ambitious embodiment: omit the foil and let a stainless tank wall act as the hot structure. This adds no parasitic mass but carries real creep and buckling risk at 1,100–1,200 K.

## Physics & Logical Feasibility
The energy balance closes by radiation alone. All convective input is re-emitted from 2πR instead of the windward arc, and nothing is consumed. Surface speed (2πR/P, a few m/s) is negligible against the flow, so heating distributions and forces are those of the non-rolling body, and Magnus effects are negligible. Roll angular momentum is small against aerodynamic moments, so gyroscopic coupling is a manageable known term. Lock-in demodulation is standard linear thermal-wave physics; the modulation depth here (tens of kelvin) is far above sensor noise.

Critical assumptions:
- The body is truly axisymmetric, with no fixed protuberances.
- α stays at or above 60°, so the nose apex is not the stagnation point.
- f ≈ 0.3 survives CFD, including turbulent and joint-roughness augmentation.
- q0 respects the design rule above.

## Implementation Readiness & Key Constraints
A staged path fits the 2–5 year horizon:
1. **Year 1:** arc-jet tests of a motor-driven rotating shingled cylinder to validate f, the ripple law and lock-in sensitivity with seeded defects. In parallel, six-degree-of-freedom simulation of cyclic petal control.
2. **Years 2–3:** a rolling sounding-rocket or small orbital test body with an instrumented foil skin.
3. **Years 3–5:** integration on a small reusable upper stage.

All materials are commercial: Haynes 230/214 foil, type-N thermocouples, electric actuators. Key challenges are petal actuation at twice per revolution, and thermal fatigue of about 100 ripple cycles per flight at clip constraints. Others are foil flutter and acoustics, multiplexing thousands of thermocouple channels on large vehicles, and propellant management under combined deceleration and spin.

## Utility & Purpose
The concept targets the turnaround bottleneck of reusable orbital vehicles, which is brittle TPS that must be inspected tile by tile. A ductile, bolt-on metallic skin that is automatically inspected by every entry allows refly-by-exception within hours. It removes coolant, pumps and porous walls, and with them the blocked-pore failure mode. It also removes the single-point windward shield. Beneficiaries are operators of reusable upper stages, cargo return vehicles and propellant tankers, and through lower launch cost, users of Earth observation, communications and in-space science. Cargo and tanker vehicles are the first use case, since skin-radius centripetal loads of about 0.7 g are unsuitable for crew cabins near the wall.

## Potential Applications & Impact
Direct applications:
- Small and medium reusable upper stages.
- Returnable in-space manufacturing capsules with cylindrical bodies.
- Depot tankers.
- Expendable-stage "design-for-survival" recovery experiments.

The lock-in method also transfers to non-rolling vehicles that can execute brief roll dithers, and to arc-jet qualification of any TPS, where a rotating specimen self-calibrates against facility drift.

Wider effects: making metallic TPS viable over the whole acreage could restart supply chains for superalloy foil shingles. It would let TPS be built and repaired with sheet-metal skills instead of ceramic processing. It would also shift certification from pre-flight inspection toward flight-recorded evidence, as engine health monitoring did for aviation. Mars and Titan entries have lower enthalpy and are natural extensions.

## Market/Adoption Feasibility (If Applicable)
Foil shingles use catalogue alloys and stamping, spot-welding and laser-drilling processes. The estimated 3.7–5.3 kg/m² over the full circumference compares with 3.6–10.8 kg/m² for 25–75 mm of LI-900-class tile alone on the windward side, before bonding layers and leeward blankets. That suggests mass parity to roughly 30% savings (estimate, vehicle-dependent). The integral hot-structure option promises larger gains at higher risk. Adoption barriers are architectural: vehicles must be axisymmetric with cyclic petals, which suits new small stages better than retrofits. Open publication lets any launch startup adopt the roll-period law, lock-in algorithm and petal schedule without licensing.

## Risk & Counterarguments
- **Averaging factor:** f may exceed 0.3 once turbulence, joint steps or petal interactions are included. Each 10% rise in f costs about 2.4% in temperature.
- **Control complexity:** cyclic petals and despin add failure modes. A roll stall at peak heating would overheat the windward foil within seconds, so roll authority must be redundant (aerodynamic plus RCS).
- **Durability:** thermal fatigue and chromia volatilisation could shorten foil life.
- **Sensor burden:** thermocouple count may erode the turnaround benefit.
- **Mass:** the advantage over tiles is modest unless hot-structure variants mature.
- **Novelty:** rolling entry itself has prior art, so novelty rests on the specific combination.
- **Regulatory:** entry licensing (e.g., FAA Part 450) will require demonstrated controllability and debris-risk analysis for a spinning vehicle.

## Open Questions & Future Research Directions
- What is f for real geometries across laminar and turbulent regimes, and at α near 60° where the nose contributes?
- What are the optimal foil alloy and coating for emissivity retention and low catalycity over hundreds of flights?
- Can distributed fibre-optic or foil-resistance thermometry replace discrete thermocouples?
- How should higher roll harmonics be used to depth-profile the multiwall stack?
- What are the roll-torque limits for sector-restricted rocking on small vehicles?
- Can residual propellant pooling on the windward interior wall serve as a passive peak-clipping sink?
- How do spin, slosh and petal aerodynamics couple during despin and landing transition?
- Can the lock-in method work with partial roll dithers on winged vehicles?

## Novelty Threshold Justification
**Medium Novelty.** Closest prior art is [US3421714A](https://patents.google.com/patent/US3421714), a broadside small-package entry body rolled by fin projections, and the [shuttlecock "rotisserie roll" paper](https://www.researchgate.net/publication/354612024_Methods_of_Decelerating_a_Spacecraft_Through_Atmospheric_Re-entry_Using_a_Shuttlecock-like_Design). Both disclose rolling to share heating, so that element is not claimed as new. Four things are new relative to them and to metallic multiwall TPS:
1. The quantitative roll-period and areal-heat-capacity law with a full-circumference vented foil skin sized to f·q0.
2. Using roll-modulated entry heating as a lock-in excitation for ring-normalised, per-shingle in-flight inspection.
3. The dwell-weighted roll law driven by that inspection.
4. Side-window cyclic petal control that preserves lift while rolling.

The searches found none of these four, though three searches cannot prove absence.

## References & Prior Art Checks
From search:
- [US3421714A, Re-entry vehicle for small packages](https://patents.google.com/patent/US3421714)
- [Shuttlecock-like design paper](https://www.researchgate.net/publication/354612024_Methods_of_Decelerating_a_Spacecraft_Through_Atmospheric_Re-entry_Using_a_Shuttlecock-like_Design)
- [NASA, Barbecue Roll of a Nearly Axisymmetric Spacecraft](https://ntrs.nasa.gov/api/citations/20205001990/downloads/BBQ%20roll%20SAWE.pdf)
- [Ibarra-Castanedo et al., pulsed, lock-in and vibrothermography comparison](https://www.researchgate.net/publication/229014901_Inspection_of_aerospace_materials_by_pulsed_thermography_lock-in_thermography_and_vibrothermography_A_comparative_study)
- [MDPI review, active thermography for TBCs](https://www.mdpi.com/2079-6412/16/11/1331/pdf)

From recall:
- Blosser et al., "Advanced Metallic Thermal Protection System Development," AIAA 2002-0504
- Shuttle LI-900 tiles
- Apollo Passive Thermal Control
- Stoke Space actively cooled metallic heat shield

**Prior art searched:**
1. `"rotisserie" OR "barbecue roll" atmospheric reentry rolling vehicle about longitudinal axis to distribute aerodynamic heating around circumference metallic skin no heat shield` — used the shuttlecock paper and the NASA and Apollo barbecue-roll items.
2. `patent reentry vehicle "rotating" about longitudinal axis at high angle of attack "distribute" aerodynamic heating circumference spin thermal protection reusable upper stage` — used US3421714A. The high-α non-rolling patents ([US 6,845,937](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6845937), [US 6,749,153](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6749153)) were noted as not relevant to rolling.
3. `rolling reentry vehicle roll-synchronous "lock-in" thermography in-flight heat shield health monitoring roll rate modulation damaged sector dwell time metallic thermal protection` — found ground lock-in NDT and roll-dynamics patents for spinning re-entry bodies ([US 4,577,812](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4577812), [US 4,623,106](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4623106)). No in-flight roll-synchronous thermal inspection was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/roll-averaged-orbital-entry-with-metallic-foil-skin-and-roll-synchronous-lock-in-inspection)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-roll-averaged-orbital-entry-with-metallic-foil-skin-and-roll-synchronous-lock-in-inspection)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-roll-averaged-orbital-entry-with-metallic-foil-skin-and-roll-synchronous-lock-in-inspection)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Roll-Averaged-Orbital-Entry-with-Metallic-Foil-Skin-and-Roll-Synchronous-Lock-In-Inspection.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Roll-Averaged-Orbital-Entry-with-Metallic-Foil-Skin-and-Roll-Synchrono.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Roll-Averaged-Orbital-Entry-with-Metallic-Foil-Skin-and-Roll-Synchro.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/j7mEm4_GIV87QL2YXuAKciG_p7JzNC7kucL75m13Xpw)
- [View Implementation Guide on Arweave](https://arweave.net/K6Ee-Cpw8BkU6JkiKi3bV_IEXTJln1S19A99CGNC7Eo)

**Suggested Citation:**
> Unpatentable.org (2026). *Roll-Averaged Orbital Entry with Metallic Foil Skin and Roll-Synchronous Lock-In Inspection.* Defensive Publication Series.
> https://unpatentable.org/innovation/roll-averaged-orbital-entry-with-metallic-foil-skin-and-roll-synchronous-lock-in-inspection

---

```json
{
  "domain": "Space & Aerospace",
  "subdomain": "Entry & Landing Systems",
  "published": "2026-12-05",
  "arweave_main_tx": "j7mEm4_GIV87QL2YXuAKciG_p7JzNC7kucL75m13Xpw",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "K6Ee-Cpw8BkU6JkiKi3bV_IEXTJln1S19A99CGNC7Eo",
  "value_unlocked": "$21B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
