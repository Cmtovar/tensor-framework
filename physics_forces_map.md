# Physics Forces Map — Unified Engineering Reference

## Full Hierarchy

```
Theory of Everything (unsolved — all 4 forces unified)
│
├── General Relativity (GRAVITY)
│   ├── Einstein Field Equations (governing equations)
│   │   └── Newtonian mechanics (classical/weak-field limit)
│   │       ├── Structural/Mechanical systems (force constrained to paths — beams, linkages)
│   │       │   ├── Lumped mechanical models (rigid bodies, point masses)
│   │       │   │   ├── Components: mass (M), spring (K), damper (B)
│   │       │   │   │   [M ↔ L, K ↔ C, B ↔ R — same math, different domain]
│   │       │   │   ├── Rules: Newton's laws, free-body diagrams, D'Alembert's principle
│   │       │   │   ├── Time domain (F=ma, differential equations)
│   │       │   │   └── Frequency domain (vibration analysis, modal analysis)
│   │       │   ├── Distributed models (continuous beams, wave propagation in solids)
│   │       │   └── Quantum mechanics (atomic-scale interactions)
│   │       ├── Orbital mechanics (celestial paths)
│   │       ├── Fluid dynamics (gravity-driven flow)
│   │       ├── Acoustics (pressure waves in media)
│   │       └── Geodesy / GPS corrections (relativistic effects)
│   │
│   └── Gravitational waves (ripples in spacetime — analogous to EM radiation)
│
└── Standard Model (3 forces, 2 already unified)
    │
    ├── Electroweak (proven unification)
    │   │
    │   ├── Electromagnetism (QED)
    │   │   └── Maxwell's equations (classical limit)
    │   │       ├── Circuits (constrained to paths)
    │   │       │   ├── LEA (lumped, small/low-freq)
    │   │       │   │   ├── Components (R, L, C, controlled sources)
    │   │       │   │   ├── Rules (KVL, KCL, impedance)
    │   │       │   │   ├── Time domain analysis
    │   │       │   │   └── Frequency domain analysis
    │   │       │   ├── Distributed models (transmission lines, RF)
    │   │       │   └── Quantum electronics (nanoscale)
    │   │       ├── Optics / Photonics
    │   │       ├── Radiation (antennas, wireless)
    │   │       └── Plasma physics (arcs, lightning)
    │   │
    │   └── Weak force
    │       └── Fermi's theory (low-energy approximation — like Maxwell for EM)
    │           ├── Nuclear decay systems (constrained to nuclei)
    │           │   ├── Lumped models (decay chains, half-lives, activity)
    │           │   │   ├── Components: unstable isotopes, decay constants (λ), branching ratios
    │           │   │   ├── Rules: decay law (N = N₀·e^(-λt)), conservation of lepton number
    │           │   │   ├── Time domain (exponential decay curves, transient analysis)
    │           │   │   └── "Frequency domain" equivalent: energy spectra of emitted particles
    │           │   ├── Distributed: decay in bulk materials (reactor fuel rods, waste)
    │           │   └── Quantum scale: neutrino oscillations, W/Z boson exchange
    │           ├── Nuclear medicine (PET scans, radiotherapy)
    │           ├── Carbon dating / geochronology
    │           └── Stellar nucleosynthesis (stars as "weak force engines")
    │
    └── Strong force / QCD
        └── Nuclear force models (low-energy approximation — Yukawa potential)
            ├── Nuclear engineering (constrained to reactors/bombs)
            │   ├── Lumped models (point kinetics, reactivity equations)
            │   │   ├── Components: fuel (source), moderator (slows neutrons ↔ like R damps),
            │   │   │   control rods (absorb ↔ variable R), reflector (contains ↔ boundary)
            │   │   ├── Rules: neutron multiplication (k-factor), criticality, four-factor formula
            │   │   ├── Time domain: reactor period, prompt/delayed neutron kinetics
            │   │   └── "Frequency domain": neutron energy spectra (thermal, fast, epithermal)
            │   ├── Distributed: neutron diffusion equation (spatial flux distribution)
            │   └── Quantum scale: quark confinement, gluon exchange
            ├── Particle accelerators (probing internal structure)
            ├── Nuclear fusion (stellar energy, tokamaks)
            └── Hadron physics (protons, neutrons, mesons as bound states)
```

## Cross-Domain Analogies

| Concept | EM | Gravity/Mechanical | Weak | Strong |
|---|---|---|---|---|
| Governing equations | Maxwell's | Einstein / Newton | Fermi theory | Yukawa / QCD |
| "Circuit" (constrained) | Wires + components | Beams + linkages | Nuclei + decay chains | Reactors |
| Energy storage 1 | L (magnetic) | M (kinetic) | — | Binding energy |
| Energy storage 2 | C (electric) | K/spring (potential) | — | Nuclear potential well |
| Energy dissipation | R | Damper/friction | Decay (irreversible) | Absorption |
| Lumped assumption | Size << wavelength | Rigid body | Single nucleus | Point kinetics |
| Breaks down when | High freq / large | Flexible / relativistic | Bulk material | Spatial flux matters |

## Domain Coupling (Cross-Domain Interactions)

These are the boundaries where one domain's output becomes another domain's input:

### Common Coupling Chains in Engineering:

1. **Electrical → Thermal → Mechanical → Electrical**
   - Power dissipation (I²R) → heat → thermal expansion → resistance change
   - This is why derating curves exist

2. **Electrical → Mechanical (intentional)**
   - Motors, solenoids, speakers, piezo actuators
   - Back-EMF couples mechanical state back into electrical

3. **Mechanical → Electrical (intentional)**
   - Generators, microphones, piezo sensors, dynamos

4. **Thermal → Electrical**
   - Thermocouples, thermistors, semiconductor junction voltage drift
   - Thermal noise (Johnson-Nyquist noise)

5. **Electrical → Optical**
   - LEDs, lasers, displays

6. **Optical → Electrical**
   - Photodiodes, solar cells, cameras

7. **Mechanical → Thermal**
   - Friction → heat
   - Vibration damping → heat

8. **Electrical → Acoustic**
   - Speakers, buzzers, ultrasonic transducers

9. **Acoustic → Electrical**
   - Microphones, ultrasonic sensors

### Coupling at Distance (when lumped breaks down):

- Long wire runs: voltage drop (electrical) depends on physical length (mechanical/spatial)
- Signal integrity: propagation delay becomes relevant (LEA → distributed)
- Thermal management: heat must travel spatially to a sink (lumped thermal → distributed thermal)
- EMI: electrical radiates into space (LEA → Maxwell's full equations)

## Key Insight

The same mathematical structure (differential equations, lumped vs. distributed, time vs. frequency domain) appears in every force. The physics is different but the engineering patterns repeat. Mastering the pattern in one domain transfers to all others with a variable swap.

For practical design: most problems live in LEA (electrical) + lumped mechanical + lumped thermal. The skill is knowing where domains couple and when you've hit a boundary that forces you up a level (lumped → distributed → full field equations).
