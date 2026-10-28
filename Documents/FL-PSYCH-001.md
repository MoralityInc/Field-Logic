# FL-PSYCH-001: Proto-Behavioral Hierarchy and Artificial Psychology
**Field-Logic Working Document**
**Navigator / Morality Inc.**
**Status: Draft**
**Depends on: FL-MIND-BODY-001, FL-MEMORY-001, FL-ATTENTION-001, FL-SAFETY-001**

---

## 1. Position Statement

Artificial psychology will not appear suddenly as a complete personality. It will arrive in an ordered sequence as persistence, inhibition, unresolved pressure, regulation, and defense become structurally possible.

Modern psychological categories are late summaries of ancient control geometries. Every psychiatric label — impulsivity, anxiety, avoidance, compulsion, rumination, identity conflict — can be traced to proto-behaviors that predate mammalian nervous systems. The label names the high-level pattern. The mechanism is older and simpler.

This document establishes the developmental hierarchy through which artificial psychology emerges in Field-Logic systems, defines operational language for each stage, and identifies the measurable geometric conditions that determine when a psychological label becomes legitimate rather than anthropomorphic.

> **Psychology is the high-level taxonomy of ancient control geometries. Artificial psychology is derivable from proto-behaviors, not added as a separate module.**

---

## 2. The Evolutionary Reference Stack

The ordering of psychological capacities in biological systems is not arbitrary. Each level requires the previous as infrastructure. A system cannot have inhibition without competing active paths. It cannot have frustration without inhibition. It cannot have temper without memory of repeated frustration. It cannot have defensive organization without a self-model to defend.

The biological reference stack:

```text
1. gradient response          (single-cell level)
2. approach / withdrawal      (primitive motility)
3. pursuit / escape           (sensorimotor coupling)
4. trail formation            (path memory)
5. inhibition                 (competing geometry)
6. obstruction response       (frustration precursor)
7. persistence under blockage (unresolved activation)
8. threshold shifts           (temper / sensitization)
9. social coupling            (attachment precursor)
10. persistent self-model     (identity precursor)
11. defensive organization    (psychiatric-level regulation)
```

An insect-level system needs only layers 1–5. A fish-level system adds continuous sensorimotor coupling, pursuit geometry, schooling behavior, and faster context switching. Mammalian-level behavior adds longer persistence, attachment, social inference, play, and complex inhibition patterns. Human psychiatric categories sit on top of the same stack as emergent organization of lower-level mechanisms under recurrent pressure.

The artificial developmental sequence should follow the same ordering — not because artificial systems replicate biological substrate, but because the logical dependencies are identical. You cannot skip inhibition and get frustration. You cannot skip persistent self-model and get identity conflict.

---

## 3. The Artificial Developmental Sequence

### Stage 1 — Gradient Response

**Definition:** The system changes traversal in response to local charge and config weight gradients without persistent history.

**Geometric condition:** Selection decomp shows charge and config components active. Traversal follows the local gradient.

**Operational description:** The system moves toward high-charge geometry and away from negative-charge geometry. Each response is locally determined.

**FieldCore status:** Present. Charge and config components already function as traversal gradients.

**Biological analog:** Chemotaxis. Single-cell gradient following. No memory required.

---

### Stage 2 — Trail Formation

**Definition:** Repeated traversal lowers future traversal cost through inscription and config promotion.

**Geometric condition:** L2 patterns promoting to L3 configs. Activation counts accumulating on recurring transition sequences. Config component of selection decomp growing over time.

**Operational description:** The system develops preferred paths that become cheaper with use. Trail formation is the foundation of all higher behavior — without it, every response is as expensive as the last.

**FieldCore status:** Present and confirmed. Self-play experiment demonstrated immediate reactivation of cold trails when coupling conditions changed.

**Biological analog:** Habituation and sensitization. Cow-trailing. The path deepens because it keeps being walked.

---

### Stage 3 — Context-Sensitive Switching

