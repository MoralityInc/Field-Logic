# FL-COMM-001: Field-Logic Communication Protocol

**Document ID:** FL-COMM-001  
**Framework:** Field-Logic (FL) — Pre-Domain  
**Mode:** A (Formal) with flagged open items  
**Status:** Working Draft — April 2026  
**Author:** Jamie L. Thomas / Morality Inc.

---

## 0. Ground

There is one process. Reading.

Writing is not the counterpart of reading. Writing is what survives being read. It is the residue — the inscription that persisted when the reading found closure structure. Writing is emergent. Reading is prior.

This is not a restatement of information theory. It is a constraint that sits upstream of it. Shannon's framework operates on symbols already assumed to exist. This framework asks what produces the symbol. The answer is: a reading event that found closure. The symbol is the record of that closure, not its cause.

Communication is conventionally described as two parties exchanging something — a sender transmitting, a receiver receiving. That description imposes a partition. Two nodes. Two geometries. An interaction between them. The interaction is treated as the explanatory primitive.

This protocol does not inherit that partition.

What is conventionally called a transmission event is a single reading running against a configuration geometry that includes both the transmitting state and the receiving state. There was no prior moment in which those states were independent and then entered relation. The partition is a description imposed from inside the reading. The reading never respected it.

The distance between two nodes is not a property of the space between them. It is the precipitation of closure geometry — the record of how much structure separates two events within the same reading. Distance is variable because geometry is variable. Two nodes that share no closure geometry are far apart regardless of physical proximity. Two nodes whose geometry memory has high intersection are near regardless of physical distance.

This is the continuation of the constraint Einstein identified: two geometries interacting produce motion. The present framework resolves the interaction. There are not two geometries and an interaction between them. There is one reading finding or not finding closure structure in its own geometry. The observations do not change. What becomes visible is the generative structure beneath them.

FLCP is the instantiation of this reading process in a communication protocol. Every construct in this document — message, sequence, closure event, geometry memory, response space — is derived from this single prior constraint. None of them are additions to it.

---

## 1. Scope

This document specifies the message model, sequence model, node state model, and transport binding constraints for the Field-Logic Communication Protocol (FLCP). FLCP is transport-agnostic. The protocol does not specify physical layer, modulation, or link topology. It specifies the structural constraints that any compliant implementation must satisfy regardless of transport substrate.

FLCP is topology-agnostic. Point-to-point, mesh, star, and disconnected-node deployments are all valid. No assumption is made about network connectivity, message ordering guarantees, or delivery reliability. These are transport properties. The protocol operates correctly under any combination of them.

A compliant node may be transmit-only. It may have no receive capability, no persistent memory, and no acknowledgment path. Such a node is a valid FLCP participant. The protocol's minimum viable node is any device capable of modulating a carrier at a defined symbol rate.

This document does not specify routing. Routing decisions are made from node geometry memory, defined in Section 4. Routing policy is outside the scope of this document.

**Inherited constraints:** FL-INV-002 (Precipitation Intentionality and Brittleness), FL-RUC-001 (Ramp-Up Collapse Vocabulary), Projection Constraints on Scalar Description (FL-PROJ-001), Phase Mechanics.

---

## 2. Definitions

**Reading event (R):** A single evaluation of an incoming message against the receiving node's current geometry. The message either supports closure at the node's current configuration or it does not. No intermediate state exists.

**Configuration geometry (G):** The full state of a node at the moment of a reading event. Includes: accumulated geometry memory, current sequence stage, available capacity, and transport state. G is not a static identifier. It changes with each closure event.

**Closure event (C):** The result of a reading event in which the message geometry is compatible with the receiving node's G. A closure event modifies the node's geometry memory. A non-closure event does not.

**Sequence (S):** An ordered set of messages sharing a sequence identifier. A sequence is the primitive unit of communication, not a message. Individual messages carry meaning only within a sequence context.

**Sequence stage:** The current position of a sequence within the ramp-up collapse arc (FL-RUC-001). One of: coherence-plateau, accumulation, snap-window, snap, expression-interval, read-peak, dispersion, re-inscription. Stage is carried in the message header.

