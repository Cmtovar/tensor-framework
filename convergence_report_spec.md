# Convergence Report — Post-MVP Specification

This feature is OUT OF SCOPE for the MVP. It is documented here so the design intent is preserved for future implementation after the completeness report (structural linter) is proven.

---

## What This Adds

The completeness report (MVP) answers: "Have you accounted for every path?"
The convergence report answers: "Do the numbers work? Does the system stabilize?"

---

## Requirements

To produce a convergence report, the system needs:

1. **Magnitudes on every tensor entry** — not just "rated: 20mA" as a label, but as a numeric value the tool can compare
2. **Efficiency/split ratios as numbers** — not "30% optical" as a string, but 0.30 as a computable value
3. **Pass loss fractions** — how much is lost at each pass step (e.g., 0.02 = 2% loss)
4. **Buffer capacity** — numeric storage limits (e.g., 0.5 J thermal capacity)

---

## What It Checks

1. **Diminishing chains** — at each step, output magnitude < input magnitude (energy conserved, losses accounted)
2. **Feedback loop stability** — if a path loops, does the magnitude shrink each cycle (stable) or grow (unstable/diverges)?
3. **Over-rating detection** — incoming magnitude at a face exceeds its rated capacity
4. **Negligibility threshold** — flag paths where magnitude has dropped below designer-defined "don't care" level (e.g., <0.1mW thermal)
5. **Critical path identification** — which path carries the most energy? Where is the tightest margin?

---

## Convergence Report Output

```markdown
# Convergence Report: {system_name}

## Summary
- Total power input: 64mW
- Desired output: 20mW optical (31% efficiency)
- Total thermal to ambient: 44mW
- Energy balance: 64mW in = 20mW optical + 44mW thermal ✓ (conserved)

## Path Magnitudes
| Path | Input | Output | Loss | Status |
|---|---|---|---|---|
| B1 → N1 (pass electrical) | 64mW | 63.8mW | 0.2mW (0.3%) | OK |
| N2 (block electrical → optical) | 63.8mW | 19.1mW optical | — | desired |
| N2 (block electrical → thermal) | 63.8mW | 44.7mW thermal | — | byproduct |
| N5 (pass thermal) | 44.7mW | 44.5mW | 0.2mW | OK |
| N6 (pass thermal to ambient) | 44.5mW | → B3 | — | terminated |

## Feedback Loops
| Loop | Magnitude per cycle | Trend | Status |
|---|---|---|---|
| N2 heat → resistance change → power change → heat | +0.1mW → -0.05mW → +0.02mW | Diminishing | STABLE |

## Margin Analysis
| Face | Rated | Actual | Margin | Status |
|---|---|---|---|---|
| N2_anode | 20mA | 20mA | 0% | WARNING — at limit |
| N5_top | 500mW | 44.7mW | 91% | OK |
| N6_fins | 2W convection | 44.5mW | 97% | OK |
| N7_inner | 100°C | 45°C | 55% | OK |

## Negligible Paths (below 0.1mW threshold)
- N1 trace radiation (EM): 0.001mW — ignored
- N3 solder thermal to air: 0.05mW — ignored

## Critical Path
Highest magnitude, tightest margin: N2_anode (electrical input, 0% margin)
Recommendation: consider derating or thermal management to reduce junction temperature
```

---

## Prerequisite Calculations (#4 dependency layer)

The convergence report needs input values that come from domain-specific analysis. These are NOT computed by the tool — they are provided by the agent/designer or looked up from the material library:

- **Electrical:** V, I, R, P from circuit analysis (KVL/KCL, Ohm's law)
- **Thermal:** ΔT, Q, R_thermal from thermal network analysis (Fourier's law)
- **Mechanical:** F, stress, strain from structural analysis (FBD, Mohr's circle)
- **Optical:** Power, wavelength, efficiency from optoelectronics (band gap, Beer-Lambert)

The tool USES these values to trace magnitudes. It does not COMPUTE them. The agent provides them via `define` with numeric ratings, or they come from the material library.

---

## Relationship to Material Library

The material library (also future) would provide:
- Default numeric properties for known materials
- Temperature-dependent curves (property as function of condition)
- Coupling coefficients between domains for specific materials

With both the material library and convergence report implemented, the workflow becomes:
1. Designer places material → library fills in default numeric properties
2. Analyze runs with magnitudes → convergence report identifies margins and critical paths
3. Designer adjusts values or swaps materials based on margins

---

## Implementation Notes

- Requires extending the design file format with numeric fields
- Requires extending `define` to accept and validate numeric values
- Requires extending `analyze` (or new tool `converge`) to do arithmetic along paths
- Energy conservation check: sum of all outputs from a block must equal input (within rounding)
- Loop detection needs iteration limit (e.g., 10 cycles) to determine stability trend

---

## When to Build This

After:
1. MVP completeness report is working and proven useful in conversations
2. Material library provides consistent numeric values
3. Real designs have been built with the tool and the structural linter's limitations are felt
