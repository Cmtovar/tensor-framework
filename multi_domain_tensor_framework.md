# Multi-Domain Tensor Framework

A framework for analyzing cross-domain engineering decisions through material and geometry selection. Captures how energy transforms, transmits, and terminates across physical domains in a designed system.

## Core Concept

Every engineered device is an intentional cross-domain transformation through a material. The material exists in all domains simultaneously. Design = maximize desired transformation + manage unwanted ones. A system converges when every energy chain terminates with diminishing magnitude.

## The Six Requirements

### #1 — Tensor Definition (per face)

Each face of a node (material volume) has a list of tensor entries:

```
Face:
  id: unique
  parent_node: which material volume it belongs to
  geometry: area (m²), orientation (normal vector)
  adjacent_to: [list of face IDs or field sources]
  tensor_entries: [
    {behavior, domain, direction, rate, rating, byproduct (if block)}
  ]
```

Example:
```
Face (GaN die, top surface):
  {pass, optical, normal, all-rates, rated: 20mW @ 450nm}

Face (GaN die, anode):
  {block, electrical, normal, mid-freq, rated: 20mA @ 3.2V, byproduct: optical (30%) + thermal (70%)}
```

### #2 — Enumeration

**Behaviors:**

| Behavior | What it does | Energy after |
|---|---|---|
| Pass | Transmits with minimal loss | Same domain, continues to next face |
| Block | Prevents transmission | Converts to byproduct (material-determined domain) |
| Buffer | Stores temporarily, releases at different rate | Same domain, modified rate profile |

**Domains:**

| Domain | Unit of flow | Unit of effort |
|---|---|---|
| Electrical | Current (A) | Voltage (V) |
| Thermal | Heat flow (W) | Temperature (°C/K) |
| Mechanical-translational | Force (N) | Velocity (m/s) |
| Mechanical-rotational | Torque (N·m) | Angular velocity (rad/s) |
| Acoustic | Volume flow (m³/s) | Pressure (Pa) |
| Optical | Luminous flux (lm) / Radiant power (W) | Wavelength (nm) |
| Chemical | Reaction rate (mol/s) | Concentration / potential |
| Magnetic | Flux (Wb) | MMF (A·turns) |
| EM-radiated | Power density (W/m²) | Field strength (V/m) |

**Directions:**

| Direction | Meaning |
|---|---|
| Normal | Perpendicular to face surface |
| Tangential | Along face surface |
| Omnidirectional | All directions equally (fields, radiation) |

**Rates:**

| Rate class | Characteristic |
|---|---|
| DC / Static | No change, steady state |
| Low-freq | Slow variation (thermal cycling, mechanical fatigue timescales) |
| Mid-freq | Operational frequencies (switching, vibration, signal) |
| High-freq | Fast transients (edges, spikes, harmonics) |
| Impulse | Single event, shock (ESD, drop, surge) |

### #3 — Cross-Domain Transformation Matrix

Every cell answers: "can energy in domain X become energy in domain Y, and through what material property/mechanism?"

| From / To | Electrical | Thermal | Mechanical | Optical | Acoustic | Magnetic | EM-radiated | Chemical |
|---|---|---|---|---|---|---|---|---|
| **Electrical** | — | Resistivity (Joule heating) | Lorentz force, piezo inverse, electrostatic | Electroluminescence (band gap) | Via mechanical (voice coil) | Current → field (permeability) | Antenna (charge acceleration) | Electrolysis, charging |
| **Thermal** | Seebeck, pyroelectric | — | Thermal expansion, shape memory, bimetallic | Incandescence, blackbody radiation | Thermoacoustic | Curie point (demag) | Blackbody radiation | Activation energy, combustion |
| **Mechanical** | Piezoelectric, triboelectric, induction (via mag) | Friction, hysteresis, plastic deformation | — | Triboluminescence | Surface vibration radiates | Magnetostrictive inverse | — (via electrical) | Mechanochemistry |
| **Optical** | Photovoltaic, photoconductive | Absorption | Radiation pressure, photostrictive | Fluorescence (wavelength shift) | Photoacoustic | — | — (IS EM) | Photochemistry, photopolymer |
| **Acoustic** | Piezo microphone, condenser mic | Damping/absorption | Direct (pressure = force on surface) | Acousto-optic effect | — | — | — | Sonochemistry |
| **Magnetic** | Electromagnetic induction (Faraday) | Hysteresis, eddy currents | Magnetostriction, force on conductor | Magneto-optic (Faraday rotation) | Magnetoacoustic | — | Changing field radiates | — |
| **EM-radiated** | Antenna reception, photoelectric | Absorption | Radiation pressure | — (IS optical at high freq) | — | — (has B-component inherently) | — | Photochemistry (UV) |
| **Chemical** | Battery/fuel cell discharge | Exothermic reaction | Combustion → expansion, gas generation | Chemiluminescence | Explosion/detonation | — | Via thermal | — |

