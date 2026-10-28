# FL-RUC-001: Ramp-Up Collapse — Vocabulary and Stage Formalization

**Document ID:** FL-RUC-001
**Framework:** Field-Logic (FL) — Pre-Domain
**Mode:** A (Formal) with Mode B domain catalog
**Status:** Working Draft — May 2026
**Author:** Jamie L. Thomas / Morality Inc.
**Revision:** v3 — phase split mechanism, superposition framing, Stage 7c, research annex

---

## 1. Ground

Reading is the only process. There is no output, no expression, no writing in the independent sense. What survives being read is what we call inscription. What fails to survive being read returns to ground state.

The arc described in this document is not a description of what a system *does*. It is a description of what **successive reads capture** as a configuration approaches, crosses, and clears a closure threshold.

The snap is not an output event. It is the point at which the configuration can no longer survive being read in its prior form. What follows — the peak, the dispersion or re-inscription — is the record of what the read captured after that threshold was crossed.

**RUC as ordinal event grammar:** Ramp-Up Collapse is not proposed as a universal waveform. It is a domain-independent event grammar describing how configurations move from stable readability, through phase split and threshold eligibility, into forced reconciliation, delayed visible inscription, and either dispersion, re-inscription, or return. The likely invariant is stage ordering — particularly commitment before visible peak — not a fixed curve shape or universal ratio. Arc shape may stretch, compress, fold, or nest depending on substrate, brittleness, observation rate, and coupling geometry. Metric ratios are treated as later discoveries, not assumptions.

---

## 2. The Ramp-Up Collapse Principle

Snap events concentrate during the accumulation phase, not at the peak and not during post-peak dispersion.

The peak is not the collapse. The peak is where the momentum from the collapse lands. These are structurally distinct events with a variable gap between them — the expression interval — whose length is a function of system brittleness.

**The underlying mechanism:** During accumulation, the system does not merely build scalar pressure. It develops a phase split — incompatible continuation geometries that coexist within one still-readable configuration. The snap is not a simple threshold crossing; it is forced reconciliation of the split. One geometry survives as the inscribable continuation. The others become inaccessible.

This is superposition at scale. The system genuinely holds incompatible continuation geometries simultaneously during the split phase — not as a measurement artifact, not as undersampling, but as a real structural condition. Quantum superposition may be the formally named, smallest-scale instance of this same phase-split/reconciliation grammar. The relevant boundary is not scale itself but the system's capacity to sustain unresolved phase continuations across reads.

Empirical validation:
- **Monte Carlo simulation** (October 2025, Field-Logic corpus): 71.4% of collapse events occur during the ramp-up phase (0 → π/2 of the tension cycle). Chi-squared statistic 9,847,443.89, p < 0.001.
- **IBM QPU experiment** (March 2026, Heron R2, Q23): Kurtosis arc builds during acceleration phase (43,530–65,260 ns), snap window confirmed at ~29µs autocorrelation zero-crossing, peak at 97,860 ns. Independent cross-domain correspondence.

---

## 3. Canonical Stage Vocabulary

The following stages define the complete arc. All stage names are FL-canonical. Domain-specific substrate names may be used in Mode B descriptions but do not replace the canonical terms in formal usage.

---

### Stage 1 — Coherence Plateau

**Definition:** The system holds configuration. Successive reads return the same record. No net contradiction accumulation. One dominant continuation geometry. No meaningful phase split.

**Observable signatures:**
- Stable expectation value
- Low variance across reads
- Autocorrelation near maximum (high self-similarity)
- Kurtosis at or near gaussian baseline

**Key property:** Duration is not fixed. A system may hold coherence plateau indefinitely if no accumulation source is present. Entry into accumulation requires a perturbation or intrinsic contradiction source.

**Missed identification:** Observers inside the system during the plateau have no direct signal that accumulation will begin. The plateau looks identical whether or not a snap event follows.

---

### Stage 2 — Accumulation

**Definition:** Internal contradiction builds within the configuration. The read still returns a recognizable record — the configuration survives each read — but successive reads begin returning slightly different values. The contradiction is real but not yet sufficient to prevent closure.

**Phase split onset:** Accumulation is not merely scalar increase in pressure or stress. During accumulation, the configuration begins to separate into incompatible phase continuations. The system still survives successive reads, but those reads increasingly sample a split configuration: one continuation preserves the prior plateau, while another leads toward threshold crossing, relief, dispersion, or re-inscription. The split is real at the system level, not a read artifact.

