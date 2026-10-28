# FL-KERNEL-001: Resolution Site Kernel Specification
**Field-Logic Working Document**
**Navigator / Morality Inc.**
**Status: Proto Spec — Pre-Implementation**

---

## 1. What This Is

A kernel specification for the first fold-field chess experiment.

Not a chess engine. A mechanism test. The question being asked:

> **Does traversal-induced fold deformation produce generalizable accessibility across geometrically related but novel positions — without explicit win/loss labels?**

If yes, scaling the field becomes meaningful. If no, more VRAM just gives the failure more room.

---

## 2. The Three Components

```
VRAM FIELD
= persistent fold geometry
= what the system has become through traversal

CUDA / VULKAN COMPUTE KERNEL  
= temporary resolution sites
= where current geometry meets accumulated geometry
= not evaluators, not memory lookups

WRITEBACK
= fold update
= small local deformation at resolution sites
= surviving traversals leave residue
= terminated traversals stop contributing
```

---

## 3. Field Representation

### Size (start small)

```
64 MB float16  →  ~33 million float16 values
```

Do not start at 8GB. Verify mechanism first.

### Region structure

Each addressable region holds the minimum needed to participate in a resolution encounter:

```
struct FieldRegion {
    half orientation[4];   // which directions couple in easily
    half openness;         // resistance to new deformation (0=open, 1=rigid)
    half residue;          // accumulated traversal count (normalized)
    half channel[2];       // two directional coupling channels
};
// 8 x float16 = 16 bytes per region
// 64MB / 16 bytes = ~4M regions
```

### Initialization

Not zero. Not random uniform. Structured noise:

```python
# Each region initialized with small random orientation
# openness = 0.5 (neutral — neither fully open nor rigid)
# residue = 0.0
# channels = small random
# This gives the field enough structure to deform meaningfully
# but no pre-loaded chess knowledge
```

---

## 4. Board Projection — Incidence Angles

**Rule: no chess vocabulary in the kernel.**

The kernel receives primitive relational transforms. Their chess interpretation emerges from fold accumulation, not from named features.

Six primitive projections of the same board state:

```
P0: relative displacement
    for each piece on board:
    (to_file - from_file, to_rank - from_rank)
    normalized to [-1, 1]

P1: ray continuity  
    along each of 8 directions from move origin:
    how many squares until blocked
    normalized occupancy vector

P2: distance from anchor
    distance from move destination to:
    both kings, board center
    4 scalar distances, normalized

P3: local occupancy
    3x3 neighborhood around move destination
    9-bit occupancy pattern → 9 float16 values

P4: origin→destination vector
    raw (from_sq, to_sq) as (file, rank) pairs
    4 float16 values

P5: change from prior configuration
    XOR of current and previous occupancy
    normalized change magnitude per board region
```

Each projection produces a small vector. All six computed for each candidate move before kernel launch.

Total per candidate: 6 projections × ~8 values each = ~48 float16 values.

---

## 5. Kernel Architecture

### One pass, N angles

Do not launch 6 separate passes over the field. Load each field region once, expose it to all 6 projections simultaneously. Bandwidth-efficient.

### Warp = 32 candidate moves

One warp processes 32 candidate legal moves in parallel. Each thread = one candidate encountering one region of the field from all 6 angles simultaneously.

### Resolution site selection

Before the kernel runs, select which field regions to expose to this position. Options:

```
Option A: Hash-based
  region_idx = hash(board_state, projection_idx) % N_REGIONS
  Deterministic, fast, no search

Option B: Content-addressed  
  project board into field coordinates
  each projection angle maps to a different region band
  6 angles × (N_REGIONS / 6) regions each

Start with Option A — simpler, avoids similarity search architecture
```

### Per-thread operation

```
thread i processes candidate move i:

1. Load candidate projections P0..P5 for move i
2. Load field region R[thread_region_idx]
3. For each projection angle k:
   compatibility[k] = dot(projection[i][k], region.orientation)
                    + region.channel[k % 2]
   tension[k] = |compatibility[k]| if compatibility[k] < threshold
                else 0  // compatible = no tension
4. net_tension = sum(tension[k] for k in 0..5)
5. survives = (net_tension < TENSION_THRESHOLD)
```

### Ballot mask (warp divergence as signal)

```
// After all threads compute survives:
mask = __ballot_sync(0xFFFFFFFF, survives)
survival_count = __popc(mask)

// survival_count = how many of 32 candidates
// remain accessible after this field region encounter
// This is the warp density cue — free output
```

### Multiple passes

Run the warp against K field regions (K = 4-8 to start):

```
for each region_pass in 0..K:
    load region[pass]
    compute compatibility for all 32 candidates
    update ballot mask (AND with previous)
    
final_mask = AND of all pass masks
surviving_candidates = moves where final_mask bit is set
```

Candidates that survive all K passes = most accessible continuations given current field geometry.

---

## 6. Move Selection

From surviving candidates, do NOT score and rank. Select:

```
if final_mask == 0:
    // no candidate survived all passes
    // fall back: use pass-1 survivors, or random legal move

if popcount(final_mask) == 1:
    // one candidate clearly accessible — select it

if popcount(final_mask) > 1:
    // multiple candidates accessible
    // select by survival_depth (how many passes survived)
    // ties: select by residue of field regions encountered
    // further ties: uniform random among survivors
```

No evaluation. No scoring. Selection falls out of resolution.

---

## 7. Writeback — Fold Update