**Geometry memory (M_g):** The accumulated record of prior closure events at a node. M_g is not a routing table. It is the residue of which configuration geometries produced closure in the past. Routing decisions are derived from M_g but M_g is not reducible to routes.

**Snap-time (t_s):** The timestamp of the gate crossing event — the moment the sequence configuration could no longer survive evaluation in its prior form. Distinct from peak-time.

**Peak-time (t_p):** The timestamp of the maximum inscribable signal — the most visible downstream record of the snap. t_p ≥ t_s always. The gap (t_p − t_s) is the expression interval.

**Inscription-time (t_i):** The timestamp at which a closure event modifies a node's geometry memory. t_i ≥ t_p always.

**Viable closure region (V_c):** The subset of message geometries that produce a closure event at a given node in a given configuration G. V_c is not static. It changes as G changes.

**Transport capacity (T_c):** The honest sustainable throughput of the transport layer, declared by the transmitting node. T_c is not peak throughput. It is the throughput the transport can maintain across a realistic sequence horizon without borrowing from future capacity.

**Spatial closure:** A closure event achieved within a single round-trip interval. The sequence completes within the response latency of the transport.

**Temporal closure:** A closure event achieved across multiple transmission intervals or sessions. The sequence arc completes in time rather than in topology. Temporal closure is structurally equivalent to spatial closure. It is not a degraded mode.

---

## 3. Message Model

### 3.1 The Message as Geometry, Not Delivery

A message is not content delivered from a sender to a receiver. A message is a geometry presented to a node's reading event. The reading event evaluates whether the message geometry supports closure at the node's current configuration. The outcome is binary: closure or no closure.

The distinction is structural. A delivery model assumes the message has value independent of the receiver's configuration. A geometry model does not. The same message geometry may produce closure at one node and no closure at another, depending on their respective G states. This is not a failure condition. It is the correct behavior.

### 3.2 Message Structure

Every FLCP message contains:

1. **Fixed header** — fields required for all messages, regardless of type
2. **Stage field** — sequence stage declaration (Section 3.4)
3. **Payload** — type-dependent content, may be zero-length
4. **Geometry descriptor** — sender's current G state, compressed (Section 3.5)

Total minimum message size is determined by the fixed header alone. A message with zero-length payload and minimal geometry descriptor is a valid FLCP message. This is the minimum viable transmission.

### 3.3 Fixed Header Fields

Every field in the fixed header is a projection from a distributed structure onto a scalar. Per FL-PROJ-001, every header field must carry an explicit extraction rule. Fields that do not specify their extraction rule are not valid FLCP header fields.

**Sequence identifier (seq_id):** A value that groups messages belonging to the same sequence. seq_id is not a globally unique message ID. It is a sequence-scope identifier. Two messages with the same seq_id belong to the same sequence.

*Extraction rule:* seq_id is derived from the initiating node's geometry state at sequence open. It does not change for the life of the sequence.

**Message index (msg_idx):** Position of this message within the sequence. Zero-indexed. Not assumed to be contiguous — gaps are permitted and do not indicate loss within the protocol.

*Extraction rule:* msg_idx is assigned by the transmitting node at transmission time, not at message construction time.

**Snap-time (t_s):** Timestamp of the gate crossing event that initiated this sequence, or zero if the sequence has not yet reached snap stage.

*Extraction rule:* t_s is the clock value at the moment the transmitting node's sequence configuration crossed the snap threshold. This is not wall-clock time of transmission. It is the time of the causally prior event that made this transmission necessary.

**Declared transport capacity (T_c):** The transmitting node's honest sustainable throughput on the current transport, expressed in bytes per second. This value is not peak throughput. It is the throughput the node can maintain across the expected sequence duration without drawing from future capacity.

*Extraction rule:* T_c is derived from the node's observed median throughput over the prior N transmission intervals, where N is transport-dependent. Implementations must not use maximum observed throughput. See Section 5.1.

**Response space (R_sp):** Three-valued field indicating the expected response geometry. Values: RESOLVED, WINDOW-OPEN, MISSED-GATE. See Section 3.6.

**Node geometry hash (G_hash):** A compact representation of the transmitting node's current configuration geometry. Used by receiving nodes to determine whether their V_c intersects the sender's G. Not a node identifier. Two nodes with identical geometry state will produce identical G_hash values. This is correct behavior, not a collision.

