# Tensor Framework MCP Server — Architecture Document

## Overview

A personal MCP server that provides a structural completeness linter for cross-domain energy path topology in cyber-physical system designs. Used within Claude Code conversations to flag unhandled energy paths, missing adjacencies, and incomplete domain considerations.

**What it is:** A checklist-driven tool that ensures every energy path in a design is accounted for — every face has adjacency, every block has a declared byproduct, every byproduct chain reaches a terminal boundary.

**What it is NOT:** A numerical simulator, a physics engine, or a quantitative convergence checker. It does not do math or check magnitudes. It checks structural completeness.

**Primary user:** An AI agent (Claude/Opus) in a Claude Code session, designing a cyber-physical system in conversation with a human.

---

## MCP Server Identity

- **Name:** tensor-framework
- **Installation:** Global (personal MCP server, available in all Claude Code sessions)
- **Design file storage:** `~/.tensor-framework/designs/{system_name}.md`
- **Each design file:** Structured markdown, human-readable, parseable by server

---

## Tools (4 total)

### Tool 1: `create_system`

**Purpose:** Initialize a new design with a valid, populated starter structure (builder pattern). Not a blank template — a working minimal system the agent extends.

**Parameters:**
| Param | Type | Required | Description |
|---|---|---|---|
| name | string | yes | System identifier (used as filename) |
| description | string | yes | What this system does (one sentence) |
| source_domain | string | yes | Primary input domain (e.g., "electrical") |
| source_magnitude | string | no | Descriptive magnitude (e.g., "20mA @ 3.2V") |
| desired_output_domain | string | yes | What the system should produce (e.g., "optical") |

**Behavior:**
1. Creates `~/.tensor-framework/designs/{name}.md`
2. Populates with: one source boundary, one source node, one output boundary
3. Marks the desired transformation path
4. Returns: file path + initial state summary + first flag ("source node has no faces defined yet")