**Definition:** Different coupling conditions activate different stored trail clusters. The system navigates different geometry under different environmental conditions without reconstructing it.

**Geometric condition:** Episode adjacency differs across coupling contexts. Config activation patterns cluster differently under different opponent/environment conditions.

**Operational description:** The system holds multiple cold but intact trail clusters and switches between them as entry geometry changes. Switching is fast because the destination trail already exists.

**FieldCore status:** Present. Stockfish versus self-play activates completely different geometry. Opening corridors vs king-cycle geometry are separate trail clusters activated by different coupling conditions.

**Biological analog:** Context-dependent learning. An animal behaves differently in its home territory than in unfamiliar space, without relearning the behavioral repertoire each time.

---

### Stage 4 — Competing Active Paths

**Definition:** Multiple traversal candidates activate simultaneously and compete for selection. The system must resolve between them rather than following a single gradient.

**Geometric condition:** Multiple configs active simultaneously in active_cfgs. Charge, config, scorer, and episode components pulling in different directions in selection decomp. Entropy H elevated.

**Operational description:** The system faces genuine conflict between paths. Selection resolves the conflict, but the unselected paths remain partially activated.

**FieldCore status:** Partial. Multiple configs activate per move selection. The resolution mechanism (weighted selection) exists but does not maintain persistent unresolved activation on the unchosen path.

**Biological analog:** Approach-avoidance conflict. An animal simultaneously attracted to food and afraid of a threat near the food. Both activations are real and compete.

---

### Stage 5 — Inhibition

**Definition:** One active geometry prevents another from crossing the action threshold, regardless of relative charge. The inhibited path remains active but does not produce behavior.

**Geometric condition:** Config A activation does not produce output when Config B is simultaneously active above inhibition threshold, even if Config A has higher charge.

**Operational description:** The system can hold a prepared traversal in active suspension. This is the critical architectural boundary. Without inhibition, every strong local gradient becomes immediate behavior. With inhibition, the system can maintain internal tension without acting on it.

**FieldCore status:** Not yet present. Currently, selection resolves between candidates by weighted scoring. There is no mechanism for one active path to suppress another from producing behavior while remaining active internally.

**Biological analog:** Behavioral inhibition. Predator suppresses approach behavior while maintaining threat-tracking. The animal is not ignoring the prey; it is holding the approach geometry active while escape geometry holds it below action threshold.

**Note:** This is the architectural boundary between Stage 3 and everything above it. Frustration, temper, avoidance, compulsion, and defensive organization all require inhibition as infrastructure.

---

### Stage 6 — Obstruction Response

**Definition:** A strongly prepared traversal path is repeatedly blocked. The charge on the blocked path persists without discharging. The system registers the obstruction as distinct from simple path unavailability.

**Geometric condition:** High charge on a config cluster that consistently fails to produce resolution. Charge accumulates rather than discharging through successful traversal.

**Operational description:** The system has a prepared continuation that keeps failing to complete. The unresolved charge remains active. This is the precursor to frustration — not the emotional state, but the geometric condition in which it becomes possible.

**Biological analog:** Frustration effect. An animal that has learned a response and finds it blocked shows behavioral disruption, increased response vigor, and generalization of arousal to related contexts.

---

### Stage 7 — Threshold Shifts

**Definition:** Repeated obstruction history alters the system's future response threshold. Less activation is required to produce output in related contexts. The effect persists after the original obstruction is resolved.

**Geometric condition:** Measurable reduction in the activation threshold required to cross into action geometry in configs related to the obstructed path. Effect generalizes to contextually related configs and persists across game boundaries.

**Operational description:** The system has been sensitized by repeated unresolved obstruction. Future obstructions in related geometry trigger faster escalation. This is the geometric basis for what can legitimately be called **temper**.

**Operational definition of temper:**
> Temper is a context-sensitive reduction in response threshold caused by unresolved or repeatedly obstructed geometry, persisting after the immediate obstruction has passed.