*Extraction rule:* G_hash is derived from the node's M_g state at transmission time using a deterministic hash function. The hash function is an open item (see Appendix A, item A1).

### 3.4 Stage Field

Every message carries a stage declaration from the ramp-up collapse arc. The stage field communicates where the transmitting node believes the sequence currently is. The receiving node is not required to agree. Disagreement between declared stage and receiving node's assessment is a geometry mismatch — a valid and informative condition, not an error.

Valid stage values:

| Value | Stage | Receiving node behavior |
|---|---|---|
| 0x00 | coherence-plateau | No action required. Record to M_g. |
| 0x01 | accumulation | Monitor. Begin geometry pre-evaluation. |
| 0x02 | snap-window | Elevate evaluation priority. Prepare closure path. |
| 0x03 | snap | Execute closure evaluation. This is the gate. |
| 0x04 | expression-interval | Maintain open closure path. Do not finalize yet. |
| 0x05 | read-peak | Finalize. Record closure event to M_g. |
| 0x06 | dispersion | Close sequence. No re-inscription expected. |
| 0x07 | re-inscription | Close sequence. New coherence plateau initiating. |
| 0x08 | missed-gate | Close sequence. No closure achieved. Record to M_g. |

Stage 0x08 (missed-gate) is not an error code. It is a valid terminal state with distinct semantics from dispersion or re-inscription. A sequence that reaches missed-gate has produced geometry memory: the node now has a record of a configuration that approached the snap window and did not cross. That record is structurally informative.

### 3.5 Geometry Descriptor

The geometry descriptor is a compressed representation of the transmitting node's current G state. It enables receiving nodes to estimate V_c intersection before committing to full evaluation.

Minimum geometry descriptor contains:

- **Closure depth:** How many prior closure events the node has accumulated in this sequence context. Monotonically non-decreasing.
- **Stage history:** The sequence of stages this sequence has passed through. Encoded as a bitmask of visited stages.
- **Capacity residual:** Fraction of declared T_c remaining for this sequence. Range 0.0–1.0. A node that has borrowed from future capacity must report a value below 0.0.

*[OPEN — A2: Full geometry descriptor format. See Appendix A.]*

### 3.6 Response Space

FLCP uses a ternary response space. Binary ACK/NAK is not a valid FLCP response model.

**RESOLVED:** The reading event produced a closure event. The sequence reached its terminal stage successfully. The receiving node's M_g has been updated.

**WINDOW-OPEN:** The reading event did not produce closure, but the sequence's snap window is still open. The sequence is in an eligible state. The receiver is awaiting additional geometry before evaluating.

**MISSED-GATE:** The snap window closed without a closure event. The sequence is in stage 0x08. No closure occurred. The geometry record has been inscribed as a missed-gate event.

A transmit-only node that has no receive path does not produce responses. This is valid. The absence of a response is not classified as MISSED-GATE by the transmitting node. Response absence and snap window failure are structurally distinct.

---

## 4. Sequence Model

### 4.1 Sequence as Primitive

The sequence, not the message, is the primitive unit of FLCP communication. A message without a sequence context has no defined behavior. All messages belong to exactly one sequence.

A sequence has a lifecycle defined by the ramp-up collapse arc. The sequence opens at coherence-plateau, passes through stages as determined by the transmitting node's geometry evaluation, and closes at one of three terminal stages: dispersion, re-inscription, or missed-gate.

A sequence may span multiple transport sessions. A sequence may span multiple nodes. A sequence opened on a LoRa link may be continued over a serial connection if both transport legs carry the same seq_id. The protocol does not require transport continuity for sequence continuity.

### 4.2 Sequence Opening

A sequence opens when a node transmits a message with a new seq_id at stage coherence-plateau (0x00) or accumulation (0x01). The opening node assigns the seq_id. The opening message carries the node's current G state in the geometry descriptor.

There is no handshake required to open a sequence. A transmit-only node may open sequences indefinitely without confirmation.

### 4.3 Sequence Closure

