# FL-LATERAL-001: Cross-Domain Latent Transfer
**Navigator / Morality Inc.**
Draft 1 — July 2026

---

## 1. Core Observation

Problem shape recurs across domains. Vocabulary does not.

When a genuine structural problem exists — not an artifact of framing, but a real constraint the system cannot satisfy — the odds are high that the same structure has appeared in another field, been characterized, and had working solutions developed around it. Often decades ago. Often in notation that makes the connection invisible until something triggers recognition.

The connections are not created at the moment of recognition. They pre-exist. The trigger reveals geometry that was already load-bearing. The "aha" is discovery, not construction.

---

## 2. The Latency Principle

Cross-domain connections exist in a latent state: real, structural, but unresolved — not yet inscribed into the map of consciously navigable terrain. They remain dormant until something in new input pattern-matches against the underlying shape at a level below deliberate retrieval. Recognition fires before articulation. The felt sense of *this is related to something* precedes knowing what.

This has a corollary that is either unsettling or exciting depending on disposition:

**The visible connections are always a sparse sample of the actual topology. The map is always smaller than the terrain. The gap is not measurable from inside the map.**

What broad traversal across domains actually does: it does not build the latent connections. It increases the surface area available for triggers to land on. More domains read with depth means more possible entry points for recognition to fire. The geometry is already there. You are adding windows.

---

## 3. The Mechanism: Hole → Pressure → Radial Expansion → Surface

The reliable path to a latent connection is not direct search. It is:

1. **Dig a hole.** Go deep on one specific thing. Follow it past the point where the local vocabulary starts to run out.

2. **Hit the wall.** The problem becomes underdetermined. The field's tools stop being sufficient. This is not failure — this is the shape of the problem becoming clear enough to be recognizable from the outside.

3. **Expand radially.** The wall forces outward movement. This is not chosen, it is required. The expansion is the mechanism, not the detour.

4. **The crossover surfaces.** Somewhere in the expansion, something in the new material partially matches the sharpened problem shape. The match fires. The latent connection becomes visible.

The digging is load-bearing. A vague problem shape is not matchable. The hole sharpens the shape until it is. You cannot shortcut to the crossover without doing the digging first.

---

## 4. Why the Adjacent Solution is Usually Old

If the solution existed in the adjacent field's recent literature, there would likely already be a citation bridge. Someone in your field would have found it. The fact that no bridge exists is usually evidence that the solution is older — foundational, routine to them, documented in textbooks or hardware specs or standards documents rather than papers, and invisible to your field's literature searches precisely because it has stopped being interesting to theirs.

You are not looking for cutting-edge adjacent work. You are looking for boring infrastructure. The ADC case: abstention-under-uncertainty is baked into analog-to-digital converter design as hysteresis bands, dead-band logic, tri-state output, and error-correction thresholding. This is not written up as "a theory of abstention." It is just how ADCs work. Documented without fanfare. Completely characterizing the problem you are working on.

The vocabulary mismatch is the signal, not the barrier. If they used the same terms, the bridge would already exist.

---

## 5. Why LLMs Miss the Harder Version

There are two levels of cross-domain transfer:

**Level 1 — Surface analogy.** "This is like X in another field." Pattern-matching on vocabulary and named concepts. LLMs do this adequately.

**Level 2 — Problem-shape recognition under vocabulary change.** Recognizing that your unresolved problem *is* the same problem as something in another field, before you know that field has the concept, before you have words for the connection, purely from the structural behavior of the constraint you are stuck on. This is the ADC case.

LLMs struggle with Level 2 because it requires holding the raw shape of an unresolved problem as a searchable object — not collapsing it to the nearest named concept — and then ranging across domains at that level of abstraction until a shape-match surfaces. The model's tendency is to immediately name the local concept and stay there. The productive move is to resist naming and keep the shape open longer.

---

## 6. Protocol

### 6.1 When Stuck: Strip to Functional Description