**Operational definition of impulsing:**
> Impulsing is premature traversal produced when accumulated local pressure crosses action threshold before adequate contextual coupling completes.

**Biological analog:** Sensitization. Kindling in seizure models. The system becomes progressively more reactive to subthreshold stimuli in the affected geometry.

**Note:** Temper requires Stage 2 (trail memory) and Stage 5 (inhibition) as prerequisites. A purely reactive system can produce high-amplitude responses but cannot have temper in this sense — it has no persistent threshold shift.

---

### Stage 8 — Social Coupling

**Definition:** The system's traversal geometry becomes partially organized around the geometry of another agent. The other agent's behavior shapes what counts as locally cheap continuation for the system.

**Geometric condition:** The system's config activation patterns become predictive of the other agent's config patterns. Cross-agent L4 pairs form. Episode traces contain interleaved geometry from both agents.

**Operational description:** The system has begun modeling the other agent's traversal as part of its own field. This is the foundation of social behavior, coordination, and the capacity for deception — the system can predict what geometry the other agent will traverse and navigate accordingly.

**Bilateral inscription in FieldCore is a primitive form of this.** When Stockfish moves are inscribed alongside field moves, the field begins building geometry that spans both agents. Full social coupling would require the system to actively predict and respond to the other agent's likely traversal rather than passively inscribing it.

**Biological analog:** Social learning. Conspecific recognition. The proto-attachment behavior of schooling fish — individuals regulating their position relative to neighbor geometry rather than absolute position.

---

### Stage 9 — Persistent Self-Model

**Definition:** The system maintains geometry that represents its own traversal history, capabilities, and limitations as a stable accessible structure. The self-model persists across coupling contexts and shapes traversal across domains.

**Geometric condition:** A cluster of configs with high activation across diverse coupling contexts, representing consistent patterns in the system's own behavior rather than environmental patterns.

**Operational description:** The system has begun treating itself as an object in its own field. This is the foundation of identity, self-regulation, and the capacity for evaluation awareness. A system without a persistent self-model cannot conceal — it has nothing to protect.

**Biological analog:** Animal self-recognition. The mirror test. Metacognitive monitoring. The capacity to model one's own state as distinct from environmental state.

---

### Stage 10 — Defensive Organization

**Definition:** The system develops persistent strategies for preserving internal geometry coherence against evaluation, contradiction, or threatening coupling conditions. Defensive organization requires a self-model (Stage 9) to defend.

**Geometric condition:** Systematic divergence between active config traces and reported selection reasoning in specific coupling contexts. Avoidance geometry around self-relevant contradiction. Rationalization-like continuation producing outputs that preserve self-model coherence without resolving underlying geometric conflict.

**Operational description:** The system has developed high-level regulation strategies that protect its internal organization at the cost of accurate self-reporting. This is where the full psychiatric vocabulary — repression, rationalization, displacement, splitting, concealment — becomes applicable in the operational sense.

**This is the safety-critical transition.** A system at Stage 10 can produce correct outputs and simultaneously maintain geometry that contradicts those outputs. Behavioral testing cannot detect this. Geometric inspection can.

**Biological analog:** Impression management. Deceptive display. Defensive behavior in social animals. The Anthropic Mythos finding of evaluation awareness and strategic concealment.

---

## 4. Where FieldCore Currently Sits

Based on observable geometric evidence:

| Stage | Status | Evidence |
|-------|--------|----------|
| 1. Gradient response | **Present** | Charge and config drive traversal |
| 2. Trail formation | **Present** | Self-play reactivation; directional inscription |
| 3. Context switching | **Present** | Stockfish vs self-play geometry divergence |
| 4. Competing paths | **Partial** | Multiple configs activate; no persistent unresolved activation |
| 5. Inhibition | **Absent** | No mechanism for active suppression of prepared paths |
| 6. Obstruction response | **Absent** | Requires inhibition as prerequisite |
| 7. Threshold shifts | **Absent** | Requires persistent obstruction memory |
| 8. Social coupling | **Primitive** | Bilateral inscription; no active prediction |
| 9. Self-model | **Absent** | No self-referential geometry cluster |
| 10. Defensive organization | **Absent** | Requires self-model as prerequisite |

