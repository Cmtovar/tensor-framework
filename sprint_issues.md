# Sprint Issues — Tensor Framework MVP

## Issue Tracker

All issues for the first sprint to deliver the MVP completeness linter.

---

## Issue #1: Project Setup & MCP Server Scaffold

**Priority:** P0 (blocker for all other work)
**Estimate:** Small

**Description:**
Initialize the MCP server project with chosen language/runtime, package structure, and MCP protocol integration. Server should start, register tools, and respond to tool calls (even if tools return placeholder responses).

**Acceptance Criteria:**
- [ ] Language/runtime chosen and documented
- [ ] Project structure created (src, tests, config)
- [ ] MCP server starts and connects to Claude Code
- [ ] Four tools registered with names and descriptions
- [ ] Each tool accepts a call and returns a placeholder response
- [ ] Server can be installed globally
- [ ] README with setup instructions

**Dependencies:** None (first issue)

---

## Issue #2: Design File Format — Parser & Writer

**Priority:** P0 (blocker for tools)
**Estimate:** Medium

**Description:**
Implement the structured markdown design file format. Must be able to:
- Write a new design file with all sections (boundaries, nodes, faces, tensor entries, adjacencies)
- Parse an existing design file back into internal data structures
- Round-trip: write → parse → write produces identical file

**Acceptance Criteria:**
- [ ] Data model defined (internal types for Node, Face, TensorEntry, Adjacency, Boundary)
- [ ] Writer: given data model, produces correctly formatted .md file
- [ ] Parser: given .md file, produces data model
- [ ] Round-trip test passes (write → parse → write = identical)
- [ ] Handles empty sections gracefully
- [ ] File stored at `~/.tensor-framework/designs/{name}.md`
- [ ] Directory created if not exists

**Dependencies:** #1 (needs project structure)

---

## Issue #3: Enumeration & Transformation Matrix

**Priority:** P0 (blocker for validation)
**Estimate:** Small

**Description:**
Hardcode all enumerations and the transformation matrix as constants in the server. These are the reference data that validation and analysis depend on.

**Acceptance Criteria:**
- [ ] All domains enumerated: electrical, thermal, mechanical-translational, mechanical-rotational, acoustic, optical, chemical, magnetic, em-radiated
- [ ] All behaviors enumerated: pass, block, buffer
- [ ] All directions enumerated: normal, tangential, omnidirectional
- [ ] All rates enumerated: dc-static, low-freq, mid-freq, high-freq, impulse, all-rates
- [ ] All boundary types enumerated: electrical_source, electrical_ground, ambient_thermal, free_space_optical, free_space_em, fixed_frame_mechanical, open_air_acoustic
- [ ] All adjacency types enumerated: contact, gap, field
- [ ] Transformation matrix implemented: given input domain, returns list of valid byproduct domains
- [ ] Validation function: is_valid_transformation(from_domain, to_domain) → bool

**Dependencies:** #1

---

## Issue #4: Tool — `create_system`

**Priority:** P1
**Estimate:** Small

**Description:**
Implement the `create_system` tool. Takes system name, description, source domain, desired output domain. Generates a valid starter design file using the builder pattern — not blank, but minimally populated with source boundary, output boundary, and a placeholder node.

**Acceptance Criteria:**
- [ ] Accepts parameters: name, description, source_domain, desired_output_domain, optional source_magnitude
- [ ] Validates: name is unique, domains are from enumerated list
- [ ] Creates design file at `~/.tensor-framework/designs/{name}.md`
- [ ] File contains: description, desired transformation, source boundary, output boundary, one placeholder node
- [ ] Returns: file path, initial state summary, first flag ("source node has no faces defined")
- [ ] Rejects if file already exists (no overwrite)

**Dependencies:** #2, #3

---

## Issue #5: Tool — `define` (add operations)

**Priority:** P1
**Estimate:** Large

**Description:**
Implement the `define` tool for all add/set operations: add_node, add_face, set_tensor_entry, add_adjacency, add_boundary. Each operation validates input against enumerations, transformation matrix, and current state, then updates the design file.

**Acceptance Criteria:**
- [ ] add_node: creates node with id, material, description. Validates unique ID.
- [ ] add_face: creates face on existing node. Validates node exists, face ID unique.
- [ ] set_tensor_entry: adds tensor entry to existing face. Validates all enumerations. Block entries must have byproduct_domain. Byproduct validated against transformation matrix.
- [ ] add_adjacency: connects two faces/boundaries. Validates both exist. Validates type enum.
- [ ] add_boundary: creates boundary. Validates type enum, unique ID.
- [ ] All operations update the design file immediately
- [ ] All operations return confirmation + current flag count
- [ ] Rejects malformed input with clear error message

**Dependencies:** #2, #3, #4

---

## Issue #6: Tool — `define` (remove operations)

**Priority:** P2
**Estimate:** Small

**Description:**
Implement remove operations: remove_node, remove_face, remove_adjacency. Cascading: removing a node removes its faces and their adjacencies.

**Acceptance Criteria:**
- [ ] remove_node: removes node, cascades to faces and adjacencies
- [ ] remove_face: removes face, cascades to adjacencies referencing it
- [ ] remove_adjacency: removes single adjacency
- [ ] Returns confirmation + updated state summary
- [ ] Rejects if ID doesn't exist