**Validation:**
- Name must be unique (won't overwrite existing)
- source_domain and desired_output_domain must be from the enumerated domain list

---

### Tool 2: `define`

**Purpose:** Structurally safe mutations to the design file. The agent describes what to add/modify, the tool validates and places it correctly.

**Parameters:**
| Param | Type | Required | Description |
|---|---|---|---|
| system_name | string | yes | Which design to modify |
| action | string | yes | One of: add_node, add_face, add_adjacency, add_boundary, set_tensor_entry, remove_node, remove_face, remove_adjacency |
| params | object | yes | Action-specific parameters (see below) |

**Action: add_node**
```json
{
  "id": "N2",
  "material": "GaN",
  "description": "LED die — primary transformation element"
}
```

**Action: add_face**
```json
{
  "node_id": "N2",
  "face_id": "N2_top",
  "orientation": "normal_up",
  "area_description": "top surface of die, 1mm²"
}
```

**Action: set_tensor_entry**
```json
{
  "face_id": "N2_top",
  "behavior": "pass",
  "domain": "optical",
  "direction": "normal",
  "rate": "all-rates",
  "rating": "20mW @ 450nm",
  "byproduct_domain": null
}
```

For block behavior:
```json
{
  "face_id": "N2_anode",
  "behavior": "block",
  "domain": "electrical",
  "direction": "normal",
  "rate": "mid-freq",
  "rating": "20mA @ 3.2V",
  "byproduct_domain": "optical",
  "byproduct_split": "30%"
}
```
Note: A single block event can have multiple tensor entries if it splits to multiple byproduct domains (e.g., 30% optical + 70% thermal = two entries on same face).

**Action: add_adjacency**
```json
{
  "face_a": "N2_top",
  "face_b": "N7_inner",
  "type": "field",
  "medium": "air",
  "distance": "0.5mm"
}
```
Types: "contact", "gap", "field"

**Action: add_boundary**
```json
{
  "id": "B3",
  "type": "ambient_thermal",
  "description": "Room air, 25°C"
}
```
Boundary types: "ambient_thermal", "electrical_ground", "electrical_source", "free_space_optical", "free_space_em", "fixed_frame_mechanical", "open_air_acoustic"

**Action: remove_node / remove_face / remove_adjacency**
```json
{
  "id": "N2"
}
```
Cascading: removing a node removes its faces and their adjacencies.

**Behavior:**
1. Validates the action against current state (e.g., can't add face to nonexistent node)
2. Validates enumerations (domain must be in list, behavior must be pass/block/buffer, etc.)
3. Updates the design file
4. Returns: confirmation + brief summary of what changed + count of current flags

**Validation rules:**
- Node IDs must be unique
- Face IDs must be unique
- Face must belong to an existing node
- Adjacency must reference existing faces or boundaries
- Domain must be from enumerated list: electrical, thermal, mechanical-translational, mechanical-rotational, acoustic, optical, chemical, magnetic, em-radiated
- Behavior must be: pass, block, buffer
- Direction must be: normal, tangential, omnidirectional
- Rate must be: dc-static, low-freq, mid-freq, high-freq, impulse, all-rates
- Block entries must have byproduct_domain specified
- byproduct_domain must be a physically valid transformation (checked against hardcoded matrix)

---

### Tool 3: `analyze`

**Purpose:** Read the design file, trace all energy paths from sources, report structural completeness.

**Parameters:**
| Param | Type | Required | Description |
|---|---|---|---|
| system_name | string | yes | Which design to analyze |

**Behavior:**
1. Reads the design file
2. Identifies all source boundaries (where energy enters)
3. Traces forward through adjacencies:
   - Pass → follow to adjacent face, continue
   - Block → spawn byproduct path(s) in declared domain(s), continue tracing each
   - Buffer → same domain continues, flag rate transformation, continue
4. For each path, check:
   - Does it terminate at a boundary? (green)
   - Does it hit a face with no adjacency? (flag: unhandled)
   - Does it hit a face with no tensor entry for this domain? (flag: undefined behavior)
   - Does it loop back to a previous node? (flag: loop detected)
5. Returns: completeness report as markdown

**Output format (markdown):**

```markdown
# Completeness Report: {system_name}

## Summary
- Total nodes: X
- Total faces: X
- Total paths traced: X
- Terminated (green): X
- Unhandled (red): X
- Undefined behavior (yellow): X
- Loops detected: X

## Desired Path
{source} → ... → {output boundary}: COMPLETE / INCOMPLETE

## All Traced Paths
### Path 1 (green)
B1 → N1_left [pass electrical] → N1_right → N3_top [pass electrical] → ... → B2 ✓

### Path 2 (red — unhandled)
N2_anode [block electrical → thermal 70%] → N2_bottom [pass thermal] → ??? NO ADJACENCY DEFINED

## Flags
1. N2_bottom: thermal output has no adjacency — what is below this face?
2. N8_seam: no tensor entry for acoustic domain — does sound pass through here?
3. Loop detected: N2 → N5 → N6 → (thermal expansion) → N6_mount → ... → N2 (via mechanical stress)

## Structural Gaps
- Nodes with undefined faces: [N4]
- Faces with no tensor entries: [N4_top, N4_bottom]
- Faces with no adjacency: [N2_bottom, N7_outer]
```

**Tracing algorithm:**

```
function trace(start_face, domain, path_so_far):
  if start_face is boundary:
    record path as TERMINATED
    return

  if start_face in path_so_far:
    record path as LOOP
    return

  tensor = get_tensor_entry(start_face, domain)

  if tensor is None:
    record path as UNDEFINED BEHAVIOR at this face
    return

  if tensor.behavior == "pass":
    next_face = get_adjacent(start_face)
    if next_face is None:
      record path as UNHANDLED
      return
    trace(next_face, domain, path_so_far + [start_face])

  if tensor.behavior == "block":
    for each byproduct in tensor.byproducts:
      // byproduct exits from which face?
      // Rule: byproduct exits from faces of same node that have adjacency in byproduct domain
      exit_faces = find_exit_faces(start_face.parent_node, byproduct.domain)
      if exit_faces is empty:
        record UNHANDLED byproduct
      for each exit_face in exit_faces:
        trace(exit_face, byproduct.domain, path_so_far + [start_face])

  if tensor.behavior == "buffer":
    // same domain, different rate, continues forward
    next_face = get_adjacent(start_face)
    if next_face is None:
      record path as UNHANDLED
      return
    trace(next_face, domain, path_so_far + [start_face])
```

**Exit face resolution for byproducts:**
When a block event produces a byproduct, the byproduct needs to exit from some face of the same node. The tool looks for faces on that node that:
1. Have a tensor entry with behavior=pass and the byproduct's domain
2. OR have adjacency to another node/boundary

If multiple exit faces qualify, the path branches. If none qualify, it's flagged as unhandled.

---

### Tool 4: `suggest`

**Purpose:** Given current design state and flags, provide prioritized considerations — what the designer should think about next.

**Parameters:**
| Param | Type | Required | Description |
|---|---|---|---|
| system_name | string | yes | Which design to provide suggestions for |

**Behavior:**
1. Reads current design file
2. Reads current flags (runs analyze internally or uses cached results)
3. Generates suggestions based on:
   - Unhandled paths (highest priority)
   - Nodes with incomplete face definitions
   - Missing domains not yet considered (e.g., no chemical considerations anywhere)
   - Common patterns from transformation matrix (e.g., "you have electrical→thermal but no thermal path to ambient")
4. Returns: prioritized suggestion list as markdown

**Output format:**

```markdown
# Suggestions: {system_name}

## Priority 1 — Unhandled Energy Paths
1. **N2 bottom face outputs thermal (70% of 64mW input)**
   No adjacency defined. What material is below the die?
   Common solutions: thermal via, thermal pad, direct copper contact to heatsink.

2. **N7 outer face passes optical to...?**
   No boundary defined after lens. Add a free_space_optical boundary if light exits the system here.

## Priority 2 — Incomplete Nodes
3. **N4 (FR4 substrate) has no faces defined.**
   FR4 typically needs: top surface, bottom surface, edge faces.
   Consider: does it pass or block thermal? Does it provide mechanical structure?

## Priority 3 — Unconsidered Domains
4. **No chemical domain entries anywhere in the system.**
   Is this system exposed to moisture, corrosion, or reactive environments?
   If yes: which faces are exposed? If no: this can be ignored.

5. **No acoustic domain entries.**
   Does this system produce or receive sound? If it has mechanical vibration, acoustic radiation is likely.

## Priority 4 — Common Patterns
6. **Electrical source → thermal byproduct exists, but no feedback path modeled.**
   In most real systems, temperature affects electrical properties (resistance drift, efficiency change).
   Consider: does thermal buildup at N2 affect its electrical behavior? If yes, model the loop.
```

**Suggestion generation rules (hardcoded):**

1. Any unhandled path → suggest adjacency or boundary
2. Any node with no faces → suggest common faces for that material type
3. For each domain in the enumeration: if zero tensor entries reference it → ask if it's relevant
4. For any block with thermal byproduct: check if there's a path to ambient_thermal → if not, suggest thermal management
5. For any node with both electrical input and thermal output: suggest checking for thermal→electrical feedback loop
6. For any mechanical boundary adjacent to system: suggest checking for vibration/shock paths inward

---

## Design File Format

Each design is stored as structured markdown at `~/.tensor-framework/designs/{name}.md`

```markdown
# System: {name}

## Description
{description}

## Desired Transformation
Source: {source_domain} → Output: {desired_output_domain}

## Boundaries
| ID | Type | Description |
|---|---|---|
| B1 | electrical_source | 3.2V DC supply |
| B2 | electrical_ground | Return path |
| B3 | ambient_thermal | Room air, 25°C |
| B4 | free_space_optical | Light exits system |

## Nodes
| ID | Material | Description |
|---|---|---|
| N1 | Copper | Trace — carries current to LED |
| N2 | GaN | LED die — primary transformation |
| N3 | SAC305 | Solder joint |

## Faces
| Face ID | Node | Orientation | Area |
|---|---|---|---|
| N1_left | N1 | input from B1 | trace cross-section |
| N1_right | N1 | output to N3 | trace cross-section |
| N2_anode | N2 | input from N3 | bond pad |
| N2_top | N2 | upward | die top surface, 1mm² |
| N2_bottom | N2 | downward | die bottom surface |

## Tensor Entries
| Face ID | Behavior | Domain | Direction | Rate | Rating | Byproduct Domain | Byproduct Split |
|---|---|---|---|---|---|---|---|
| N1_left | pass | electrical | normal | all-rates | 1A max | — | — |
| N1_right | pass | electrical | normal | all-rates | 1A max | — | — |
| N2_anode | block | electrical | normal | mid-freq | 20mA @ 3.2V | optical | 30% |
| N2_anode | block | electrical | normal | mid-freq | 20mA @ 3.2V | thermal | 70% |
| N2_top | pass | optical | normal | all-rates | 20mW @ 450nm | — | — |
| N2_bottom | pass | thermal | normal | all-rates | 44mW | — | — |

## Adjacencies
| Face A | Face B | Type | Medium | Distance |
|---|---|---|---|---|
| B1 | N1_left | contact | — | — |
| N1_right | N3_top | contact | — | — |
| N3_bottom | N2_anode | contact | — | — |
| N2_top | N7_inner | field | air | 0.5mm |
| N7_outer | B4 | gap | air | — |
| N2_bottom | N5_top | contact | — | — |
| N5_bottom | N6_top | contact | — | — |
| N6_fins | B3 | gap | air (convection) | — |
```

---

## Hardcoded Core Logic

### Enumerated Domains
```
electrical, thermal, mechanical-translational, mechanical-rotational,
acoustic, optical, chemical, magnetic, em-radiated
```

### Enumerated Behaviors
```
pass, block, buffer
```

### Enumerated Directions
```
normal, tangential, omnidirectional
```

### Enumerated Rates
```
dc-static, low-freq, mid-freq, high-freq, impulse, all-rates
```

### Enumerated Boundary Types
```
electrical_source, electrical_ground, ambient_thermal,
free_space_optical, free_space_em, fixed_frame_mechanical, open_air_acoustic
```

### Enumerated Adjacency Types
```
contact, gap, field
```

### Transformation Matrix (valid block byproducts)

This matrix defines which domain→domain transitions are physically possible. The `define` tool rejects any block entry whose byproduct_domain is not a valid column for its input domain row.

```
electrical    → [thermal, optical, mechanical-translational, mechanical-rotational, acoustic, magnetic, em-radiated, chemical]
thermal       → [electrical, mechanical-translational, mechanical-rotational, optical, acoustic, magnetic, em-radiated, chemical]
mechanical-*  → [thermal, electrical, optical, acoustic, magnetic, chemical]
optical       → [thermal, electrical, optical, mechanical-translational, acoustic, chemical]
acoustic      → [thermal, electrical, mechanical-translational, optical, chemical]
magnetic      → [thermal, electrical, mechanical-translational, mechanical-rotational, optical, em-radiated]
em-radiated   → [thermal, electrical, mechanical-translational, optical, chemical]
chemical      → [thermal, electrical, mechanical-translational, optical, acoustic, em-radiated]
```

---

## Validation Rules (enforced by `define`)

1. Node IDs must be unique within a system
2. Face IDs must be unique within a system
3. A face must reference an existing node
4. An adjacency must reference existing faces or boundaries
5. Domain values must be from the enumerated list
6. Behavior values must be: pass, block, buffer
7. Direction values must be from the enumerated list
8. Rate values must be from the enumerated list
9. Block entries MUST have byproduct_domain specified
10. byproduct_domain must be valid per transformation matrix
11. Buffer entries must NOT have byproduct_domain (same domain continues)
12. Pass entries must NOT have byproduct_domain (same domain continues)
13. Byproduct split percentages on a single face for a single input domain should sum to ≤100%
14. Boundaries cannot have tensor entries (they are terminals)
15. Removing a node cascades: removes its faces and their adjacencies

---

## Tracing Algorithm (used by `analyze`)

```
INPUT: design file (parsed)
OUTPUT: completeness report

1. Find all source boundaries (electrical_source, etc.)
2. For each source boundary:
   a. Find adjacency from this boundary → first face
   b. Determine domain (from boundary type)
   c. Call trace(first_face, domain, path=[boundary])

TRACE(face, domain, path):
  // Termination checks
  if face is a boundary:
    RECORD: path is COMPLETE (green)
    return
  if face is already in path:
    RECORD: LOOP detected
    return

  // Get tensor entry for this domain on this face
  entry = lookup_tensor(face, domain)

  if entry is None:
    RECORD: UNDEFINED BEHAVIOR — face has no entry for this domain
    return

  switch entry.behavior:
    case PASS:
      next = get_adjacent_faces(face) excluding the face we came from
      if next is empty:
        RECORD: UNHANDLED — path ends with no adjacency
        return
      for each next_face in next:
        TRACE(next_face, domain, path + [face])

    case BLOCK:
      for each byproduct in entry.byproducts:
        // Find exit faces on same node for byproduct domain
        exit_faces = faces_of_node(face.node) where:
          - face has tensor entry with domain == byproduct.domain AND behavior == pass
          - OR face has adjacency to another node/boundary
          - AND face is not the current face
        if exit_faces is empty:
          RECORD: UNHANDLED BYPRODUCT — no exit path for {byproduct.domain} from node {face.node}
        for each exit_face in exit_faces:
          TRACE(exit_face, byproduct.domain, path + [face])

    case BUFFER:
      // Same domain continues, rate changes (noted but not enforced at MVP)
      next = get_adjacent_faces(face) excluding the face we came from
      if next is empty:
        RECORD: UNHANDLED — buffered path ends with no adjacency
        return
      for each next_face in next:
        TRACE(next_face, domain, path + [face])

3. Compile all recorded paths into report
4. Generate structural gap analysis:
   - Nodes with no faces defined
   - Faces with no tensor entries
   - Faces with no adjacencies
   - Domains never referenced in any tensor entry
```

---

## File System Layout

```
~/.tensor-framework/
├── designs/
│   ├── led_on_pcb.md
│   ├── motor_driver.md
│   └── sensor_array.md
├── server.config          ← minimal config (port, log level)
└── logs/
    └── ...
```

---

## Technology Decisions (to be finalized at sprint start)

- **Language/runtime:** TBD (considerations: must support MCP protocol, markdown parsing, graph traversal)
- **MCP protocol version:** Latest stable
- **Testing:** The LED example from this document is the primary acceptance test
- **Installation:** Global via npm/pip/cargo (TBD based on language choice)

---

## Out of Scope for MVP (documented for future)

1. **Convergence report** — quantitative analysis requiring magnitudes (see: convergence_report_spec.md)
2. **Material library database** — built-in material properties, known combinations, templating
3. **KiCad/Fusion import** — parse existing designs into tensor format
4. **Visualization** — graph rendering, path highlighting
5. **Multi-system composition** — linking subsystems together
6. **Undo/history within tool** — git handles version history of the .md files
7. **Collaborative editing** — single user assumed

---

## Acceptance Criteria

The MVP is complete when:

1. `create_system` generates a valid, parseable design file with starter structure
2. `define` can add/remove all entity types with full validation
3. `analyze` correctly traces the LED example and produces a completeness report matching the worked example in our framework documentation
4. `suggest` produces relevant, prioritized suggestions for incomplete designs
5. The server installs globally and is accessible from any Claude Code session
6. An AI agent can use the four tools in conversation to build up the LED example from scratch and arrive at an all-green completeness report
7. The design file is human-readable markdown that can be discussed in any conversation without the tool present