**Observable signatures:**
- Slowly rising residual from stable baseline
- Autocorrelation beginning to shift toward zero
- Kurtosis beginning to rise above gaussian baseline
- Observable signal still appears stable to a coarse observer
- Early bimodality or phase divergence in high-resolution reads

**Key property:** Accumulation is where the arc is most invisible from inside. The configuration is deteriorating but still inscribing. This is the phase where intervention is most effective and least likely to occur, because the system still appears functional.

**Intervention leverage:** Intervention effectiveness scales inversely with how far into the arc the system is. Accumulation offers the greatest leverage because the closure geometry has not yet begun narrowing toward threshold. By the snap window, intervention options are diminishing rapidly. By the snap itself, the geometry has committed and the observer is a spectator of a determined trajectory.

**Accumulation rate** determines whether the snap window is reached. Low accumulation rate with high gate threshold produces a missed gate — the system accumulates, approaches the window, and bleeds off without crossing.

---

### Stage 3 — Snap Window

**Definition:** The phase split can no longer remain hidden inside the prior readable configuration. Conditions sufficient for gate evaluation. The configuration can no longer guarantee survival across reads. The snap may or may not fire within this window.

**Observable signatures:**
- Reads returning ambiguous or contradictory records
- Aliasing artifacts visible in sampled data
- Kurtosis crossing gaussian baseline
- Autocorrelation approaching zero
- Measurable bimodality, spectral line splitting or broadening, phase dispersion

**Key property:** The snap window is an eligibility condition, not a guarantee. Entry into the snap window does not commit the system to a snap event. The window may close without firing — this is the missed gate case (Stage 4b).

**Phase split note:** What looks like superposition or simultaneous-state behavior during the snap window is not purely a sampling artifact. The system is in genuine two-geometry coexistence. Reads are ambiguous because incompatible continuations are both present, not only because the read rate is insufficient. The aliasing and the split are both real.

---

### Stage 4a — Snap

**Definition:** Forced phase reconciliation. The split can no longer be sustained. One continuation geometry survives as the readable configuration. All others become geometrically unavailable. The prior inscription fails and a new read record begins.

**Operational definition:** The snap is the moment prior accessible alternatives become geometrically unavailable to the system within the active arc. Alternative future trajectories become inaccessible before the selected outcome becomes maximally visible. This is the commitment threshold, not the visibility threshold.

**Commitment is local, not global:** Commitment means no continuation internal to the current traversal can reach the excluded alternatives. It does not mean all future perturbations are impossible. A sufficiently strong external intervention may initiate a new RUC arc with its own accumulation phase — but that is a new arc, not a reversal of the committed one. Example: slapping a coin mid-wobble after basin capture introduces a new arc; it does not reopen the prior traversal.

**Observable signatures:**
- Discontinuous transition in the read record
- Kurtosis spike
- Spectral concentration collapse or shift
- Phase transition in substrate-specific signal
- Bimodality collapses to unimodal distribution

**Key property:** The snap fires during the accumulation/ramp-up phase, not at the peak. The snap is the reconciliation event. The peak is downstream. In brittle systems the gap between snap and peak approaches zero and they appear simultaneous. In flexible systems the gap is measurable.

**Retrocausality note:** Observers who can only see the peak will timestamp the collapse at the peak. This is a read-location artifact. The snap already fired during the accumulation phase.

---

### Stage 4b — Missed Gate

**Definition:** The snap window opens and closes without a snap event. The phase split approached reconciliation threshold and returned to a stable or depleted state without forcing resolution.

**Observable signatures:**
- Kurtosis rises toward but does not cross threshold
- Autocorrelation approaches zero then returns
- Bimodality rises then collapses back without discontinuous event
- System returns to coherence plateau or enters a lower-energy configuration
- No discontinuous transition in the read record

**Key property:** The missed gate is not a failed system. It is a system whose phase split did not reach forced reconciliation. The split closed without a winner. The system may re-enter accumulation and attempt again.

**The six-step loop:**
1. The next truth lies in the current contradiction
2. Identifying that contradiction opens the accumulation corridor
3. Accumulation may fail to reach the snap window — reset to last stable state
4. Repeated accumulation eventually reaches the window
5. Successful snap → new coherent state
6. New coherent state becomes the new coherence plateau

---

### Stage 5 — Expression Interval

