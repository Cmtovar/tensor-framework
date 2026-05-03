# Tensor Framework

An MCP server that provides structural completeness analysis for cross-domain energy path topology in cyber-physical system designs.

## What it does

When designing a physical system (PCB, motor assembly, sensor enclosure, etc.), energy flows through materials and transforms between domains (electrical, thermal, mechanical, optical, etc.). This tool tracks those paths and flags when something is unhandled.

**It answers:** "Have you accounted for every energy path in this design?"

## How it works

1. You describe a system: materials (nodes), contact surfaces (faces), what each face does to energy (tensor entries), and how faces connect (adjacencies)
2. The tool traces energy from source to terminal through all paths
3. It reports: what's complete, what's unhandled, what's undefined

## MCP Tools

| Tool | Purpose |
|---|---|
| `create_system` | Start a new design with a valid starter structure |
| `define` | Add/remove nodes, faces, tensor entries, adjacencies |
| `analyze` | Trace energy paths, produce completeness report |
| `suggest` | Get prioritized recommendations for what to address next |

## Project Status

**In development — MVP sprint.**

See [architecture.md](./architecture.md) for full specification.

Track progress: [MVP v0.1.0 Milestone](https://github.com/Cmtovar/tensor-framework/milestone/1)

## Documentation

- [architecture.md](./architecture.md) — Full system architecture, tool specs, algorithms
- [multi_domain_tensor_framework.md](./multi_domain_tensor_framework.md) — The underlying framework (6 requirements)
- [framework_foundations.md](./framework_foundations.md) — Supporting theory and reasoning
- [material_transformation_examples.md](./material_transformation_examples.md) — Worked examples
- [convergence_report_spec.md](./convergence_report_spec.md) — Post-MVP quantitative feature spec
- [sprint_issues.md](./sprint_issues.md) — Original sprint planning (now tracked in GitHub Issues)

## Tech Stack

- TypeScript / Node.js
- MCP SDK (`@modelcontextprotocol/sdk`)
- Design files stored as structured markdown at `~/.tensor-framework/designs/`