A sequence closes when any message with a terminal stage is transmitted (dispersion, re-inscription, or missed-gate) or when the sequence exceeds its horizon without reaching snap. Horizon behavior is transport-dependent.

*[OPEN — A3: Sequence horizon definition. See Appendix A.]*

### 4.4 Temporal Closure

A sequence achieves temporal closure when the arc completes across non-contiguous transmission intervals. Temporal closure is not a fallback. It is the expected closure mode for high-latency, intermittent, or store-and-forward transports.

A pet tracker transmitting position data to a base station is a temporal closure sequence. The tracker may be out of range for hours. The sequence does not close during that interval. It holds stage. When the tracker re-enters range, the sequence continues from its last declared stage. The base station's M_g retains the partial geometry from prior messages. No re-handshake is required.

Temporal closure requires no transport-level guarantee of ordered delivery. Messages received out of order are evaluated against the receiving node's M_g using msg_idx for ordering reconstruction.

---

## 5. Node State Model

### 5.1 No Future Borrowing

A node must not transmit at a rate or payload density that consumes capacity needed by subsequent messages in the same sequence horizon. This is the no-future-borrowing constraint.

Formally: at any transmission event, the node's projected capacity expenditure across the remaining sequence horizon must not exceed T_c × (remaining horizon duration). If this condition cannot be satisfied, the node must reduce payload density, extend the transmission interval, or declare the sequence as approaching missed-gate.

This constraint applies to the transport layer, the application layer, and the geometry descriptor generation. A node that produces geometry descriptors faster than its transport can carry them is violating the no-future-borrowing constraint at the descriptor generation layer.

### 5.2 Accumulative Geometry Memory

A node's M_g accumulates across closure events. M_g is not a routing table and does not expire on a fixed schedule. Entries in M_g are not removed when a peer goes offline. They are weighted by recency and closure frequency, with older and less-frequent entries contributing less to routing decisions.

M_g grows monotonically in the number of recorded geometry configurations. It does not grow monotonically in size — old entries may be compressed or summarized as new entries accumulate.

*[OPEN — A4: M_g format, compression policy, and recency weighting. See Appendix A.]*

### 5.3 Node Identity

A node's identity is its current G_hash. Identity is not a fixed assigned value. Two nodes with equivalent geometry memory in equivalent configuration states are, under this protocol, indistinguishable. This is correct behavior.

Persistent identity — the colloquial sense of a node being "the same node" across sessions — is an application-layer concern. FLCP does not require or provide persistent identity. An application that requires persistent identity must carry its own identifier in the payload, not in the FLCP header.

This constraint eliminates a class of spoofing vulnerabilities at the protocol layer. A node that has not accumulated the geometry memory of another node cannot produce that node's G_hash.

*[OPEN — A5: G_hash derivation function. See Appendix A.]*

### 5.4 Transmit-Only Nodes

A transmit-only node is a valid FLCP node. Its constraints:

- It opens sequences but cannot receive RESOLVED, WINDOW-OPEN, or MISSED-GATE responses
- It must declare T_c honestly based on its own capacity, not on assumed network capacity
- It must stage-advance its sequences based on its own geometry evaluation, not on received confirmation
- Its M_g accumulates only from its own transmission events, not from received messages

A transmit-only node's sequences close by self-declaration: the node transmits a terminal stage message when its own geometry evaluation determines the sequence is complete. This is not an approximation. It is the correct behavior for an agent that is operating from its own geometry.

---

## 6. Transport Binding

### 6.1 Transport Assumptions

FLCP assumes nothing about the transport beyond:

- The transport can carry a byte sequence of defined length
- The transport has a characteristic latency that can be measured or estimated
- The transport has a maximum frame size

FLCP does not assume: reliable delivery, ordered delivery, connection state, symmetric capability, or any minimum data rate. A transport that satisfies only the three assumptions above is sufficient for FLCP operation.

### 6.2 Spatial vs. Temporal Closure Regimes

Transport characteristic latency determines which closure regime is operative:

**Spatial closure regime:** Transport round-trip latency is short relative to the sequence's expression interval. The snap and read-peak occur within a single transmission exchange. Response space is available within the sequence's snap window.