**Definition:** The gap between snap and read peak. The duration during which the consequences of the reconciliation propagate through the system before the peak inscribable signal is reached.

**Observable signatures:**
- System in transition
- Signal still rising after snap event
- Prior configuration fully dissolved, new configuration not yet stable

**Key property:** Expression interval length is inverse to brittleness. Brittle systems: snap ≈ peak, near-zero gap. Flexible systems: measurable gap between snap and peak.

$$\tau_{\text{expression}} \propto \frac{1}{B}$$

Where B is brittleness as defined in FL-INV-002.

**Expression interval intervention:** Intervention during the expression interval cannot change which geometry won the reconciliation within the existing traversal. A sufficiently strong external perturbation may initiate a new RUC arc, overwrite the prior traversal, or re-open accessibility by changing boundary conditions — but that is a new arc. Within the existing arc, the expression interval is traversal inside a committed basin.

Example: catching a flipped coin at varying heights changes how many precession cycles complete before termination, selecting a different phase within an already-committed basin traversal. This is traversal truncation, not outcome selection.

---

### Stage 6 — Read Peak

**Definition:** Maximum inscribable signal. The point at which the consequence of the reconciliation is most fully captured by the read. What survives into the record.

**Observable signatures:**
- Maximum signal amplitude
- Kurtosis at or near maximum
- The measurement most observers will identify as "the event"

**Sensor modality dependence:** Different sensors may place the read peak at different locations while preserving the same ordinal snap-before-peak relation. Audio, visual, vibration, and motion sensors may each identify a different moment as peak inscribable signal for the same physical event. The ordinal invariant — snap precedes peak — holds across modalities even when the absolute peak timestamp varies.

**Key property:** The read peak is not the reconciliation. It is where the consequence of reconciliation lands. Observers who timestamp the collapse at the read peak are measuring the record of the event, not the event itself.

---

### Stage 7 — Post-Peak Resolution

**Definition:** The configuration after the read peak. Three distinct outcomes are possible and should not be conflated.

**Stage 7a — Dispersion:**
The expressed potential distributes without re-forming a stable configuration. Structure relocates rather than decays. The pieces fly. The field relaxes. Nothing equivalent to the prior configuration re-inscribes.

*Dispersion is not decay.* Decay implies deterioration from a standard. Dispersion is the reading finding no viable closure in the post-peak geometry — the expressed potential returns toward ground state.

**Stage 7b — Re-inscription (novel):**
A new stable configuration precipitates from the post-peak state. The system transitions to a new coherence plateau at a different energy level or configuration. The market finds a new regime. The system reorganizes into something not equivalent to the prior plateau.

**Stage 7c — Return Re-inscription:**
A snap occurs, threshold is crossed, prior configuration fails to survive the read — but the post-peak geometry re-inscribes a configuration equivalent or near-equivalent to the prior plateau. This is not a missed gate. The gate crossed, the discontinuous event occurred, the read record shows the transition. The reconciliation geometry simply resolved as relief, discharge, or reset rather than transition into a novel regime.

*Example: pressure relief valve — accumulation crosses threshold, valve opens, pressure discharges, system returns to stable band. The snap was real. The return is the geometric outcome of which continuation won reconciliation, not evidence that no snap occurred.*

*Note: Which outcome occurs is determined by whether the post-peak geometry contains viable closure pathways for the read to find. This is a geometry condition, not a probability statement.*

**[OPEN: Stage 7 branching conditions]** — The formal derivation of what post-peak geometry determines which branch is taken is not yet complete. This is flagged for future development.

---

## 4. Commitment vs. Visible Inscription

The snap and the read peak are not the same event. The critical distinction is:

> Many systems contain a pre-visible commitment threshold where alternative future trajectories become inaccessible before the selected outcome becomes maximally visible.

This is not merely that snap precedes peak in time. The system has geometrically closed off alternative outcomes — the phase split has reconciled — before the observer can see which outcome was selected.

**Continued motion is not unresolved state.** After the snap commits the system to a basin, remaining motion may be vigorous and visually ambiguous — but it is residual expression within an already-selected basin, not evidence that the outcome remains open. A coin may wobble violently after basin capture while already being locked to heads. Timestamping the outcome at visible final settling is a read-location error.

The operational test: *At what point do alternative future trajectories become geometrically inaccessible?* That point is the snap, regardless of when the result becomes visibly unambiguous to an observer.