**Notes:**
- Optical and EM-radiated are the same physics (EM waves) at different frequency ranges
- Acoustic and Mechanical are closely related (sound IS mechanical vibration of a medium)
- Magnetic and Electrical are coupled (electromagnetism)
- Empty cells mean no known direct single-step transformation; must route through intermediate domain
- "Block" in the tensor needs a byproduct destination field — the matrix defines which destinations are physically possible

### #4 — Physical Formulas for Effectiveness

Each transformation has a governing equation. These formulas have prerequisite calculations (domain-specific analysis: KVL/KCL for currents, FBD for forces, thermal networks for temperatures).

**Block effectiveness (transformation):**

| Transformation | Formula | Key variables |
|---|---|---|
| Electrical → Thermal | P = I²R | I from circuit analysis, R from ρL/A |
| Electrical → Optical | η = P_optical / P_electrical; λ = hc/E_gap | Band gap from material |
| Electrical → Mechanical | F = BIL (Lorentz); F = d·V (piezo) | B from magnetic circuit, d from material |
| Thermal → Electrical | V = S·ΔT (Seebeck) | S from material pair |
| Thermal → Mechanical | ΔL = α·L·ΔT | α from material |
| Mechanical → Electrical | V = d·F/C (piezo); V = BLv (induction) | d, B from material |
| Mechanical → Thermal | P = F·v·μ (friction) | μ from material pair |
| Optical → Electrical | I = η·P_optical·q/hf | η from material band structure |

**Pass effectiveness:**

| Domain | Formula | Ideal |
|---|---|---|
| Electrical | V_drop = I·R; loss fraction = R_path/R_total | R → 0 |
| Thermal | Q = k·A·ΔT/L | k → ∞ |
| Mechanical | Transmission ratio, impedance matching | Lossless, rigid |
| Optical | T = e^(-αL) (Beer-Lambert) | α → 0 |

**Buffer effectiveness:**

| Parameter | Formula | Meaning |
|---|---|---|
| Time constant | τ = RC or L/R (electrical); τ = R_th·C_th (thermal) | How long it holds |
| Capacity | ½CV², ½LI², mc_p·ΔT | How much it stores |
| Bandwidth | f_c = 1/(2πτ) | What rate it filters |

**Block effectiveness (impedance):**

| Domain | Formula | Meaning |
|---|---|---|
| Electrical | Breakdown voltage, leakage current | How much it stops |
| Thermal | R_thermal = L/(k·A) | How much it resists heat flow |
| Mechanical | Yield strength, stiffness | How much force before failure |
| Optical | Opacity, OD = -log₁₀(T) | How much light it stops |

### #5 — Progression Rules

