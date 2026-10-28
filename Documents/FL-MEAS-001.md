# FL-MEAS-001: Measurement Doctrine
**Field-Logic Working Document**
**Navigator / Morality Inc.**
**Status: Draft**

---

## 1. Purpose

This document establishes the epistemological foundation for all measurement activity within the Field-Logic framework. It governs how sensor data is interpreted across all instrumentation — PRC, NavOS, CSI nodes, magnetometer, radar, IMU, drone survey, and any future instruments.

---

## 2. Core Axioms

**M1 — Geometry is coupled.**
All geometry is coupled to other geometry. No sensor sits in isolation. Every instrument is embedded in a field that carries memory of everything that has previously interacted with it.

**M2 — Measurement is always over-complete.**
You are always measuring more than the specific thing you want. The target signal is never isolated in the measurement — it is only dominant enough to be treated as the target under certain constraints.

**M3 — Filtering is a read preference, not truth extraction.**
Filtering declares a preference for a band, timescale, amplitude range, or interpretation layer. It does not prove the discarded component was meaningless. It asserts only that under this read policy, that component is treated as non-signal. The filtered content still happened.

**M4 — Boundaries are active zones.**
Boundary interfaces are gradients, and gradients are where things happen. A boundary is not passive — it is where coupling resolves. Flat interiors are low-event. Interfaces write.

**M5 — The sensor reads a field computation's output.**
Your sensor is detecting the outcome of an external field computation. The field ran the computation before the instrument reported anything. The instrument is not seeing raw reality — it is seeing a resolved projection through its own geometry. A clean sensor reading is not proof of a clean underlying event; it may mean the instrument collapsed a complex state into a clean channel.

**M6 — Every read is a two-output event.**
Every read produces both an inscription and a characterized residue. The residue is first-class structure, not waste. Discarding it is a choice, not a necessity.

---

## 3. Formal Input Model

A measured outcome is the projection of a coupled system, not an isolated object property. The full input term is:

```
measured outcome =
    target geometry
  + sensor geometry
  + boundary material geometry
  + ambient field geometry
  + prior inscriptions / local structure
  + sampling rate / readout limits
```

No measurement escapes this sum. Experimental design controls which terms dominate, but cannot eliminate the others.

---

## 4. The Two-Output Read Model

Every measurement event produces two outputs:

```
read event → { projection, residue }
```

**Projection** — the component the instrument was configured to report. This is what conventional pipelines retain.

**Residue** — the structured remainder after the projection is extracted. This carries information about the coupling geometry, boundary conditions, prior inscriptions, and any phenomena that do not match the instrument's read policy.

The residue is characterized, not discarded. Its structure is a first-class result.

---

## 5. Implications for Instrumentation

**Calibration is not neutral.**
Calibration aligns the sensor to a reference expectation. When that expectation is institutionally derived, calibration can erase the residual that contains the geometry of interest. Calibration is a tool, not a ground truth operation.

**Noise floor is a policy boundary, not a physics boundary.**
The noise floor marks where the instrument's read policy stops reporting, not where physical structure stops existing. Phenomena below the noise floor are not confirmed absent — they are below the detection threshold of the current read policy.

**The thing you need may be in what they labeled noise.**
Conventional pipelines optimize for known scatterer classes and discard the rest. The residue of those pipelines may contain the structure of primary interest to this framework.

**Multi-sensor arrays extend the read geometry, not just the coverage.**
Each additional sensor adds a new coupled geometry term. Cross-correlation between nodes distinguishes coherent events (real disturbance, correlated across nodes) from incoherent events (local noise, uncorrelated). This is not redundancy — it is geometric triangulation of the field computation's output.

---

## 6. Compact Form

For citation and reference, the doctrine compresses to three statements:

> Measurement is coupled boundary readout, not isolated object access.

> Every read produces a projection and a characterized residue. The residue is first-class.

> Filtering is a read preference. The discarded structure persists.

---

## 7. Applicability

This doctrine applies to all instruments and derived tooling in the Morality Inc. / Field-Logic stack including but not limited to:

- PRC (Phase Resolution Components) — signal decomposition and residue characterization
- NavOS — dual-mic phase instrument, IMU, GPS/PPS
- WiFi CSI nodes — coupled boundary readout across RF geometry
- Magnetometer surveys — field memory and boundary gradient mapping
- Acconeer A121 radar — millimeter-scale boundary interface sensing
- Drone survey / DJI DAT logs — spatial field mapping
- Phase Engine — field-gradient simulation and agent-based emergence

---

## 8. Grounding in Field-Logic Laws

This doctrine is not independent of the Field-Logic framework. It is a specific epistemic instantiation of the six core laws as they operate at the instrument scale.

**LAW 1 — Coherence Selects Reality** is the root of the two-output read model (§4). The field process continuously resolves competing configurations by selecting along a coherence gradient. A measurement event is Law 1 executing locally — the instrument's constrained geometry is one of the participating configurations, and the click of selection produces the projection. The residue is what did not resolve into the dominant selection.

**LAW 2 — The Coherence Ratio** is the formal structure behind the measurement input sum (§3). The resolve term in M_I maps to the instrument's capacity to characterize structure. The extractive and contradiction terms map to noise, interference, prior inscriptions, and boundary coupling. The ratio determines whether the measurement event produces stable inscription or degrades.

**LAW 3 — Contradiction Accumulates** is the physical basis of the noise floor statement (§5). Below the instrument's read policy threshold, contradiction is not absent — it is accumulating without being resolved. The noise floor is the point where dΞ/dt goes positive for the instrument's resolution budget.

**LAW 4 — Boundedness Defines Stability** is the physical basis of calibration neutrality (§5). Calibration that aligns the instrument to an institutional reference is eroding the bounded structure that carries prior inscription history. When that structure is removed the substrate appears clean — but its boundedness, and the memory it held, are gone.

**LAW 5 — Memory Emerges Through Resolution** is the basis of prior inscriptions as a term in the measurement sum. Each successful read increases the persistence of the substrate's current state. The instrument's history is not noise — it is accumulated memory that shapes every subsequent read.

**LAW 6 — Movement Follows Coherence Gradients** is the basis of multi-sensor geometry (§5). Each additional node adds a coupled geometry term that extends the coherence gradient across space. The field moves — in the sense of resolving — along the path of highest coherence across the array. This is not coverage; it is gradient extension.

---

## 9. Downstream Documents

The following documents derive from this doctrine and should be read in order:

- **FL-SENS-001** — Resolution Mechanics of Sensing Systems. Derives substrate primitives, interaction dynamics, and emergent structure from the axioms above.
- **FL-PHYS-001** — Physical Substrate Participation. Derives physical construction requirements for sensing substrates that participate in coupled field geometry rather than observing it externally.

---

*End of FL-MEAS-001 Draft*