---

## 5. Nested RUC Arcs

A physical process may contain multiple coupled RUC arcs operating at different timescales and closure geometries. The snap of one arc may become the accumulation source or snap-window entry condition of another.

**Structure:** Arc A and Arc B are nested when the terminal event of Arc A is a precondition or initiating perturbation for Arc B. The arcs share a boundary event but have independent accumulation dynamics, snap thresholds, and expression intervals.

**Example — Spinning quarter:**

*Arc A: Actuator-coupling arc (finger-to-coin)*
- Plateau: Quarter held flat, system at rest
- Accumulation / phase split: Grip pressure building, flick geometry loading, competing release continuations developing
- Snap: Contact breaks — coin leaves finger, one release geometry wins
- Expression interval: Initial spin, high angular velocity phase
- Read peak / dispersion: Spin establishes, coin in free traversal

*Arc B: Outcome-selection arc (heads / tails / edge)*
- Accumulation onset: Simultaneous with Arc A snap — coin in free traversal, precession geometry now the accumulation substrate
- Phase split: Energy dissipating, precession rate increasing, heads/tails/edge continuations separating
- Snap window: Late wobble phase — outcome approaching geometric inevitability
- Snap: Basin capture — face orientation becomes geometrically unavoidable
- Expression interval: Final wobbles inside committed basin
- Read peak: Maximum inscribable outcome signal — full-contact slap, first unambiguous face visibility, or vibration peak depending on sensor modality
- Post-peak: Dispersion (coin at rest)

**Key property:** The Arc A snap does not determine the Arc B outcome. It opens the Arc B accumulation corridor. The outcome geometry of Arc B is determined by the accumulated precession state at basin capture.

**Nested arc intervention:** Skilled coin handling intervenes across both arcs. Flick geometry biases Arc A, loading a preferred initial precession state into Arc B accumulation. Catch height truncates the Arc B expression interval at a selected phase within the basin traversal. Clean catch dampening prevents secondary arc initiation. These are three distinct stage interventions in two coupled arcs.

---

## 6. Coarse-Graining Warning

RUC stage assignment depends on what configuration is being read. Different observables may move in opposite directions across the same transition.

**The two-layer problem:**

| Layer | Behavior across snap |
|---|---|
| Macroscopic outcome accessibility | Decreases after basin capture — fewer futures available |
| Thermodynamic entropy of environment | Increases through dissipation — standard second-law behavior |

These are different reads under different coarse-grainings. Both are true simultaneously. They are not in contradiction — they are measuring different things.

**Entropy is downstream bookkeeping.** Thermodynamic entropy is a record of transition geometry, not a driver of it. The failure mode to avoid: sliding from *entropy measures accessible states* into *entropy causes the collapse*. The collapse geometry determines which states become accessible. Entropy is the count afterward.

---

## 7. Stage Summary Table

| Stage | Name | What the read captures |
|---|---|---|
| 1 | Coherence plateau | Same record read after read. One dominant continuation. No phase split. |
| 2 | Accumulation | Phase split begins. Reads returning slightly different values. Contradiction building but configuration still survives. |
| 3 | Snap window | Split no longer hidden. Reads ambiguous. Genuine two-geometry coexistence. Gate eligible. |
| 4a | Snap | Forced phase reconciliation. One geometry survives. Alternatives become geometrically inaccessible. |
| 4b | Missed gate | Split closes without reconciliation threshold crossing. System returns to plateau or depleted state. |
| 5 | Expression interval | Gap between snap and peak. Traversal inside committed basin. Consequence propagating. |
| 6 | Read peak | Maximum inscribable signal. Sensor-modality dependent. Snap-before-peak ordinal invariant holds across modalities. |
| 7a | Dispersion | Expressed potential distributes. No new stable configuration. |
| 7b | Re-inscription (novel) | New stable configuration precipitates. New coherence plateau at different energy/configuration. |
| 7c | Return re-inscription | Snap occurred, threshold crossed, but post-peak geometry resolves near prior plateau. Not a missed gate. |

---

## 8. Brittleness and Arc Shape

Brittleness (B, as defined in FL-INV-002) determines the shape of the arc across stages 4a through 6.