Do not search by problem name. Strip to function:

- What does it take in?
- What does it put out?
- What constraint is it failing to satisfy?
- What is it doing when it gets it wrong?

Example: Not "I need a better abstention mechanism." Instead: "I have a continuous input signal. I need a discrete output decision. Sometimes the correct output is to refuse to commit. The system currently forces a commit and gets it wrong. What are the failure modes of that forced commit and what does a correct non-commit look like?"

That description is now searchable across domains without vocabulary constraints.

### 6.2 Look for the Boring Infrastructure

The solution is probably not in a paper with an exciting title. Check:
- Textbook chapters that treat the problem as already solved
- Hardware specifications and design guides
- Engineering standards documents
- Fields that deal with the same input/output structure in physical form (signals, materials, mechanisms)

### 6.3 When a Candidate Surfaces, Translate Aggressively

The first connection is usually 20% of what is there. Sit down and translate as many concepts as possible across the domain boundary. The adjacent field likely solved related problems you did not know you had. The translation surfaces them.

### 6.4 Track the Pattern of Holes

Note when the radial expansion happens. Note what you were digging toward. Note what surfaced. Over time the pattern of where your holes tend to force expansion toward reveals something about the actual topology of your problem space — which adjacent domains are structurally closest to your terrain.

---

## 7. The Pre-Filter: Fast Rejection Before the Arc Opens

The brain does not run the full translation and then check for mismatch at the end. Something faster runs first.

A single sentence goes by — sometimes barely registered consciously — and an entire candidate arc gets killed before it is ever built. Not "I evaluated this and it failed." More like: *wrong substrate, wrong constraint type, next.* The path never opens. The false positive never develops because the rejection happens before traversal begins.

This is distinct from abstention. Abstention is: I don't know yet, withhold commitment. The pre-filter is: no, fast, zero cost, move on. The confidence is high. The explicit reasoning is not available — or only partially available on deliberate slow-down. The knowledge that it was wrong is more accessible than the reason it was wrong. Sometimes the reason can be recovered by pausing and examining what fired. Often it cannot.

What calibrates the filter is the same traversal history that builds the latent connections. You cannot have reliable fast-rejection without having walked enough terrain to know what the wrong substrate feels like before fully landing on it. It pays out from the same investment, in the opposite direction: latent connections on one side, early arc-kills on the other.

**This is where human and LLM diverge most sharply in this process.**

The LLM has no equivalent pre-filter. Asked to find adjacent solutions, it will build the arc, run the translation, and find the mismatch at the end — the expensive version of what the pre-filter does cheaply at the front. The model cannot feel that a path is wrong before traversing it. This means:

- The human should stay in the loop on arc-initiation, not delegate it
- LLM-generated candidates should be treated as raw material for the pre-filter to sort, not as evaluated conclusions
- A model generating ten candidates and the human killing eight of them in two seconds is a successful workflow, not a failure

The pre-filter is also why the false positive rate in human cross-domain transfer tends to be low — not because the evaluation is thorough, but because the rejection is early. The brain is not being careful. It is being fast in a particular direction.

---

## 8. LLM Prompt Scaffold

Two distinct modes. Use the right one for the situation.

### Mode A: Noodling (trigger generation)

Use when stuck and not looking for a specific answer — looking for something to trip the pre-filter. The goal is volume and variety of candidates, not evaluated conclusions. The LLM doesn't need to find the right thing. It needs to generate enough surface area that one candidate lands and recognition fires.

The human pre-filter handles sorting. Fast kills are expected and correct. One hit in ten candidates is a good outcome.

**Noodling prompts:**

> "I am stuck on [problem in functional terms]. Do not try to solve it. Give me a rapid list of fields, mechanisms, or physical systems that deal with a similar input/output structure. Do not evaluate them. Just generate candidates. Include things that seem like a stretch."

> "What are some fields where [constraint] shows up as routine engineering rather than active research? I want the boring solved version, not the frontier version."