After move is made and game continues (or terminates):

### If traversal continues (game ongoing):

```
for each field region encountered during this move's resolution:
    deformation = ALPHA * (projection_vector - region.orientation)
    region.orientation += deformation
    region.residue = min(1.0, region.residue + RESIDUE_INCREMENT)
    region.openness = lerp(region.openness, SETTLED_OPENNESS,
                          OPENNESS_RATE * region.residue)
```

Small α (0.01-0.05). Region deforms toward the projection that encountered it. Regions with high residue deform less (they've settled).

### If traversal terminates (game over):

```
// The terminated trajectory stops contributing.
// No writeback for the terminal move.
// The system survives (next game starts).
// Termination geometry remains temporarily salient
// through residue on regions encountered in final moves.
```

The asymmetry is structural — surviving traversals write back, terminal moves don't. No explicit loss penalty. No charge system. No outcome label.

### Leakage (between games / sleep analog):

```
// After each game:
for each region in field:
    leakage_rate = BASE_LEAK * (1.0 - region.residue)
    // high-residue regions leak slowly
    // low-residue regions drift back toward initialized state
    region.orientation = lerp(region.orientation,
                              initialized_orientation,
                              leakage_rate)
    region.residue = max(0, region.residue - RESIDUE_DECAY)
```

Frequently re-entered regions persist. Rarely entered regions gradually relax. No explicit win/loss needed — just differential persistence.

---

## 8. The Four Measurements

Do not measure chess strength initially. Measure mechanism:

**1. Warp survival masks over passes**
```
After each game, log: mean survival_count per pass
Does it change over 1000 games?
Does it differ between positions that led to continuation
vs positions that preceded termination?
```

**2. Resolution depth**
```
How many passes does each candidate survive on average?
Does this distribution change as field matures?
```

**3. Field deformation**
```
After N games, sample 1000 random field regions
Compute mean |orientation - initialized_orientation|
Is the field measurably different from initialization?
Is the difference concentrated or diffuse?
```

**4. Re-entry (the real test)**
```
After 10k games against one position type,
present a geometrically related but not identical position.
Measure survival_count distribution.
Compare to a completely novel position.
If related positions find old deformations (higher survival
consistency, lower variance across passes) without exact
position lookup → geometric memory is working.
If only exact positions find old deformations → associative
memory only, nothing geometrically interesting.
```

---

## 9. Implementation Path

**Option A: CUDA**
- Direct access to ballot intrinsics (`__ballot_sync`)
- Easier to iterate on kernel logic
- Requires CUDA toolkit
- Your 3060 supports compute capability 8.6 — full warp operations available

**Option B: Vulkan compute shader (GLSL)**
- Already proven on your 3060 (Phase Engine, Data Navigator)
- `subgroupBallot()` available in GLSL with VK_KHR_shader_subgroup
- More portable, fits existing toolchain
- Slightly more setup per iteration

**Recommendation: Vulkan compute** — you have the shell already (sim-window-shell), you've verified subgroup ballot works, and the Data Navigator already does Vulkan compute pipelines. Less new infrastructure.

The field lives in a GPU buffer (VkBuffer, VRAM). The kernel is a compute shader dispatched with one workgroup per warp (32 threads). Field writeback is a separate dispatch after move selection.

---

## 10. Parameters to Tune

```
ALPHA              = 0.02    // fold update step size
RESIDUE_INCREMENT  = 0.001   // per-encounter residue increase  
RESIDUE_DECAY      = 0.0001  // per-game residue decay
BASE_LEAK          = 0.005   // base leakage rate
OPENNESS_RATE      = 0.01    // rate of settling
SETTLED_OPENNESS   = 0.8     // openness of mature regions
TENSION_THRESHOLD  = 0.3     // compatibility threshold for survival
K_PASSES           = 6       // field regions per resolution event
```

All tunable. Start with these. Instrument and adjust.

---

## 11. What Success Looks Like

Not "it beats Stockfish."

Success at this stage:

1. Field measurably deforms from initialized state after 10k games
2. Warp survival distributions differ between early and mature field
3. Geometrically related positions produce more consistent survival
   patterns than unrelated positions (re-entry test passes)
4. Move selection produces non-random behavior without any
   explicit evaluation function

If all four hold, the mechanism is real. Then scale the field.

---

## 12. What Failure Looks Like

1. Field deforms but only at exact previously-seen positions
   → associative memory, not geometric memory
   
2. Survival distributions don't change over games
   → projection angles not coupling into field meaningfully
   → try different projections or field region structure

3. Field deforms uniformly everywhere
   → no resolution site selectivity
   → reduce ALPHA, increase K_PASSES

4. Warp always returns all 32 survivors or 0 survivors
   → tension threshold needs tuning
   → adjust TENSION_THRESHOLD

---

## 13. Cross-References

- **FL-FOLD-001** — fold update as the mechanism; tension and resolution sites
- **FL-RESOLVE-001** — resolution not evaluation; surviving geometry is the result
- **FL-ASSUMPTIONS-001** — the six assumptions this architecture instantiates
- **FL-ATOM-001** — τ_closure < τ_leakage as persistence condition; leakage mechanism
- **Data Navigator** — existing Vulkan compute pipeline; ballot mechanism proven
- **Phase Engine** — existing Vulkan renderer; warp divergence verified on RTX 3060
- **sim-window-shell** — Win32 + Vulkan window shell for new implementation

---

*End of FL-KERNEL-001 Proto Spec*