| Brittleness | Arc shape |
|---|---|
| High (rock, glass) | Snap ≈ peak. Near-zero expression interval. Dispersion immediate. |
| Medium (stick, market) | Measurable expression interval. Peak is downstream of snap. |
| Low (baseball, QPU signal) | Long expression interval. Peak is well separated from snap. |
| Near-miss | Accumulation reaches window, snap does not fire. Missed gate. Bleeds back. |

---

## 9. Cross-Domain Correspondence Table

*Mode B. Observational. Does not modify the formalization above.*

| System | Plateau | Accumulation / Phase Split | Snap | Expression interval | Read peak |
|---|---|---|---|---|---|
| Baseball throw | Held in hand | Windup, arm acceleration, release geometry splitting | Release point | Flight arc | Apex |
| Stick under load | Resting | Bending, stress buildup, intact/fracture continuations separating | Fracture | Pieces in motion | Maximum displacement |
| Diesel runaway | Idle | RPM climbing, fuel accumulating | Threshold crossing | Expanding combustion | Explosion peak |
| Market transition | Stable regime | Volatility building, regime continuations diverging | Regime break | Price discovery | New equilibrium or crash |
| QPU Q23 (March 2026) | 100ns–8µs stable | Kurtosis rising, autocorrelation → 0 | ~29µs zero-crossing | 29µs → 97,860ns | 97,860ns kurtosis peak |
| Boiling milk | Cold stable surface | Subsurface heating, skin forming, rupture/hold continuations splitting | Surface rupture | Steam release, overflow | Maximum boilover |
| Combustion knock | Normal flame travel | End-gas heating, detonation/no-detonation split | Auto-ignition threshold | Pressure wave | Peak cylinder pressure |
| Magnetic field lines | Stable topology | Stress accumulation, topology split | Reconnection event | Wave propagation | Maximum field reorganization |
| Spinning quarter (Arc A) | Held flat on table | Grip loading, release geometry splitting | Finger release | High-spin free traversal | Spin establishes |
| Spinning quarter (Arc B) | High-spin plateau | Precession increasing, basin continuations separating | Basin capture | Final wobbles in committed basin | Full contact / first unambiguous face (modality dependent) |
| Pressure relief system | Sealed stable pressure | Accumulation, sealed/relief continuations splitting | Relief threshold crossing | Pressure discharge | Return to stable band (Stage 7c) |
| Glass under vibration | Intact stable | Stress building, intact/shatter continuations | Below threshold: missed gate. Above: fracture snap | Fracture propagation | Maximum displacement / shatter |

---

## 10. Detection Notes

RUC validation should begin with shape-agnostic transition detection, not waveform template matching. Detection should find transition structure blind and label stages after the fact.

**Candidate blind detection metrics:**
- Rolling mean, variance, kurtosis
- Rolling autocorrelation
- Rolling spectral entropy / spectral concentration
- Rolling prediction error
- Rolling compression ratio
- Adjacent-window KL divergence
- Adjacent-window Wasserstein distance
- Change-point score
- Rolling bimodality coefficient
- Mixture-model split score
- Phase dispersion
- Prediction ensemble divergence
- Spectral line splitting or broadening

**Detection target:** Find where the local rule stops compressing the next window, and where a single-distribution model fails and a two-distribution model fits better. The second signal is the phase split signature — one readable configuration becoming two or more incompatible continuations before reconciling into one surviving read.

**Test ordinal invariants first.** Do not hunt universal ratios globally. First test: does the inferred snap marker precede the read peak across domain-independent systems? Second test: does bimodality or phase divergence precede the snap? Ratio invariants, if they exist, emerge within bounded substrate families under controlled conditions.

---

## 11. Falsification Conditions

This vocabulary formalization fails if any of the following are demonstrated:

- Snap events are shown to concentrate at the read peak rather than during accumulation, across domain-independent systems
- The expression interval is shown to be zero for all system types regardless of brittleness
- Missed gate cannot be distinguished from plateau in any measurable domain
- Stage 7 dispersion, re-inscription, and return re-inscription are shown to be identical outcomes under equivalent post-peak geometries
- Commitment threshold is shown not to be distinguishable from the read peak under sufficiently resolved measurement across domain-independent systems
- Nested arc structure is shown to be a special case with no domain-general instances
- Phase split signatures (bimodality, spectral broadening, phase divergence) are shown to be absent during accumulation across domain-independent systems

---

## 12. Open Items

The following require resolution before this document reaches canonical status:

1. **Stage 7 branching conditions** — formal derivation of what geometry determines dispersion vs. novel re-inscription vs. return re-inscription
2. **Y-axis label** — what is the universal observable being tracked across all domains? Candidate: *closure accessibility* — the read's capacity to return a stable record. Needs domain-agnostic definition.
3. **Generalized simulation** — standalone Python sim producing arc_overview, brittleness_families, snap_timing_histogram, and expression_interval_scatter charts from domain-agnostic parameters; should also produce phase-split bimodality signature
4. **Snap window lower bound** — at what accumulation level does the window open? Currently defined qualitatively. Needs formal condition tied to FL-INV-002 brittleness metric.
5. **Nested arc coupling formalization** — under what conditions does one arc's snap become another arc's accumulation onset? What determines coupling strength and arc independence?
6. **Quarter experiment** — high-speed video + audio/vibration instrumentation to empirically identify finger-release snap, destabilization onset, basin-capture moment, visible final flop, and residual settling as separable labeled events. Primary test: does basin capture precede visible final settling?
7. **Phase split metric formalization** — which detection metric best identifies the split onset, and does split onset reliably precede the snap window across substrates?

---

## Appendix A — Research Notes (Personal / Working)

*These items are not part of the formal RUC vocabulary. They are working hypotheses and open research directions that may eventually produce standalone papers or be incorporated into later FL documents. They are included here for completeness and to account for anomalies the formal grammar must eventually address.*

---

### A.1 — Superposition at Scale

RUC proposes that superposition may be the quantum-domain formalization of a broader phase-split/reconciliation grammar. In quantum systems this appears as formal superposition and measurement collapse. In macroscopic systems it appears as basin splitting, unstable continuation geometry, and commitment-before-peak.

The relevant boundary is not assumed to be scale itself but the system's capacity to sustain unresolved phase continuations across reads. The 2025 Nobel Prize in Physics (macroscopic quantum tunneling and energy quantization in engineered circuits) demonstrates that scale boundaries are not ontological — they are coherence/decoherence boundaries that shift with substrate and measurement conditions.

The research hypothesis: superposition is not the exception — it is the microscopic named case of phase-split geometry before reconciliation. The RUC grammar describes the same process at any scale where a system can sustain incompatible continuation geometries across successive reads before forced reconciliation.

This is proposed as a testable research hypothesis, not a claimed equivalence. Discrimination from ordinary dissipative basin-capture dynamics requires demonstrating ordinal invariants and phase-split signatures that are not fully explained by classical energy dissipation models alone.

---

### A.2 — Mandela Effect as Read-Location Artifact

Under RUC phase-split framing, Mandela-effect-like residues may be downstream mismatch artifacts of a phase-split/reconciliation event at scale, where not all observers couple identically through the snap.

**Proposed mechanism:**
- A large-scale system develops a phase split — two incompatible continuation geometries coexist
- The snap forces reconciliation; one geometry becomes the dominant readable configuration
- Observers who inscribed during the split window captured a real geometric state — but one that did not survive reconciliation
- Their inscription persists as a mismatch against the post-reconciliation record

This is not memory error. It is a read-location artifact — the observer read against a real geometry that lost the reconciliation. The specificity and coherence of Mandela-effect memories is explained: they were genuine reads, not confabulation.

**Open research questions:**

1. What is the substrate of the phase split in large-scale Mandela-effect cases?
2. What determines which records reconcile and which retain the pre-reconciliation geometry?
3. What determines which observers couple to the losing geometry during the split window — coupling path, geography, attention modality, medium, timing?
4. Does the snap leave sensor-detectable traces in contemporaneous records (anomalies, measurement discontinuities, correlated mismatch clusters)?
5. Is there a detectable ramp-up signature before large shared mismatch reports emerge?
6. Are mismatches clustered by coupling path, geography, attention, medium, or timing — and does that clustering pattern discriminate between RUC-based and memory-error explanations?

Question 3 is the most novel: different observers may couple to the split differently based on something about their read modality, not randomly. If mismatches cluster by attention or medium rather than geography or timing, that would be a strong discriminator.

**Note:** This hypothesis is not included in formal RUC papers. It is held here as a working account of a class of anomalies the framework should eventually address.

---

*Morality Inc. | Field-Logic Working Series*
*Consistent with: FL-INV-002 (Precipitation Intentionality and Brittleness), Phase Mechanics, Reading as Inscription, Geometry as Inscription, Boundary Conditions at Measurement Extremes, The Closure Axis.*
