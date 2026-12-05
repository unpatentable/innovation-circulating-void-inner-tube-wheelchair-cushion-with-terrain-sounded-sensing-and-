# Circulating-Void Inner-Tube Wheelchair Cushion with Terrain-Sounded Sensing and Learned Offloading

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Assistive Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=assistive-technologies)

---

### Why We Invented This Technology
People with spinal cord injury and other sensation loss who use wheelchairs in low- and middle-income countries cannot feel the tissue damage that causes pressure injuries. WHO estimates roughly 80 million people need a wheelchair, and most in low-income settings lack an appropriate one or any pressure-relieving cushion; pressure injuries and the resulting sepsis are a leading cause of early death after spinal cord injury there, often within a few years (figures from memory, not verified by search for this run). Clinical pressure-mapping mats and powered alternating-air cushions cost hundreds to thousands of dollars and need clinics, mains power and spare parts. Cheap printed or textile pressure and shear sensors, microwatt microcontrollers, on-device machine learning and widespread low-cost smartphones now make a cushion-level warning or offloading system feasible at local-workshop cost. Without one, preventable wounds will keep killing or bed-binding people who have no clinic, no insurer and no voice in device markets.

### The Innovation
## Abstract
A wheelchair cushion built from three cut bicycle inner tubes holds a fixed, sealed air inventory. Two tube groups carry the sitter while the third lies slack as a "void". A miniature pump moves air from the longest-loaded group into the void, so the offloaded stripe circulates without drawing in or venting ambient air. No sensor sits in the load path. Three pressure sensors and an accelerometer in a sealed box read tissue load through the air lines, and use terrain bumps as a free probing signal to detect bottoming-out. A tabular reinforcement-learning policy with a hard safety shield times each step. Estimated parts cost is US$6–8, powered by two AA cells.

