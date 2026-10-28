# FL Invariant: Precipitation Intentionality and Brittleness

**Document ID:** FL-INV-002  
**Framework:** Field-Logic (FL) — Pre-Domain  
**Mode:** A (Formal)  
**Status:** Canonical  
**Author:** Jamie L. Thomas / Morality Inc.

---

## 1. Scope

This document defines the intentionality classification of precipitation events, derives brittleness as a structural consequence of that classification, and states the conditions under which brittleness is reducible.

Precipitation is the appearance of a stable output O as a consequence of field F crossing a closure threshold. This document does not define precipitation. It characterizes the relationship between the constructing agent and F, and the structural consequences of that relationship for O.

---

## 2. Definitions

**Field (F):** The configuration space whose geometry determines whether O precipitates.

**Output (O):** The precipitate. O is entailed by F. O is not specified independently of F.

**Intentional precipitation:** F is deliberately constructed by an agent with knowledge that O is entailed by F.

**Unintentional precipitation:** F is not deliberately constructed. O appears as a consequence of F crossing threshold without agent construction or knowledge of the viable region.

**Brittleness (B):** The susceptibility of O to collapse under perturbation of F. B is a property of the agent's relationship to F, not a property of O.

**Viable region:** The subset of F-configurations that yield O.

---

## 3. Entailment Constraint

In all precipitation cases, intentional or unintentional:

- O is entailed by F
- O is not directly specified
- The agent's relationship to O is always indirect, mediated by F

Direct construction of O is not precipitation. If O is specified independently of F, the mechanism is construction, not precipitation. The two are mutually exclusive.

---

## 4. Intentionality Classification

| Level | Intentional case | Unintentional case |
|---|---|---|
| F construction | Deliberate | Absent or unknown |
| Knowledge of viable region | Present or obtainable | Absent |
| O ownership | Indirect via F | None |
| Failure mode visibility | Accessible | Hidden |

---

## 5. Brittleness

### 5.1 Definition

$$B \propto \frac{1}{\text{vol}(F \mid O)}$$

Where $\text{vol}(F \mid O)$ is the measure of F-configurations that yield O. Brittleness increases as the viable region narrows.

### 5.2 Sensitivity

$$S_i = \left|\frac{\partial O}{\partial F_i}\right|$$

$S_i$ is large when small changes in F-variable $i$ collapse or flip O. High sensitivity is a component of high brittleness.

### 5.3 Hysteresis

When the threshold for entering an O-yielding state differs from the threshold for leaving it, hysteresis is present. Absence of hysteresis produces flickering at the boundary.

### 5.4 Structural Consequences of Unintentional Precipitation

Unintentional precipitation produces the following observable properties, each a consequence of unknown viable region geometry:

- O appears in a narrow region of F-space
- Onset is discontinuous: no O, then O, then no O
- Small F-perturbations collapse O
- The same F cannot be reproduced by unguided sampling
- Adjacent F-configurations may precipitate competing outputs O′
- O collapses when F relaxes without active maintenance

These properties are not independent. They are consequences of operating at an unknown basin boundary.

### 5.5 Brittleness in Intentional Precipitation

Intentional precipitation does not eliminate brittleness. A deliberately constructed F with an incompletely characterized viable region retains high B. The distinction is that the agent has access to the load-bearing variables of F and can reduce B by widening the viable region. This access is structurally unavailable in the unintentional case.

---

## 6. Brittleness Reduction

Brittleness is reduced by characterizing F, not by targeting O. The following operations reduce B:

- Identification of dominant F-variables: those with highest $S_i$
- Identification of invariants: F-features present across all O-yielding configurations
- Boundary mapping: recording where O ceases as F-variables change
- Weak coupling identification: signals that track F when O is not present
- Attractor separation: distinguishing F-regions that yield O from those that yield O′

Each operation expands the agent's knowledge of the viable region. B decreases as viable region geometry becomes characterized.

---

## 7. Pre-Domain Status

This invariant is not domain-specific. The relationship between F, viable region, O, and brittleness holds wherever precipitation is the operative mechanism. Domain-specific substrate constraints determine the values of B, $S_i$, and viable region geometry. They do not alter the invariant structure.

