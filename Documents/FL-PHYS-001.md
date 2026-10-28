# FL-PHYS-001: Physical Substrate Participation
**Field-Logic Working Document**
**Navigator / Morality Inc.**
**Status: Draft**
**Depends on: FL-MEAS-001, FL-SENS-001**

---

## 1. Purpose

This document derives the physical requirements for a sensing substrate that participates in coupled field geometry rather than observing it from outside. Where FL-SENS-001 defines how resolution propagates through a substrate in general terms, this document defines what a physical substrate must be in order to instantiate those mechanics — specifically, how material structure, impedance geometry, and continuous analog signal preservation produce a sensing body that is part of the field computation it reads.

---

## 2. Derivation from FL-SENS-001

FL-SENS-001 establishes that the inscription substrate is not passive (S2), that overwrite cost is the physical carrier of prior interaction history, and that resolution emerges from the dynamics of proposal, evaluation, and acceptance or refusal. This document specifies what that substrate looks like when constructed from physical materials.

The bridge between the two documents is the impedance field. Impedance is overwrite cost made physical. A region of high impedance resists inscription — it deflects, redirects, and refuses in exactly the sense S4 describes. A region of low impedance accepts readily. Surface deformation changes the local impedance continuously, which means the substrate is updating its own overwrite cost map in real time as interaction proceeds.

Phase coherence is the physical instantiation of FL-MEAS-001 M6 — the two-output read. Phase shift carries the residue. Magnitude carries the projection. A system that discards phase and retains only magnitude is throwing away half the read event at the hardware layer before any software decision is made.

---

## 3. Core Axioms

**P1 — A sensor is constrained geometry, not a boundary observer.**
A sensor is not placed at a boundary to read what crosses it. A sensor is itself a constrained geometric object already participating in the coupled field. Its shape, material, impedance distribution, and accumulated history are a selective reduction of full-field coupling — a constrained aperture of field participation. The click occurs not because the field hits the sensor, but because the field process reads the relation between the sensor's geometry and the target geometry and selects along a coherence gradient. Physical substrate design determines how constrained that aperture is and which coherence gradients it can resolve.

**P2 — Impedance is overwrite cost made physical.**
The resistance of a material region to change in its field state is its overwrite cost in physical form. High impedance regions resist inscription and redirect interaction. Low impedance regions accept readily. The spatial distribution of impedance across the substrate is the physical map of accumulated interaction history.

**P3 — Deformation is inscription.**
When the substrate deforms, it is not merely transmitting a signal to a sensor — it is writing to itself. The geometry of the deformation changes the impedance field, which changes what the next interaction can resolve. The substrate carries memory of contact in its current physical state.

**P4 — Phase must be preserved at the hardware layer.**
Early conversion to digital magnitude values destroys the residue before it can be characterized. Phase shift encodes the coupling geometry, boundary conditions, and interaction history that FL-MEAS-001 identifies as first-class structure. Any architecture that discards phase at the analog-to-digital boundary is implementing a read policy that treats residue as waste — by hardware design.

**P5 — Resolution is a coherence property, not a density property.**
Adding more discrete sensors increases coverage but does not increase resolution in the FL sense. Resolution increases when more oscillatory channels can be held in stable comparative relation. Coherence is the limiting resource, not hardware count.

---

## 4. Physical Substrate Requirements

A physical substrate that instantiates FL-SENS-001 mechanics must satisfy the following requirements.

**Continuous impedance field** — the sensing surface must form a spatially continuous impedance structure rather than a discrete array of sensor points. Continuity ensures that deformation at any location produces a field change that propagates to adjacent regions, enabling the coupled geometry that M1 requires.

**Analog interference preservation** — the substrate must maintain continuous analog signals through the sensing layer. The interference pattern produced by deformation across the impedance field is the primary signal. Digitizing magnitude before phase comparison is premature and destructive.

**Variable coupling geometry** — the physical arrangement must allow deformation to change the effective coupling between the sensing elements and the opposing reference surface continuously rather than discretely. This produces an analog rather than threshold response and preserves the gradient structure that FL-MEAS-001 M4 identifies as the active zone.

**Decay and recovery** — the substrate must have defined relaxation characteristics. A substrate with no decay accumulates inscription indefinitely and loses sensitivity. A substrate with too-fast decay carries no history and cannot build stable overwrite cost regions. The decay rate is a design parameter, not a material accident.

