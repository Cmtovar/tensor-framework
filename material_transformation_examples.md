# Material Transformation Examples

Concrete examples of materials analyzed through the multi-domain tensor framework. Shows desired transformations, all routes energy takes, and the full domain response.

---

## 1. Blue LED — GaN (Gallium Nitride)

**Desired:** Electrical → Optical (blue, 450nm)

**Input:** 20mA @ 3.2V = 64mW electrical power

| Transformation | Quantity | Wanted? |
|---|---|---|
| Electrical → Optical (band gap recombination) | ~20mW blue light | YES |
| Electrical → Thermal (non-radiative recombination, resistive) | ~40mW heat | No |
| Thermal → Mechanical (die expansion) | Stress on bond wires | No |
| Thermal → Electrical (band gap shift → efficiency drop) | Color drift, droop | No |
| Thermal → Optical (phosphor color shift, if white LED) | CCT drift | No |
| Electrical → EM-radiated (switching transients) | EMI | No |
| Mechanical → Optical (encapsulant cracking) | Lumen degradation | No |

**Coupling chain:**
```
Electrical input (20mA)
├── DESIRED: 30% → Optical (blue photons)
└── UNWANTED: 70% → Thermal
                    ├── → Mechanical (expansion, fatigue)
                    ├── → back to Electrical (resistance change)
                    └── → back to Optical (wavelength drift)
```

---

## 2. Solar Cell — Silicon

**Desired:** Optical → Electrical

**Input:** Broadband sunlight, ~1000 W/m²

| Transformation | Quantity | Wanted? |
|---|---|---|
| Optical → Electrical (photovoltaic, electron-hole pairs) | ~20% | YES |
| Optical → Thermal (sub-bandgap absorption, thermalization) | ~60% | No |
| Optical → Optical (reflection off surface) | ~20% | No |
| Thermal → Electrical (efficiency drops ~0.4%/°C) | Degraded output | No |
| Thermal → Mechanical (panel expansion) | Frame stress | No |
| Thermal → Optical (thermal re-radiation) | Minor IR emission | No |

**Routes to electrical:** ONE direct (photovoltaic)
**Routes to optical (unwanted):** TWO (reflection, thermal re-radiation)

---

## 3. Piezoelectric Crystal — PZT

**Desired:** Bidirectional — Mechanical ↔ Electrical

**As sensor (mechanical → electrical):**
```
Mechanical input (pressure)
├── DESIRED: → Electrical (charge displacement)
├── UNWANTED: → Thermal (hysteresis losses)
│             └── → Mechanical (expansion changes resonance)
└── UNWANTED: → Acoustic (re-radiates sound)
```

**As actuator (electrical → mechanical):**
```
Electrical input (voltage)
├── DESIRED: → Mechanical (crystal deforms)
├── UNWANTED: → Thermal (dielectric losses)
└── UNWANTED: → Acoustic (vibration radiates) — OR desired if it's a buzzer
```

**Key insight:** Same material, same coupling, same physics. "Desired" direction is a design choice, not a material property. PZT doesn't know if it's a sensor or actuator.

---

## 4. Thermocouple — Copper + Constantan (dissimilar metals)

**Desired:** Thermal → Electrical

```
Thermal input (ΔT at junction)
├── DESIRED: → Electrical (Seebeck voltage, ~40µV/°C)
├── UNWANTED: → Thermal (conduction through wires reduces ΔT — self-defeating)
│             └── → Mechanical (differential expansion → fatigue at junction)
└── UNWANTED: → Electrical noise (Johnson-Nyquist thermal noise in wires)
```

**Routes to electrical:** TWO — Seebeck (desired) AND thermal noise (unwanted, sets measurement floor)
**Bidirectional:** YES — reverse is Peltier effect (electrical → thermal pumping)

---

## 5. Shape Memory Alloy — Nitinol

**Desired:** Thermal → Mechanical

```
Thermal input (heat above transition temperature)
├── DESIRED: → Mechanical (martensite → austenite phase change, shape recovery)
├── UNWANTED: → Thermal (hysteresis, not all heat converts)
└── RETURN: Mechanical deformation stores potential → released when heated
```

**Notable:** No direct electrical involvement. To actuate electrically:
Electrical → Thermal (resistive heating) → Mechanical. Two-hop chain, each with losses.

---

## 6. Magnetostrictive — Terfenol-D

**Desired:** Electrical/Magnetic → Mechanical