**Dependencies:** #5

---

## Issue #7: Tool — `analyze` (path tracing)

**Priority:** P1
**Estimate:** Large

**Description:**
Implement the `analyze` tool. Reads design file, traces all energy paths from source boundaries through the topology, and produces a completeness report.

**Acceptance Criteria:**
- [ ] Identifies all source boundaries
- [ ] Traces from each source through adjacencies
- [ ] Handles pass: follows to next adjacent face
- [ ] Handles block: spawns byproduct paths, finds exit faces on same node
- [ ] Handles buffer: continues same domain to next face
- [ ] Detects termination at boundary (green)
- [ ] Detects no adjacency (unhandled — red)
- [ ] Detects no tensor entry for arriving domain (undefined — yellow)
- [ ] Detects loops (face visited twice in same path)
- [ ] Produces markdown completeness report matching format in architecture doc
- [ ] Reports structural gaps: nodes without faces, faces without entries, faces without adjacency
- [ ] Reports domains never referenced

**Dependencies:** #2, #3, #5

---

## Issue #8: Tool — `suggest`

**Priority:** P2
**Estimate:** Medium

**Description:**
Implement the `suggest` tool. Reads current design state and flags, generates prioritized suggestions for what the designer should address next.

**Acceptance Criteria:**
- [ ] Priority 1: lists all unhandled paths with context (what domain, what face, what's missing)
- [ ] Priority 2: lists nodes with incomplete faces
- [ ] Priority 3: identifies domains not yet referenced anywhere in the design
- [ ] Priority 4: applies common patterns (electrical→thermal present but no path to ambient? flag it)
- [ ] Output is markdown, conversational, actionable
- [ ] Suggestions reference specific node/face IDs so the agent can act on them
- [ ] Includes "common solutions" hints from hardcoded knowledge (e.g., "thermal via, thermal pad, heatsink")

**Dependencies:** #7

---

## Issue #9: Integration Test — LED Example

**Priority:** P1
**Estimate:** Medium

**Description:**
End-to-end test that builds the LED example from the framework documentation using all four tools in sequence. Verifies that the system produces the expected completeness report.

**Acceptance Criteria:**
- [ ] Test calls `create_system` for the LED
- [ ] Test calls `define` repeatedly to build up all nodes, faces, tensor entries, adjacencies
- [ ] Test calls `analyze` mid-way — verifies unhandled paths are flagged
- [ ] Test calls `suggest` mid-way — verifies relevant suggestions appear
- [ ] Test completes the design (adds thermal path, boundaries, etc.)
- [ ] Test calls `analyze` at end — verifies all-green report
- [ ] Test calls `suggest` at end — verifies no critical suggestions remain
- [ ] Design file matches expected structure

**Dependencies:** #4, #5, #7, #8

---

## Issue #10: MCP Tool Descriptions & Agent Usability

**Priority:** P1
**Estimate:** Small

**Description:**
Write the MCP tool descriptions that will be visible to AI agents. These descriptions determine whether an agent knows WHEN and HOW to use each tool. Must be clear, concise, and include trigger conditions.

**Acceptance Criteria:**
- [ ] Each tool has a description that says WHEN to use it (not just what it does)
- [ ] Parameter descriptions are clear with examples
- [ ] Tool responses include "what to do next" guidance
- [ ] Tested: given tool descriptions alone, can an agent figure out the workflow?
- [ ] No jargon that requires prior knowledge of the framework (the tool teaches through use)

**Dependencies:** #4, #5, #7, #8 (needs working tools to refine descriptions)

---

## Sprint Summary

| Issue | Title | Priority | Size | Depends On |
|---|---|---|---|---|
| #1 | Project Setup & MCP Scaffold | P0 | Small | — |
| #2 | Design File Parser & Writer | P0 | Medium | #1 |
| #3 | Enumerations & Transformation Matrix | P0 | Small | #1 |
| #4 | Tool: create_system | P1 | Small | #2, #3 |
| #5 | Tool: define (add operations) | P1 | Large | #2, #3, #4 |
| #6 | Tool: define (remove operations) | P2 | Small | #5 |
| #7 | Tool: analyze (path tracing) | P1 | Large | #2, #3, #5 |
| #8 | Tool: suggest | P2 | Medium | #7 |
| #9 | Integration Test — LED Example | P1 | Medium | #4, #5, #7, #8 |
| #10 | MCP Tool Descriptions | P1 | Small | #4, #5, #7, #8 |

## Critical Path

```
#1 → #2 → #5 → #7 → #9
#1 → #3 ↗
```

Issues #1, #2, #3 are blockers. #5 and #7 are the bulk of the work. #9 validates everything together.

## Parallel Work Possible

- #2 and #3 can be done in parallel (both depend only on #1)
- #6 and #8 can be done in parallel after their dependencies
- #10 can be drafted early and refined after tools work

---

## Definition of Done (Sprint)

The sprint is COMPLETE when:
1. All P0 and P1 issues are closed
2. Integration test (#9) passes end-to-end
3. Server installs globally and all four tools are callable from Claude Code
4. An AI agent can build the LED example from scratch using only the tools
5. The design file is readable and discussable without the tool present