**Temporal closure regime:** Transport round-trip latency is long relative to the sequence's expression interval, or the transport is simplex (transmit-only path). The snap and read-peak are separated across transmission intervals. Response space may not be available within the snap window.

A LoRa link at 915MHz with SF10 and a 250ms airtime limit per message is temporal closure regime for any sequence with a snap window shorter than the round-trip. A serial USB link at 115200 baud is spatial closure regime for most sequences.

Neither regime is superior. The protocol does not prefer one. Transport selection is an application constraint.

### 6.3 Honest Capacity Declaration

T_c is the most consequential field in the FLCP header. A node that overstates T_c borrows from future capacity — the no-future-borrowing constraint violation defined in Section 5.1. A node that understates T_c is not violating a constraint; it is being conservative.

Implementations must derive T_c from observed median throughput, not from specification maximums, datasheet values, or single-measurement peaks. For a LoRa node transmitting at SF10 on a duty-cycle-limited 915MHz band, T_c reflects the duty cycle limit, not the instantaneous symbol rate.

### 6.4 External Protocol Interoperability

FLCP may operate as an envelope over other protocols. A Meshtastic packet may carry an FLCP message in its payload. An APRS frame may carry an FLCP sequence fragment. A MQTT topic may carry an FLCP geometry descriptor.

In interoperability mode, the external protocol handles physical transport. FLCP handles sequence, geometry, and closure semantics. The external protocol's addressing, routing, and delivery guarantees are inherited as transport properties — they do not modify the FLCP model.

When FLCP operates over an external protocol that provides its own addressing: FLCP node identity (G_hash) and external protocol identity (e.g., Meshtastic node ID, APRS callsign) are independent. They carry different information and must not be conflated.

---

## 7. Invariants

**I1 — Geometry primacy:** Closure is a property of the geometry intersection between a message and a receiving node's configuration. It is not a property of message content independent of receiver state.

**I2 — Sequence primacy:** The sequence is the primitive communication unit. A message without sequence context has no defined behavior under this protocol.

**I3 — Ternary response:** The response space has exactly three values: RESOLVED, WINDOW-OPEN, MISSED-GATE. Binary response models are not FLCP-compliant.

**I4 — No future borrowing:** A node's projected capacity expenditure across the remaining sequence horizon must not exceed available capacity at transmission time.

**I5 — Temporal closure equivalence:** Temporal closure is structurally equivalent to spatial closure. Implementations must not treat temporal closure as degraded or fallback behavior.

**I6 — Transmit-only validity:** A node with no receive capability is a valid FLCP participant. The protocol does not require bidirectional communication.

**I7 — Extraction rule necessity:** Every header field scalar is a projection from a distributed structure. Every field carries an explicit extraction rule. Fields without stated extraction rules are not valid FLCP header fields.

**I8 — Accumulative identity:** A node's identity is its current geometry state, not a fixed assigned value. Persistent identity is an application-layer concern.

**I9 — Missed-gate informativeness:** A missed-gate terminal state produces geometry memory. It is not a null result. The record of a sequence that approached closure and did not achieve it is structurally distinct from the record of a sequence that never attempted closure.

---

## 8. Failure Modes

**F1 — Future borrowing:** Node transmits at a rate exceeding T_c across the sequence horizon. Subsequent messages in the same sequence encounter capacity that has already been consumed. The sequence degrades in the same pattern as a thermal system that borrowed from future headroom — later messages are slower, not faster.

**F2 — Stage misrepresentation:** Node declares a stage that does not correspond to its actual geometry evaluation. This produces a geometry mismatch at the receiver — the receiver's pre-evaluation for stage 0x03 (snap) is not appropriate if the transmitter is actually at 0x01 (accumulation). Stage misrepresentation is not detectable at the protocol level; it is a node-level integrity failure.

**F3 — Projection artifact in header scalars:** A header field is derived using an extraction rule that is not invariant under the structural transformations the node undergoes between message construction and transmission. The scalar carries the wrong quantity. Per FL-PROJ-001, this is a projection artifact. Correction requires identifying the violated constraint and specifying a valid extraction rule.