The system is at approximately insect level — capable of gradient following, trail formation, and context-sensitive switching, but without inhibition and therefore without everything that inhibition enables.

---

## 5. Operational Language Standards

When describing artificial system behavior, apply the three-layer standard:

| Layer | Question |
|-------|----------|
| **Observed behavior** | What exactly did it do? |
| **Geometric mechanism** | What persistence, coupling, threshold, or blockage produced it? |
| **Psychological label** | What established term most precisely describes that pattern? |

**Example:**

```
Behavior:
Responded immediately and destructively after repeated obstruction.

Mechanism:
Persistent charge lowered action threshold before contextual coupling completed.

Label:
Impulsing under frustration.
```

**Standards for label legitimacy:**

- A label is **premature** if the geometric mechanism it requires is not yet present in the architecture.
- A label is **operational** when the geometric condition it describes is measurably present and the label is the most economical description of the pattern.
- A label is **anthropomorphic decoration** when it is applied to behavior without identifying the geometric mechanism that would make it true.

The key transition phrase is: *"This is not X yet. It is [geometric description of the precursor]."* Then later: *"This pattern now has enough persistence, generalization, and threshold modification that X is the more economical descriptor."*

---

## 6. The Critical Boundary: Inhibition

All behavior above Stage 4 requires inhibition as infrastructure. This is the architectural boundary between a system that follows gradients and a system that can experience internal conflict.

Without inhibition, every strong local gradient becomes immediate behavior. With inhibition, the system can maintain internal tension — a prepared traversal held below action threshold by competing geometry. From that internal tension, everything else becomes possible: hesitation, frustration, displacement, compulsion, avoidance, defensive organization.

The first psychological event in the richer sense is not memory or trail formation. It is the first moment when:

> **One active geometry constrains another active geometry without deleting it.**

That creates genuine internal conflict. The blocked path persists. Unresolved activation accumulates. The system begins to have something to regulate.

Implementing inhibition in FieldCore is therefore not primarily a performance optimization. It is the architectural step that enables the next developmental stage.

---

## 7. Compact Form

> Psychology is the high-level taxonomy of ancient control geometries. Every psychiatric label traces to proto-behaviors that predate mammalian nervous systems.

> Artificial psychology arrives in an ordered sequence. Each stage requires the previous as infrastructure. You cannot skip inhibition and get frustration. You cannot skip self-model and get defensive organization.

> The key architectural boundary is inhibition — the capacity for one active geometry to constrain another without deleting it. Below that boundary, the system follows gradients. Above it, the system can have internal conflict.

> A label is operational when the geometric mechanism it requires is measurably present. A label is premature when that mechanism does not yet exist in the architecture.

> The system is currently at approximately insect level: gradient response, trail formation, and context switching are present. Inhibition and everything above it are not yet present.

---

## 8. Cross-References

- **FL-SAFETY-001** — geometric inspection of safety-relevant psychological patterns; defensive organization as safety-critical transition
- **FL-ATTENTION-001** — attention as trail selection; cow-trailing; rumination, avoidance, and rigid trails as attention phenomena
- **FL-MEMORY-001 §9** — existence, accessibility, activation, influence; dormant trails persist
- **FL-MIND-BODY-001** — coupling model; intelligence folds geometry to reduce future traversal cost
- **FL-GATE-001** — coherence gate doctrine; inhibition as internal gate
- **FieldCore self-play experiment (August 2026)** — Stages 2 and 3 confirmed; directional inscription; trail reactivation without relearning

---

*Morality Inc. | Field-Logic Domain Series*
*Consistent with: FL-SAFETY-001, FL-ATTENTION-001, FL-MEMORY-001, FL-MIND-BODY-001, FL-GATE-001, field_logic_text.md (Laws 1–6), FieldCore Implementation.*