```
Electrical input (current in coil → magnetic field)
├── DESIRED: → Mechanical (material elongates in field)
├── UNWANTED: → Thermal (eddy currents, hysteresis)
│             └── → Mechanical (thermal expansion ON TOP of magnetostriction — conflated)
└── UNWANTED: → Acoustic (vibration radiates sound)
    └── OR DESIRED: if building sonar transducer
```

**Bidirectional:** YES — Villari effect (mechanical stress changes magnetic properties → induces voltage)

---

## 7. Optical Fiber — Silica Glass

**Desired:** Optical → Optical (transmission, NOT transformation)

```
Optical input (light pulse)
├── DESIRED: → Optical (same light, other end, minimal loss)
├── UNWANTED: → Thermal (absorption, tiny, limits long runs)
├── UNWANTED: → Optical degraded (scattering, dispersion)
└── COUPLING: Mechanical stress (bend) → changes optical transmission
              UNWANTED in telecom, DESIRED in fiber optic strain sensors
```

**This breaks the transformation rule:** it's same-domain transmission. Material selected to MINIMIZE cross-domain coupling. That's a valid design intent — keep energy in one domain.

---

## Patterns Across All Examples

1. **Most couplings are bidirectional** — if A→B works, B→A usually works too. Different name, same physics.

2. **Multiple routes always exist** to any output domain — a direct desired one, and indirect unwanted ones (usually through thermal).

3. **"Unwanted" vs "desired" is designer intent, not material physics.** Same transformation, different context.

4. **Some materials are chosen to PREVENT transformation** (silica fiber) — minimizing coupling is a design act.

5. **Multi-hop chains exist** — Electrical → Thermal → Mechanical (Nitinol). Each hop has losses. More hops = less efficient but sometimes the only available path.

6. **Thermal is always the universal intermediate and terminal** — it appears as an unwanted byproduct in every example.

---

## Known Material Combinations (Pre-Validated Tensor Sets)

### PCB Trace Stack: Copper + FR4 + Solder Mask + ENIG

| Material | Blocks (R to) | Passes (transparent to) |
|---|---|---|
| Copper trace | — | Electrical current (longitudinal) |
| FR4 substrate | Electrical (between layers), partial thermal | Mechanical load |
| Solder mask | Chemical (oxidation), electrical (accidental bridges) | — |
| ENIG finish | Chemical (oxidation at exposed pads) | Electrical contact, solder wetting |

**Convergence ceiling:** FR4 glass transition temperature. Above Tg → mechanical failure → electrical shorts.

### Thermal Stack: Die + Thermal Paste + Heatsink + Fan

| Material | Role | Handles what previous can't |
|---|---|---|
| Die | Source (not a choice) | — |
| Thermal paste | Transmission (fills air gap) | Die can't spread its own heat |
| Heatsink | Buffer (mass) + Spread (area) | Paste can't store heat |
| Fan | Forced convection (breaks boundary layer) | Heatsink can't move air |

**Order is mandatory.** Swap any two and system diverges.
**Failure mode:** Fan vibration → paste pumps out → air gap returns → thermal failure.

### Sealed Enclosure: Aluminum + Gasket + EMI Shield + Conformal Coat

| Material | Blocks | Gap it covers |
|---|---|---|
| Aluminum shell | Mechanical, thermal (conducts out), EM | Primary barrier |
| Rubber gasket | Dust, water, air (at seams) | Shell has joints |
| EMI shielding | High-freq EM at seams | Rubber is EM-transparent |
| Conformal coating | Moisture, ionic contamination | Last defense if seal breached |

**Layered defense:** each material covers the domain gap of the one before it.

### Motor: Copper + Iron Laminations + Magnets + Bearings + Housing

| Material | Key insight |
|---|---|
| Copper windings | Lowest practical resistivity (minimizes electrical→thermal waste) |
| Iron laminations | Geometry makes it domain-selective: passes magnetic (through-plane), blocks electrical (in-plane, prevents eddy currents) |
| NdFeB magnets | Highest energy density (strongest field per volume) |
| Bearings | Low R in rotation axis, high R in all other axes (directionally selective) |
| Aluminum housing | Multi-domain: rigid + thermally conductive + EM shielding |

### Cable: Conductor + Insulation + Shield + Jacket

| Material | Domain job | Direction |
|---|---|---|
| Copper conductor | Pass electrical | Longitudinal |
| PTFE insulation | Block electrical | Radial (prevents leakage) |
| Braided shield | Block EM | Radial (prevents crosstalk) |
| PVC jacket | Block mechanical + chemical | Radial (environment protection) |

**Each layer is R in a specific domain, in a specific direction.** The combination enables the desired longitudinal electrical path while blocking everything radially.