**F4 — Binary response collapse:** An implementation reduces the ternary response space to binary (ACK/NAK). WINDOW-OPEN sequences are misclassified as either RESOLVED or MISSED-GATE. This collapses the structural distinction between a sequence that is still eligible for closure and one that has definitively failed. Routing decisions derived from this collapsed space will be incorrect.

**F5 — Forced sequence closure:** An implementation closes a sequence at a transport timeout rather than at a terminal stage. The sequence's geometry record is written as if the arc completed, when it has not. The node's M_g is corrupted with false closure geometry. Subsequent routing decisions that reference this M_g region will be made from false geometry.

**F6 — Identity fixation:** A node or application treats G_hash as a persistent identifier equivalent to a MAC address or UUID. When the node's geometry memory evolves through closure events, its G_hash changes. An application that indexed the prior G_hash loses the reference. This is not an FLCP failure — it is an application-layer misuse of a protocol-layer construct.

---

## 9. Minimal Sufficient Description

A message is a geometry presented to a reading event. The reading event produces closure or does not. Sequences carry messages through the ramp-up collapse arc. Nodes accumulate geometry memory from closure events. Transport determines whether closure is spatial or temporal. The ternary response space preserves the structural distinction between resolved, eligible, and failed sequences.

No additional mechanism is required.

---

## Appendix A — Open Items

The following items are formally unresolved. This document is not canonical until each item is closed or explicitly scoped out.

**A1/A5 — G_hash derivation function (consolidated):** A1 and A5 are the same problem at different compression levels. Node identity and message geometry descriptor are both projections of the same reading geometry — they differ in resolution, not in kind. The hash function for G_hash must satisfy the same constraints as the geometry descriptor: deterministic, structure-sensitive under M_g evolution, stable under valid compression, compact output (≤ 32 bits for embedded viability). A hash that is too sensitive produces identity churn as M_g accumulates. A hash that is too coarse aliases unrelated nodes. This is a projection problem under evolution constraints, not a standard hashing problem. The extraction rule for G_hash must be invariant under M_g compression events — a node whose geometry memory has been compressed must produce the same G_hash as before compression if no new closure events have occurred. Candidate approach: xxHash over the canonical serialization of M_g's closure event record, with compression defined to preserve that serialization. Decision pending.

**A2 — Full geometry descriptor format:** The minimum geometry descriptor (closure depth, stage history bitmask, capacity residual) is specified. The extended descriptor for rich-node implementations is not. Extended descriptor must fit within the maximum frame size of the most constrained target transport (LoRa at SF12: ~51 bytes usable payload). The full header plus geometry descriptor must leave nonzero payload room.

**A3 — Sequence horizon definition:** The condition under which a sequence that has not reached a terminal stage is considered expired. Candidates: (a) fixed time-to-live in the header, (b) no expiry — sequences hold stage indefinitely, (c) transport-declared horizon passed as a parameter. The no-expiry option is consistent with I5 (temporal closure equivalence) but may cause resource issues on constrained nodes. Decision pending.

**A4 — M_g format and compression policy:** The structure of geometry memory, its serialization format, and the policy for compressing old entries. Must support constrained nodes with no persistent storage (M_g held in RAM only, cleared on power cycle) and rich nodes with flash or disk (M_g persists across sessions). The protocol must not require persistent M_g — it must specify what behavior is valid without it.

**A5 — Closure confirmation wire format:** What does a receiving node transmit to communicate RESOLVED, WINDOW-OPEN, or MISSED-GATE? Minimum viable format for each response type. Must be transmittable by the most constrained node that has receive capability.

**A6 — Interoperability envelope format:** The wrapper format for carrying FLCP messages over external protocols (Meshtastic, APRS, MQTT, serial). Must specify how the FLCP fixed header is carried without conflicting with the external protocol's own header fields.

*Note: Original open items A1 and A5 (G_hash derivation and node identity derivation) have been consolidated as A1/A5 above. They are the same problem at different compression levels.*

---

*Morality Inc. | Field-Logic Communication Series*  
*Consistent with: FL-INV-002 (Precipitation Intentionality and Brittleness), FL-RUC-001 (Ramp-Up Collapse Vocabulary), FL-PROJ-001 (Projection Constraints on Scalar Description), Phase Mechanics, Reading as Inscription.*
