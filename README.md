# jkershawrh — Governed AI on Red Hat + Intel

**7 groups, 1 namespace.** `jkershawrh` hosts Red Hat AI Quickstarts, Intel Flightpath/Launchpad labs, robotics/physical-AI, and OSS foundations that compose into provable governance on OpenShift.

> **All groups are logical (GitHub Lists + topics).** No URLs changed — `github.com/jkershawrh/<repo>` is canonical. See [Reorg notes](#reorg-notes).

---

### 1 — Core Flagship — Governed Inference Platform
*One deploy. Route → Price → Prove. Every agent consumes via MCP.*

| Repo | Role |
| :--- | :--- |
| [`governed-ai-platform`](https://github.com/jkershawrh/governed-ai-platform) | One-command VERGE + ARE + Postgres + Kafka on OpenShift (MCP gateway) |
| [`are-immutable-ledger`](https://github.com/jkershawrh/are-immutable-ledger) | Immutable hash-chain + proof receipts (Rust) |
| [`gcl-oss`](https://github.com/jkershawrh/gcl-oss) | Proposal-only governance contracts |
| [`guardian`](https://github.com/jkershawrh/guardian) | Rust OPA sidecar — policy + MCP gating |
| [`verge`](https://github.com/jkershawrh/verge) + [`verge-docs`](https://github.com/jkershawrh/verge-docs) | Verified execution substrate |
| [`governed-agent-fabric`](https://github.com/jkershawrh/governed-agent-fabric) | Workload qualification testbed |
| [`agent-passport`](https://github.com/jkershawrh/agent-passport) | Scoped, short-lived, revocable agent credentials (Go) |

Composed lab: [`governed-inference-lab`](https://github.com/jkershawrh/governed-inference-lab) lives in **Launchpad** (below) — it demonstrates this platform end-to-end.

### 2 — Red Hat AI Quickstarts (docs.redhat.com/learn/ai-quickstarts)
*Atomic, productized quickstarts. Each is an `ai-quickstart-pub` publish candidate.*

`semantic-routing-quickstart` · `token-cost-accounting-quickstart` · `evidence-gate-quickstart` · `agent-authority-quickstart` · `agent-passport-quickstart` · `key-broker-quickstart` · `key-usage-anomaly-quickstart` · `value-evidence-quickstart` · `credential-lease-quickstart` · `are-ledger-quickstart` · `solution-advisor-quickstart` · `agent-reliability-quickstart`

Tooling: [`ai-quickstart-pub`](https://github.com/jkershawrh/ai-quickstart-pub) · [`quickstart-intake`](https://github.com/jkershawrh/quickstart-intake) · [`quickstart-onboard`](https://github.com/jkershawrh/quickstart-onboard)

### 3 — Intel Flightpath / Launchpad — Learning Paths & Labs ★
*Red Hat + Intel enablement. Sovereign + Virt + Agentic learning experiences that run on Xeon 6 / Gaudi 3 + OpenShift.*

| Repo | Track |
| :--- | :--- |
| [`intel-ai-launchpad`](https://github.com/jkershawrh/intel-ai-launchpad) | **PRIVATE** product roadmap + evidence (source of truth; Intel mirrors) |
| [`launchpad`](https://github.com/jkershawrh/launchpad) | **PUBLIC** Gaudi 3 demo platform — one-click partner demos |
| [`governed-inference-lab`](https://github.com/jkershawrh/governed-inference-lab) | **Launchpad Lab (75min):** Route, Price, Prove — composes `semantic-routing` + `token-cost` + `evidence-gate` on execution cluster |
| [`sovereign-ai-lab`](https://github.com/jkershawrh/sovereign-ai-lab) | 7-layer sovereign AI reference (TDX proof chain) |
| `sovereign-ai-101`/`201`/`301`/`401`/`501` | Progressive learning path (101 → 501) |
| `virtualization-ai-foundations`/`201`/`301`/`401`/`501` | Virt + AI on OpenShift Virtualization + Intel |
| `agentic-ai-101`/`601` + `agentic-scale-501` | Governed agentic workflows + earned authority |
| [`intel-xeon6-ai-agent-201`](https://github.com/jkershawrh/intel-xeon6-ai-agent-201) | Xeon 6 201 lab (canonical showroom source) |
| [`ai-portfolio`](https://github.com/jkershawrh/ai-portfolio) | 8-layer stack map + hyperscaler comparison |
| `ocp-virt-roadshow-2026-showroom` | OCP Virt roadshow (4.21) |

### 4 — Robotics & Physical AI — Abacaba / AERIS / EVY
*Red Hat-primary, Intel-focused autonomy. Frozen contracts + simulator proof → hardware handoff.*

`physical-ai-autonomy` (frozen spec) · `physical-ai-autonomy-impl` (SIM01 I1-I5) · `abacaba` · `abacaba-autonomy` · `abacaba-cell` · `aeris` (Rust aerospace demo) · `evy-aeris-edge-actions` (EVY×AERIS) · `fleet-lifecycle` (G0-G6 gates) · `from-change-to-work` · `fleet-llm-d` · `solstice` · `napkin`

### 5 — OSS Foundations
*Forkable, independently versioned. Proves governance, compression, trust.*

`are-immutable-ledger` · `gcl-oss` · `guardian` · `geolux-agentic-signature-compromise-drift` · `cascade-compression` · `agentic-memory-cascade` · `sdavl-inference-pool` · `slo-sli-automation` · `shared-enterprise-memory` · `verge` · `synthetic-maas` · `triforce` · `deepfield-*` · `llm-d-*` · `edge-inference-at-scale`

### 6 — Showroom Factory (RHDP)
*The factory that turns quickstarts into RHDP guided labs. Don't confuse with the quickstarts themselves.*

Factory: [`praxis-lab`](https://github.com/jkershawrh/praxis-lab) · `rhdp-ai-layer` · `quickstart-factory` · `quickstart-to-showroom` · `platform-dashboard`

Labs: `showroom-RAG` · `showroom-praxis-ai-gateway` · `showroom-predictive-observability` · `showroom-llm-cpu-serving` · `showroom-vllm-tool-calling` + stubs (see archive list below)

### 7 — Research Incubator + Personal
*Hidden from default search. Not deleted.*

**Incubator:** 40 private `ai-quickstart` stubs from 2026-07-10 (e.g. `confidential-ai-inference`, `cost-aware-request-routing`, `llm-adversarial-falsification`, `hardware-tiered-agent-swarm` …) — tracked in [`research-spine`](https://github.com/jkershawrh/research-spine).

**Personal:** [`arf`](https://github.com/jkershawrh/arf) / `arf-away` · `cognitive-overdrive` (+ public `cognitive-overdrive-framework`) · `governed-quant` · `chip-research-flywheel` · `cascade-production-proof`

---

### Pinned (profile)
`launchpad` · `sovereign-ai-lab` · `are-immutable-ledger` · `gcl-oss` · `verge` · `governed-ai-platform`

### Reorg notes
- **URLs unchanged.** Reorg uses GitHub Lists + topics. `governed-inference-lab` is logically in Launchpad but physically at `github.com/jkershawrh/governed-inference-lab` — Intel mirrors/forks rather than a transfer, so `ai-quickstart-pub` and RHDP links keep working.
- **Topics:** `rh-ai-quickstart` · `launchpad-lab` · `flightpath` · `sovereign-ai` · `robotics` · `oss` · `incubator` · `intel`
- **Archive candidates (empty stubs):** `showroom-agent-authority`, `showroom-agent-passport`, `showroom-evidence-gate`, `showroom-key-broker`, `showroom-semantic-routing`, `showroom-token-cost` (all `description:""`), plus `cascade-platform-ops`, `eval-cards` — archived in this reorg, not deleted (restorable, URLs redirect).