**Pass → next face receives:**
- Same domain
- Same direction (relative to next face's orientation)
- Same rate
- Reduced magnitude (by pass loss fraction)

**Block → next face receives:**
- Different domain (determined by #3 matrix)
- Direction: depends on material (same face = reflection, opposite = through, lateral = radiation)
- Rate: usually preserved, can shift
- Magnitude: governed by formula from #4
- Split ratios: material properties (efficiency coefficients)

**Buffer → next face receives:**
- Same domain
- Same direction
- Different rate (spike → steady, phase-shifted)
- Same magnitude (minus buffer losses)
- Timing: delayed by τ
- Capacity limit: if input exceeds storage, overflow passes through unmodified

**System rules:**

1. Output of one face → input of the adjacent face (defined by topology)
2. If no adjacent face exists → **unhandled** (flagged to designer)
3. If magnitude at receiving face exceeds its rating → **over-rated** (flagged)
4. If a byproduct has no path to terminal → **trapped energy** (accumulates, fails)
5. Each step's output magnitude ≤ input magnitude (conservation, minus losses)
6. Chain terminates when magnitude drops below threshold (designer-defined "negligible")

**Branching:**
- A single block event can produce byproducts in multiple domains simultaneously
- Each branch is traced independently

**Loop detection:**
- If chain returns to a previous node → check magnitude trend
- Shrinking each pass = stable (negative feedback, converges)
- Growing each pass = unstable (positive feedback, diverges)

### #6 — Topology

**Node:** material volume with faces
**Edge:** adjacency between faces

**Adjacency types:**

| Type | Meaning | Example |
|---|---|---|
| Contact | Faces physically touching | Solder joint to pad |
| Gap | Faces separated by defined medium | Air between heatsink fins |
| Field | Face exposed to source at distance | PCB trace near antenna |

**Adjacency definition:**
```
Adjacency:
  face_A: id
  face_B: id
  type: contact | gap | field
  medium: (if gap — air, thermal paste, vacuum)
  distance: (if field — affects magnitude)
  area_of_interface: (shared contact area, determines flux capacity)
```

**Topology rules:**
1. Every face is adjacent to at least one other face OR is a terminal boundary
2. A face with no adjacency and no terminal = sealed = energy trap = failure
3. Field adjacency is many-to-many (radiation reaches all faces in line-of-sight)
4. Contact adjacency is one-to-one or one-to-few
5. Gap medium has its own pass/block/buffer properties

**Terminal boundaries (where chains end):**

| Boundary | Domain | Meaning |
|---|---|---|
| Ambient thermal | Thermal | Infinite sink, T = constant |
| Ground | Electrical | Infinite charge sink, V = 0 |
| Free space | EM-radiated / Optical | Energy escapes, doesn't return |
| Fixed frame | Mechanical | Infinite mass, no displacement |
| Open air | Acoustic | Sound radiates away |

---

## Design Workflow

Two modes of use:

**Mode 1 — Known material placed:**
- Designer selects material → system fills tensor from known properties → evaluates all chains

**Mode 2 — Placeholder with requirements:**
- System shows unhandled outputs → defines required tensor properties → designer searches for material that satisfies requirements

**Iterative process:**
1. Place primary transformation material (source of desired output)
2. System evaluates → shows all unhandled byproducts (red)
3. Place material to handle largest unhandled byproduct
4. System re-evaluates → shows remaining issues
5. Repeat until all chains are green (converged, within rating, terminated)

**Design is "done" when:**
- All energy paths terminate at a boundary
- All faces are within rating
- No byproduct chain is amplifying (no positive feedback)
- All chains diminish to negligible

---

## Selection Criteria for Any Material in the System

1. Does it impede the specific unwanted behavior it's responsible for? (high R in that domain)
2. Is it transparent to the desired transformation path? (low R in that domain)
3. Is it transparent to the other mitigation materials' work? (no resonance between solutions)
4. Are its own byproducts handleable by materials already in the system? (closed loop)

---

## Worked Example: LED on PCB in Enclosure

### Topology

```
Nodes:
  N1: Copper trace
  N2: GaN die (LED)
  N3: Solder joint (SAC305)
  N4: FR4 substrate
  N5: Thermal via (copper-filled)
  N6: Aluminum heatsink
  N7: Plastic lens (polycarbonate)
  N8: Aluminum enclosure
  N9: Rubber gasket

Boundaries:
  B1: Electrical source (3.2V)
  B2: Electrical ground
  B3: Ambient thermal (25°C)
  B4: Ambient optical (free space)
  B5: Ambient mechanical (mounting surface)
```

### Adjacency

```
B1 → N1 (contact) → N3 (contact) → N2 (contact) → N3 (contact) → N1 (contact) → B2
N2 top → N7 (field, optical) → B4 (gap, air)
N2 bottom → N5 (contact) → N6 (contact) → B3 (gap, air convection)
N4 supports N1, surrounds N5, contacts N8
N8 → N9 (contact) → N8 (seals seam)
N8 → B3 (gap, air)
N8 → B5 (contact, mounting)
```

### Key Tensor Entries

**N2 — GaN die (anode face):**
```
{block, electrical, normal, mid-freq, rated: 20mA @ 3.2V, byproduct: optical 30% + thermal 70%}
```

**N2 — GaN die (top face):**
```
{pass, optical, normal, all-rates, rated: 20mW @ 450nm}
```

**N2 — GaN die (bottom face):**
```
{pass, thermal, normal, steady, rated: 44mW}
```

**N5 — Thermal via:**
```
{pass, thermal, normal, all-rates, rated: 390 W/m·K}
```

**N6 — Heatsink (fins):**
```
{pass, thermal, normal, steady, rated: h=25 W/m²·K}
{buffer, thermal, omnidirectional, impulse, rated: m·c_p thermal mass}
```

**N7 — Lens:**
```
{pass, optical, normal, all-rates, rated: >90% transmittance @ 450nm}
{block, chemical, omnidirectional, all-rates — seals moisture}
{block, mechanical, omnidirectional, impulse — protects die}
```

**N8 — Enclosure:**
```
{block, EM-radiated, omnidirectional, all-rates — Faraday cage}
{block, mechanical, omnidirectional, all-rates, rated: IP65}
{pass, thermal, normal, steady — conducts to ambient}
```

### Energy Trace

**Primary (desired):**
```
B1 → N1 (pass) → N3 (pass) → N2 (BLOCK electrical → 30% optical + 70% thermal)
  Optical: N2 top → N7 (pass) → B4 ✓
  Thermal: N2 bottom → N5 (pass) → N6 (pass+buffer) → B3 ✓
```

**Secondary (byproducts of byproducts):**
```
N1 I²R loss: 0.2mW thermal → N4 → N8 → B3 ✓ (negligible)
N6 thermal expansion: 11.5µm → within mounting tolerance (50µm) ✓
N2 junction temp rise → λ shift 0.5nm → within spec (±2nm) ✓
N7 thermal trapping → +2°C on die → within N6 margin (12°C/50°C) ✓
```

### Feedback Loop Check

```
N2 heats → forward voltage drops → slightly less power → less heat
= Negative feedback = STABLE ✓
```

### Convergence Report

| Chain | Status | Margin |
|---|---|---|
| Electrical → Optical (desired) | GREEN | On target |
| Thermal main path | GREEN | 12°C / 50°C rated |
| Thermal secondary (trace loss) | GREEN | Negligible |
| Mechanical (thermal expansion) | GREEN | 11.5µm / 50µm |
| Optical drift (thermal) | GREEN | 0.5nm / 2nm |
| EM containment | GREEN | Enclosure blocks |
| Chemical (moisture) | GREEN | Dual barrier (N9 + N7) |
| Mechanical (vibration) | GREEN | N8 rigid + N9 buffers |

**System converges. All paths terminate. All ratings have margin.**

---

## Key Insights

1. **R, L, C appear at every scale** — within materials, between materials, and across the entire system topology
2. **The physics hierarchy (Maxwell → Circuits → LEA → Components) is itself a stack of material+geometry decisions** — each level blocks the complexity above to create simplicity below
3. **Every "block" produces a byproduct** — the transformation matrix defines which output domains are physically possible
4. **Thermal is the universal terminal domain** — all dissipation paths eventually end as heat to ambient
5. **Convergence = every chain terminates with diminishing magnitude** — divergence means the system will fail
6. **Known material combinations are pre-validated tensor sets** — proven groups whose mutual interactions converge
7. **The framework doesn't replace domain math** — it organizes where and when to apply it