---

## 5. Signal Architecture

**Reference surface** — a conductive or field-coherent sublayer forms the opposing reference. This is the stable term in the impedance comparison. Its geometry defines the baseline coupling state.

**Variable path elements** — wires, filaments, or field-coupled structures run through the substrate material with uninsulated or partially coupled tips that approach but do not make constant contact with the reference surface. Deformation changes the effective path length and coupling geometry continuously.

**Phase comparison layer** — the primary processing is comparison of phase relationships across multiple paths, not magnitude thresholding across sensor channels. The phase difference map across the substrate encodes the deformation geometry, contact history, and current coupling state simultaneously.

**Residue channel** — the phase component that does not resolve into the dominant deformation signature is the characterized residue. It carries texture, vibration, thermal gradient, and prior contact history. It is retained, not filtered.

---

## 6. Emergent Capabilities

From a substrate that satisfies the requirements above, the following capabilities emerge without explicit programming.

**Texture resolution** — fine surface features produce high-frequency phase modulation across adjacent paths. Resolution is determined by the coherence length of the oscillatory comparison, not the spacing of discrete sensors.

**Contact history** — regions of repeated contact develop elevated overwrite cost in their impedance structure. The substrate learns preferred contact zones through use, not through training data.

**Vibration and slip detection** — dynamic phase changes across the substrate surface encode relative motion between the substrate and the contacted object. Slip appears as a coherent phase front propagating across the field. Vibration appears as standing phase oscillation.

**Gradient sensing** — because the impedance field is continuous and phase is preserved, boundaries between contact and non-contact regions are gradients, not thresholds. The substrate reads the gradient directly rather than inferring it from adjacent binary sensor states.

---

## 7. Grounding in Field-Logic Laws

The physical requirements in this document are a direct instantiation of the six Field-Logic laws at the material substrate scale.

**LAW 1** — The click in a physical substrate is Law 1 at material scale. Impedance-gradient selection through the substrate's constrained geometry produces inscription events. The substrate's physical design determines which coherence gradients it can resolve and which it deflects.

**LAW 2** — The impedance distribution of the substrate is the physical M_I map. High-impedance regions are high overwrite cost — bounded structure resisting extractive pressure. Low-impedance regions are where resolution flows. The ratio of the substrate's resolve capacity to its accumulated contradiction load determines whether a click produces stable inscription or collapse.

**LAW 3** — Deformation that exceeds the substrate's resolution budget does not disappear — it accumulates as unresolved contradiction. Saturation and overload are dΞ/dt going positive in the physical material. The substrate must be designed with sufficient resolution capacity to keep accumulation bounded under expected interaction loads.

**LAW 4** — Decay and recovery requirements are Law 4 made material. A substrate with no decay violates bounded structure — it accumulates inscription without limit until collapse becomes unavoidable. The decay rate is the physical parameter that keeps the substrate's boundedness intact across extended use.

**LAW 5** — Contact history emerging from repeated interaction is Law 5 at the substrate level. Preferred contact zones develop because repeated successful resolution raises local overwrite cost — the substrate's persistence term increases. The hand learns through use because the material itself is accumulating resolution history.

**LAW 6** — Phase coherence comparison across multiple paths is the physical implementation of coherence-gradient following. The substrate's phase difference map is the local coherence gradient field. Signal processing that follows phase coherence rather than magnitude thresholds is implementing Law 6 at the hardware layer.

---

## 8. Compact Form

For citation and reference, the doctrine compresses to three statements:

> A sensor is constrained geometry through which field selection clicks into inscription. Its design determines which coherence gradients it can resolve.

> Impedance is overwrite cost made physical. Deformation is inscription. The substrate carries memory in its current state.

> Phase is the residue channel. Discard it at the hardware layer and the read is already half gone.

---

## 9. Applicability

This document governs the physical design of any sensing substrate in the Morality Inc. / Field-Logic stack where the instrument is intended to participate in coupled field geometry rather than observe it externally, including:

- Robotic and prosthetic hand design — continuous impedance skin with phase-coherence readout
- NavOS skin and contact sensing — substrate participation in worn-device geometry
- Electrode and antenna geometry — impedance field shaping as overwrite cost design
- CSI node placement — physical coupling geometry as a deliberate design variable
- Any future physical sensing substrate added to the stack

---

*End of FL-PHYS-001 Draft*
