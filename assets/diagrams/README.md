# Diagrams — built outside ASCII, embedded as images

These SVGs/PNGs are the *visual* representation of each platform's flow. Profile `README.md` embeds them via `<img>` — no ASCII/mermaid in the profile itself.

## Inventory

| Diagram | File | Status |
| :--- | :--- | :--- |
| **00 — Portfolio Map** | `00-portfolio-map.svg` | ⬜ TODO — 7 portfolios flow |
| **01 — Governed AI Platform** | `01-governed-ai-platform.svg` | ⬜ TODO — VERGE+ARE+Guardian+MCP |
| **02 — Governed Inference Lab (Route/Price/Prove)** | `02-governed-inference-lab.svg` | ⬜ TODO — semantic-routing → token-cost → evidence-gate |
| **03 — Launchpad** | `03-launchpad.svg` | ⬜ TODO — Arena control plane → execution clusters |
| **04 — Sovereign AI 7-layer** | `04-sovereign-ai-lab.svg` | ⬜ TODO — TDX → OpenShift → Models → Governance → Proof |
| **05 — Robotics / Physical AI** | `05-robotics.svg` | ⬜ TODO — G0-G6 gates, simulator → hardware handoff |
| **06 — Cascade Family** | `06-cascade.svg` | ⬜ TODO — compression → proof layer → Flightpath lab |
| **07 — Showroom Factory** | `07-showroom-factory.svg` | ⬜ TODO — quickstart → praxis-lab → RHDP |

## How to build

1. Design in Figma / Excalidraw / Eraser (Red Hat palette `#EE0000`, Intel `#0071C5`, dark background `#0F0F0F`).
2. Export `svg` at 2×, place here, keep `kebab-case` naming.
3. Profile README embeds: `<img src="assets/diagrams/01-governed-ai-platform.svg" width="800" />`
4. Commit — profile renders instantly (no mermaid fallback).

## Spec for designer

- Colors: Red Hat `EE0000`, Intel `0071C5`, OpenShift `EE0000`, Rust `CE422B`, OSS `00AA00`.
- Icons: Use Red Hat + Intel logos (top-right lockup), OpenShift hexagon for platform.
- Fonts: Red Hat Display / Text.