## Background & Prior Work
Static air-cell cushions (ROHO type) equalise pressure but fail silently when under-inflated. ROHO Smart Check and [US 7,414,536](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7414536) infer immersion from internal pressure; [US 8,950,768](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8950768) senses cell collapse at the base. Powered alternating cushions (Aquila, Ease, Kalogon, [MobiCushion](https://www.rehabmart.com/product/alternating-pressure-wheelchair-cushion-mobicushion-50790.html)-class) cycle bladders on timers, with roughly 12-hour batteries. A research [smart seat cushion](https://www.researchgate.net/publication/380401276_Smart_seat_cushion_feasibility_pilot_study_automated_interface_pressure_modulation_of_individuals_with_spinal_cord_Injury) uses air cells as sensors and actuators, relieving the highest-pressure regions by heuristic. [US 4,852,195](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4852195) lets loaded cells passively lose air to lighter ones but needs a separate air module to alternate.

Gaps: cost, pumps that ingest humid dusty air, fixed schedules, and no clinic-free check that the cushion still floats the sitter. This concept differs in three ways: a sealed inventory with a circulating void, bottoming detection from terrain-excited pressure gain, and learned step timing.

## Competitive Landscape & Strategic Edge
Permobil/ROHO, Aquila, Ease and Kalogon build for insured markets with proprietary bladders, mains chargers and dealer service. Low-resource providers such as Motivation mostly distribute contoured foam, which cannot actively offload. The blind spots are consistent. Industry treats the pump as an open-air appliance, treats vibration as a nuisance to be damped, and treats the cushion as a factory part. Nobody uses the bicycle supply chain (tubes, patch kits, Schrader valves, pumps), which already reaches most villages, as the service network. A sealed air loop also cuts pneumatic work per step roughly five-fold (estimate below), which is what makes AA cells sufficient.

## Core Concept
**Inverted assumptions.** (1) Sensors do not sit at the skin: only rubber, air and fabric touch the sitter, and sensing is done remotely through the air lines. (2) Rough terrain is not a disturbance: bumps are the probing signal, as GNSS reflectometry uses signals of opportunity. (3) Sensing does not merely trigger actuation: every offload step is itself a measurement. (4) The cushion does not breathe ambient air: the inventory is sealed.

**Cell array.** Three narrow butyl inner tubes (e.g., 700×28–35C) are each cut once and sealed at both ends by fold-and-clamp bars or vulcanising patches. They are laid serpentine so their transverse runs interleave A-B-C-A-B-C-A-B-C at 35 mm pitch under the pelvis and proximal thighs (about 315 mm). The front of the seat is plain foam. Each tube keeps its valve stem (core removed) as its port and carries a 3–4 mm cord inside as a breather, so a flattened run cannot seal off. Tubes rest on 10–15 mm closed-cell EVA over a board, under a spacer-fabric cover. Inventory is set through a spare Schrader stem with a bicycle pump so that two groups float the sitter at roughly 6–9 kPa gauge (estimate for a 500 N seat load) while the third is slack.

**Void stepping.** One hobby servo turns a disc cam with four detents. Springs pinch three pairs of 3 mm-bore silicone tubes shut unless the cam lifts one pair, so power loss leaves a static air cushion. Each station connects one group to the inlet and the void group to the outlet of a 3 V miniature diaphragm pump. In parallel with the pump sit a duckbill check valve (cracking below 0.5 kPa) and a 0.6–0.8 mm orifice. Opening a station first lets donor air flow freely into the void until pressures meet; the orifice stretches this over at least 10 s for postural stability. The pump then runs until donor pressure falls below 2 kPa. The cyclic order A→C, B→A, C→B always offloads the group loaded longest. A blood-pressure squeeze bulb in parallel with the pump, plus a hand knob on the cam, give fully manual operation.

**Remote sounding.** A sealed, desiccated box on the frame holds three 0–40 kPa gauge sensors (one per group), a 3-axis MEMS accelerometer fixed to the seat board, and the microcontroller.
- **(a) Static pressure.** Group pressure P_k approximates mean interface pressure over that group's contact stripes, because a slack-walled cell transmits its internal pressure.
- **(b) Transfer gain.** In the 0.5–3 Hz band, Γ_k = [cov(ΔP_k, a_z)/var(a_z)]·(g/P̄_k), accumulated over at least 50 bumps with |a_z| > 0.05 g. If all of a group's load passes through air, Γ_k stays at a user-specific baseline. When tissue grounds on the base, incremental load bypasses the air spring and Γ_k drops. A fall below 0.7 of baseline (tunable) flags bottoming or lost inventory, which static pressure alone cannot separate from a posture change. At rest, each void step substitutes: equalisation pressure and pump seconds are compared with their baselines.
- **(c) Void-transit change detection.** The pressure rise in the remaining groups when group k becomes void gives its load share S_k, identifying the group under the ischial tuberosities.
- **(d) Vicarious calibration.** An empty seat is a zero-pressure reference that re-zeros sensor offsets at every transfer.
- **Moisture.** A humidity/temperature sensor behind a PTFE membrane sits on the base between runs, out of the load path.
- **Shear.** Shear is not measured. A proxy τ̂ = |g_x|/g_z from the low-passed accelerometer captures tangential gravity loading from slope or seat angle.

**Dose model.** Each second, if P_k > P_c, then D_k ← D_k + (P_k/P_c − 1)(1 + β_m·m)(1 + β_s·τ̂). Otherwise D_k ← D_k·exp(−1/τ_r). Defaults are tunable and unvalidated: P_c = 4.3 kPa, τ_r = 90 s, β_m = 0.5 with m = 1 when relative humidity exceeds 85%, and β_s = 1. Pump seconds per step serve as an inventory index; a falling trend signals a slow leak.

**Learning.** Decisions occur every 30 s.
- **State (288 combinations):** void position (3), highest dose bin (4), void recovery complete (2), motion level from accelerometer RMS (3), recent natural weight shift (2), moisture (2).
- **Actions:** HOLD, STEP, PROMPT (buzzer requesting a lean or bulb squeezes).
- **Reward:** r = −Σ_k S_k·ΔD_k⁺ − λ_E·E_step − λ_P·[PROMPT] − λ_I·[step while |a_lateral| > 0.2 g].
- **Update:** Q(s,a) ← Q + α[r + γ·max Q(s′,·) − Q], with α = 0.05–0.1, γ = 0.98, and ε decaying from 0.1 to 0.02. The 864 eight-bit values fit a microcontroller with at least 4 kB RAM.
- **Initialisation:** Q starts as a fixed 10-minute cycle.
- **Shield:** logic outside the learner forces STEP when any group has been loaded 20 minutes (adjustable 10–30) and raises a top-up alert on a Γ alarm.

The learner therefore only decides how much earlier or more cheaply to act. It can linger the void under the ischial group, skip steps after natural leans, and step while motion refreshes Γ.

## Physics & Logical Feasibility
All figures here are estimates from stated geometry.
- **Step energy.** Offloading one group moves about 10 mm × 32 mm × 1.2 m ≈ 0.38 L. Roughly half flows freely. The pump moves the rest against a differential rising from 0 to about 6 kPa, which is about 0.6 J pneumatic, or about 12 J electrical at an assumed 5% pump efficiency, plus about 1 J for the servo.
- **Daily budget.** Forty steps a day is about 0.5 kJ, and sensing at 1.5 mW average adds 0.13 kJ. That is about 0.18 Wh/day, or about four weeks on two alkaline AA cells (about 5 Wh usable).
- **Comparison.** Vent-and-refill would need the full 0.38 L at about 7.5 kPa, about 2.9 J, roughly five times more.
- **Quasi-static band.** Air-spring stiffness k = γ·P_abs·A²/V. With illustrative A = 0.01 m², V = 0.5 L and 108 kPa, k ≈ 30 kN/m. A 10 kg share then resonates near 9 Hz, so 0.5–3 Hz is quasi-static.
- **Temperature and altitude.** Loaded groups are isobaric, so 20 K of heating expands volume about 7%. A 3,000 m ascent expands it about 40% and requires bleeding, detected as residual void pressure.

## Implementation Readiness & Key Constraints
- **Months 0–4:** bench rig with a buttock phantom on a shaker or rough-floor track. Validate Γ against deliberate grounding and a reference pressure mat, measure cam-valve leakage, and measure true pump efficiency.
- **Months 4–10:** able-bodied sitting trials for step stability and dose-model sanity. Field durability testing in heat, dust and humidity.
- **Months 10–18:** ethics-approved supervised trials with spinal-cord-injured users, with daily skin checks and testing against ISO 16840 cushion methods.

Constraints are seam reliability of clamped butyl ends, variability of salvaged tubes, pinch-tube fatigue, and gauge-sensor drift (mitigated by empty-seat re-zeroing). The degradation ladder is deliberate. With dead electronics it is a manual alternating cushion (knob plus bulb). With a dead pump it still equalises, and prompts the user. A puncture is fixed with a patch kit.

## Utility & Purpose
People with spinal cord injury, spina bifida or neuropathy who sit all day on foam or a failing air cushion get three things they currently lack outside a clinic. They get automatic periodic offloading of every pelvic stripe, including the ischial region. They get a warning when the cushion has lost air and they are grounding on the base. They get an alert on persistent moisture. Immediate users are wheelchair-provision NGOs, community rehabilitation workers, and district hospitals discharging newly injured patients to homes without mains power. Caregivers gain an audible prompt instead of a rigid turning schedule.

## Potential Applications & Impact
The same sealed-void stepping and transfer-gain sounding apply to mattress overlays for home care, bedside chairs, long-haul driver seats and motorcycle-taxi saddles. Used in reverse, the gain measurement is a cheap terrain-roughness logger for wheelchair route mapping. Because sensing uses only bulk air pressure and seat acceleration, existing static air cushions could be retrofitted with a clip-on sounding box alone, as a bottoming alarm without actuation. An open dataset of pressure, acceleration and step responses from daily life would be new to seating research, which relies on short laboratory pressure-mapping sessions. In the longer term, treating ambient vibration as a measurement resource may transfer to prosthetic sockets and orthoses.

## Market/Adoption Feasibility (If Applicable)
Estimated electronics and pneumatics cost at volume is US$6–8, against the roughly "few dollars" target:

| Part | Estimated cost (US$) |
|---|---|
| Microcontroller | 0.2–0.5 |
| Three pressure sensors with ADC | 1.5–3 |
| Accelerometer | 0.3 |
| Humidity sensor | 0.4 |
| Pump | 0.7 |
| Servo | 1 |
| Check valve, tubing, buzzer, board, cell holder | about 1.5 |

Tubes can be salvaged, and base and cover are made locally. A sensing-only version costs about US$3. Enablers are commodity blood-pressure-monitor pumps and bulbs, bicycle shops as the repair network, and AA cells. Barriers are medical-device registration, clinician trust in a learned schedule (addressed by the fixed shield and a visible default cycle), and quality control of hand-sealed tubes.

## Risk & Counterarguments
- **Unvalidated thresholds.** The dose thresholds are heuristics. Pressure–time tolerance varies widely between people, so the dose is a control variable, not a diagnosis.
- **Diluted bottoming signal.** Group pressure is common to three runs, so grounding at one run lowers Γ only partially. Sensitivity may prove inadequate and must be measured before any safety claim.
- **Coarse shear and moisture sensing.** Shear is only a proxy, and under-cover humidity responds slowly.
- **Posture.** Step-induced posture changes could destabilise users with poor trunk control. Transverse runs, slow equalisation and the lateral-acceleration penalty reduce this but do not remove it.
- **Exploration.** The learner could delay relief; the shield bounds this at the configured maximum.
- **False reassurance.** Users may skip skin checks.
- **Thermal comfort.** Butyl is impermeable, and heat build-up needs the spacer cover.

## Open Questions & Future Research Directions
- Does Γ detect grounding early enough, and at what bump statistics?
- Would Hadamard-coded assignment of runs to manifolds recover run-level load maps from three sensors, as coded apertures do?
- Do reload pressure–time curves carry usable tissue-stiffness information for long-term change detection?
- Does a rearward-travelling void counteract forward sliding?
- Could a low-pressure bump-driven bulb replace the electric pump for active users?
- Could a clockwork or fluidic sequencer remove electronics entirely?
- What void dwell, depth and run pitch best restore perfusion in insensate tissue?
- Can policies learned on one user safely seed another's?

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is the sensor-actuator [smart seat cushion](https://www.researchgate.net/publication/380401276_Smart_seat_cushion_feasibility_pilot_study_automated_interface_pressure_modulation_of_individuals_with_spinal_cord_Injury) (heuristic control, per-cell valves), [US 4,852,195](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4852195) (passive internal redistribution), and bottoming detectors based on pressure drop or base sensors ([US 7,414,536](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7414536), [US 8,950,768](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8950768), [US 11,446,171](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11446171)). Three alternating phases, air-pressure sensing and timers are known. Three elements were not found in the three searches run: (1) a sealed inventory with pumped donor-to-void transfer after free equalisation; (2) a load-normalised pressure-to-acceleration gain from ambient terrain excitation as a load-bypass index; (3) shielded tabular reinforcement learning rewarded on dose computed from those remote measurements. Three searches cannot rule out unpublished or unindexed art.

## References & Prior Art Checks
From recall (no URL checked):
- Reswick & Rogers (1976), pressure–time tolerance curve.
- Linder-Ganz et al. (2006), J. Biomechanics, pressure–time cell-death threshold.
- Coggrave & Rose (2003), Spinal Cord, tissue-oxygen recovery of about two minutes after relief.
- Automotive bladder-type occupant weight sensing.

Found by search:
- [Kalogon tissue-oxygenation study](https://www.tandfonline.com/doi/pdf/10.1080/17483107.2024.2391976)
- [Air-cell cushion behaviour in different environments](https://www.researchgate.net/publication/400514660_Characterization_and_control_of_air_cell_cushion_behavior_in_different_environments)
- [Alternating sequence proposal](https://www.researchgate.net/publication/270658608_An_alternating_pressure_sequence_proposal_for_an_air-cell_cushion_for_preventing_pressure_ulcers)
- [Ease cushion trial NCT03430375](https://clinicaltrials.gov/study/NCT03430375)

**Prior art searched:**
1. "alternating pressure wheelchair cushion closed air circuit transfers air between cells without venting to atmosphere low power battery". Used: [US 4,852,195](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4852195), [US 5,687,438](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5687438), [US 5,193,237](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5193237), [MobiCushion listing](https://www.rehabmart.com/product/alternating-pressure-wheelchair-cushion-mobicushion-50790.html). No sealed cell-to-cell pumped design found.
2. "reinforcement learning control air cell cushion wheelchair pressure injury offloading Q-learning alternating pressure". Used: the smart seat cushion pilot, the alternating sequence proposal, the Kalogon study, and the Ease trial (all linked above). No reinforcement-learning cushion control found.
3. "air cushion bottoming out detection air cell pressure sensor accelerometer vibration transfer function wheelchair". Used: [US 7,414,536](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7414536), [US 8,950,768](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8950768), [US 11,446,171](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11446171), [US 9,901,499](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9901499), [cushion pressure monitoring system](https://www.researchgate.net/publication/269292199_Development_of_wheelchair_cushion_pressure_monitoring_system). No vibration-gain method found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/circulating-void-inner-tube-wheelchair-cushion-with-terrain-sounded-sensing-and-learned-offloading)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-circulating-void-inner-tube-wheelchair-cushion-with-terrain-sounded-sensing-and-learned-offloading)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-circulating-void-inner-tube-wheelchair-cushion-with-terrain-sounded-sensing-and-learned-offloading)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Circulating-Void-Inner-Tube-Wheelchair-Cushion-with-Terrain-Sounded-Sensing-and-Learned-Offloading.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Circulating-Void-Inner-Tube-Wheelchair-Cushion-with-Terrain-Sounded-Se.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Circulating-Void-Inner-Tube-Wheelchair-Cushion-with-Terrain-Sounded-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/V9zUXPAWY-VPWWVrBUss-PTdkihZHxt9lru6-UkvpGE)
- [View Implementation Guide on Arweave](https://arweave.net/Q6YstlrJ0-5wsdJupI9CY6xRuHruVAuFsLm4UNPmaf0)

**Suggested Citation:**
> Unpatentable.org (2026). *Circulating-Void Inner-Tube Wheelchair Cushion with Terrain-Sounded Sensing and Learned Offloading.* Defensive Publication Series.
> https://unpatentable.org/innovation/circulating-void-inner-tube-wheelchair-cushion-with-terrain-sounded-sensing-and-learned-offloading

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Assistive Technologies",
  "published": "2026-12-05",
  "arweave_main_tx": "V9zUXPAWY-VPWWVrBUss-PTdkihZHxt9lru6-UkvpGE",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Q6YstlrJ0-5wsdJupI9CY6xRuHruVAuFsLm4UNPmaf0",
  "value_unlocked": "$18B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