FL operates as the source domain from which domain-specific precipitation descriptions are derived. Domain models are instances of this invariant under specific substrate constraints.

---

## 8. Falsification Conditions

This invariant fails if any of the following are demonstrated:

- O is precipitated without a field configuration: entailment constraint violated
- Brittleness is demonstrated to be a property of O independent of the agent's relationship to F
- The viable region is demonstrated to be irreducible by any F-characterization procedure
- Intentional and unintentional precipitation are demonstrated to produce identical brittleness distributions under equivalent F-geometries

---

*Morality Inc. | Field-Logic Invariant Series*

---

---

## Appendix: Domain Catalog

*Mode B. This section is observational and speculative. It does not modify the formalization above. It maps the invariant across domains as a working reference — some entries established, some under active investigation, some speculative.*

---

### A1. Rain

Atmospheric water vapor reaches saturation (F crosses threshold). Droplets nucleate around particulate seeds and fall out as rain. The water was already there. The rain is what the field does when conditions close. Classic low-intentionality, high-volume precipitation — nature sampling F continuously until O appears.

---

### A2. Crystal Formation

Supersaturated solution crosses a threshold; crystalline structure precipitates. The geometry of the crystal (lattice, facets, symmetry) is not specified anywhere — it is entailed by the molecular field constraints. Controlled growth is intentional precipitation: the practitioner manages F (temperature, purity, seed crystal) and gets reproducible, low-B output. Uncontrolled growth is brittle: wrong conditions yield polycrystalline mush or nothing.

---

### A3. Matter (Cosmological)

Post-Big Bang field conditions precipitate particles via symmetry breaking. The particles are not placed; they fall out when the field cools through threshold. Mass, charge, spin — these are residues of closure events in the early field. This is precipitation at the most fundamental known scale.

---

### A4. Chemical Precipitation (General)

The textbook case. Ions in solution cross solubility thresholds; insoluble compound falls out. The precipitate's form is entailed by the chemistry of F, not specified by the experimenter. Intentional in analytical chemistry (controlled conditions, known thresholds); unintentional in corrosion, scale buildup, biological mineralization.

---

### A5. Fusion Plasmoids

Discrete stable plasma structures that precipitate during fusion confinement events. The plasma field under sufficient pressure and EM conditions crosses a closure threshold and drops a localized, coherent object. Currently treated as a disruption (undesirable unintentional precipitation). May be reframeable as intentional if F can be shaped to yield stable, controlled plasmoid output.

---

### A6. Atmospheric Plasmoids (Active Investigation)

Hypothesis: under sufficient atmospheric EM and pressure conditions, the air itself can precipitate a stable plasma structure — no external object required. Candidate events: Tunguska (1908), and a set of recent events under ongoing study. If real, these are high-B unintentional precipitation: narrow window, one-shot, no repeat at the same site, short-lived. The field (atmospheric EM state) is the cause; the plasmoid is the residue. The absence of a recovered object is not evidence against the event — it is consistent with a precipitate that dissipates when F relaxes.

---

### A7. UAP (Speculative)

Some subset of unidentified aerial phenomena may be field-precipitated structures rather than constructed craft. The distinguishing signatures would be: appearance correlated with local EM/atmospheric conditions, no detectable propulsion, abrupt onset and cessation, inconsistent radar return (structure is not solid in the conventional sense). This is high speculation but consistent with the invariant — if F can precipitate stable plasma structures in fusion and possibly in the atmosphere, the same mechanism at larger scale is not ruled out.

---

### A8. Intentional Coding (FL Practice)

The practitioner constructs F (architecture, constraints, field equations) without directly specifying O. O precipitates as a consequence of F's geometry. Brittleness is low when the practitioner understands which variables in F are load-bearing. This is the domain where intentional vs. unintentional precipitation is most directly under the practitioner's control.

---

### A9. The FL AI Model (Upcoming)

The most aggressive engineered instance: a model with no hardcoded primitive. The representational structure — the thing that would normally be a hand-specified token, feature, or basis — is itself the target precipitate. F is constructed such that the primitive emerges from field conditions rather than being seeded. If successful, this would be intentional precipitation of the generative substrate itself, not just of outputs from a fixed substrate.

---

*Domain catalog is a living document. Entries move between speculative and established as evidence accumulates.*