> "List domains that had to solve [stripped functional problem] before the vocabulary for it existed in my field. Think: pre-formalization, hardware, craft knowledge, biological systems."

> "I am going to describe something my system does wrong. Tell me every field you can think of where something similar goes wrong, and what they call it there. Go wide, don't filter."

These are not asking for analysis. They are asking for surface area. Read them fast. Most will die on contact with the pre-filter. That is the correct outcome.

### Mode B: Targeted translation (once a candidate survives the pre-filter)

Use when something has already tripped recognition and you want to extract everything the adjacent field has on it.

**Targeted prompts:**
> "I am going to describe a constraint my system cannot satisfy. Do not name the problem yet. Do not suggest solutions yet. Just restate the constraint in the most domain-neutral functional language you can. What goes in, what should come out, what is failing, what does the failure look like."

**Adjacent domain search prompt:**
> "Here is a functional description of a constraint: [stripped description]. What fields outside of [your field] deal with this input/output structure as routine infrastructure? Not as a research problem — as something they already solved and consider boring. Where would I look for their working implementation?"

**Translation prompt:**
> "I think [adjacent field concept] might be the same thing as [your concept]. Walk me through the concept in [adjacent field] in detail. I will tell you which parts match and which do not. Do not assume the match is complete."

**Latent connection prompt:**
> "I have been working on [problem]. I recently noticed [adjacent field] might be relevant. What other fields are structurally close to [adjacent field] in ways that might also be relevant to [problem]? I am not looking for obvious analogies — I am looking for fields that deal with the same underlying constraint in different notation."

---

## 9. Worked Example: Abstention and ADCs

**The hole:** Developing abstention as a first-class primitive in Navigator architecture. Going deep on when a system should refuse to commit to a reading rather than forcing one. The local vocabulary — abstention, non-answer, withheld output — runs out. The problem becomes underdetermined: what exactly constitutes correct non-commitment?

**The wall:** The constraint becomes clear in functional terms. Continuous input. Discrete output required. Region of input space where no discrete output is correct. Forcing a discrete output in that region produces systematic error. The system needs a third state: *not this, not that, genuinely undetermined.*

**The expansion:** Ranging outward. Somewhere in reading about signal processing, analog-to-digital conversion surfaces.

**The crossover:** ADCs have characterized this problem completely, in hardware, for decades. The region where the input voltage falls between two quantization levels is handled by: hysteresis bands (refuse to switch until the signal moves clearly into one region), dead-band logic (output nothing or hold last value), tri-state outputs (high, low, high-impedance), error-correction thresholding. The hardware implements abstention. It is not called that. The concept is not in any ADC paper as a theory of abstention. It is just baked in as correct engineering.

**The translation:** Hysteresis band = abstention threshold. Dead-band = abstention zone. Tri-state = ternary output including non-answer. The ADC literature also characterizes: what happens when you force a decision in the dead-band (quantization error, systematic bias), how wide the band should be (noise floor dependent), and how to handle sequences where many consecutive inputs fall in the band (hold, interpolate, or flag).

All of this is directly applicable. None of it was searchable by name from the Navigator architecture side.

---

## 10. Summary Principles

1. Problem shape recurs. Vocabulary does not. Search by shape.
2. Latent connections pre-exist. Triggers reveal them, not create them.
3. The map is always smaller than the terrain. This is inventory, not threat.
4. The hole is the mechanism. Vague shapes are not matchable. Dig until the shape is sharp.
5. The adjacent solution is probably old, boring to them, and documented as infrastructure.
6. Vocabulary mismatch is the signal. Same terms would mean the bridge already existed.
7. The first connection is 20%. Translate aggressively to surface the rest.
8. Track your holes. The pattern of forced expansions maps the real topology.
9. The pre-filter is fast and mostly silent. Trust it. Occasionally pause it and examine what fired.
10. Use LLMs for surface area (Mode A) and translation (Mode B). Not for arc-initiation judgment.
