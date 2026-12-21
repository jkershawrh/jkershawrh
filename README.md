<div align="center">

# Governed AI on Red Hat + Intel

### Provable governance. On your infrastructure. With Intel inside.

[![Red Hat](https://img.shields.io/badge/Red_Hat-EE0000?style=for-the-badge&logo=redhat&logoColor=white)](https://www.redhat.com)
[![Intel](https://img.shields.io/badge/Intel-0071C5?style=for-the-badge&logo=intel&logoColor=white)](https://www.intel.com)
[![OpenShift](https://img.shields.io/badge/OpenShift-EE0000?style=for-the-badge&logo=redhatopenshift&logoColor=white)](https://www.redhat.com/en/technologies/cloud-computing/openshift)
[![Launchpad](https://img.shields.io/badge/Launchpad-Flightpath-00A4CC?style=for-the-badge)](https://github.com/jkershawrh/launchpad)

**7 portfolios · 1 namespace · 0 broken URLs**

`jkershawrh` organizes 159 repos into: **Platform → Quickstarts → Launchpad Labs → Robotics → OSS → Showrooms → Research**

[🚀 Quickstarts](#2--red-hat-ai-quickstarts) · [🎓 Launchpad Labs](#3--intel-flightpath--launchpad) · [🤖 Robotics](#4--robotics--physical-ai) · [🔓 OSS](#5--oss-foundations) · [🏭 Showrooms](#6--showroom-factory-rhdp)

</div>

---

> **How this profile works:** This reorg is *logical* (topics + Lists) — no repo was renamed or moved, so every `github.com/jkershawrh/<repo>` URL still works. See [Reorg notes](#-reorg-notes) at bottom.

### Map — 7 portfolios

|  |  |  |  |
| :---: | :---: | :---: | :---: |
| 🏛️ **Flagship**<br/>VERGE+ARE+Guardian | 🚀 **Quickstarts**<br/>11 atomic → docs.redhat.com | 🎓 **Launchpad**<br/>Sovereign/Virt/Agentic + `governed-inference-lab` | 🤖 **Robotics**<br/>Abacaba/AERIS/EVY |
| 🔓 **OSS**<br/>ledger/cascade/verge | 🏭 **Showroom**<br/>RHDP factory | 🧪 **Research**<br/>incubator + chip | |

> *Flagship governs → Quickstarts prove → Launchpad teaches → Robotics extends → OSS hardens → Showroom delivers.*

---

### 1 — 🏛️ Core Flagship — Governed Platform
*Verifiable execution + tamper-evident proof — one-command on OpenShift, consumed via MCP. Agents propose; the platform governs.*

<p>

[![Platform](https://img.shields.io/badge/governed--ai--platform-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white)](https://github.com/jkershawrh/governed-ai-platform)
[![Ledger](https://img.shields.io/badge/are--immutable--ledger-Rust-CE422B?style=flat-square&logo=rust&logoColor=white)](https://github.com/jkershawrh/are-immutable-ledger)
[![GCL](https://img.shields.io/badge/gcl--oss-governance-00A4CC?style=flat-square)](https://github.com/jkershawrh/gcl-oss)

</p>

| Repo | What it is | Stack |
| :--- | :--- | :--- |
| [**`governed-ai-platform`**](https://github.com/jkershawrh/governed-ai-platform) | One-command deployment — VERGE + ARE + PostgreSQL on OpenShift (MCP gateway, Kafka optional) | `VERGE` · `ARE` · `Postgres` |
| [**`are-immutable-ledger`**](https://github.com/jkershawrh/are-immutable-ledger) | Immutable hash-chain + portable proof receipts | `Rust` · `gRPC` · `116 tests` |
| [**`gcl-oss`**](https://github.com/jkershawrh/gcl-oss) | Proposal-only governance contracts — agents propose, never act directly | `Python` · `CloudEvents` |
| [**`guardian`**](https://github.com/jkershawrh/guardian) | External Rust safety sidecar — OPA + MCP tool gating + audit log | `Rust` · `OPA` |
| [**`verge`**](https://github.com/jkershawrh/verge) · [`verge-docs`](https://github.com/jkershawrh/verge-docs) | Verified Execution & Recursive Graph Evolution | `Substrate` |
| [**`governed-agent-fabric`**](https://github.com/jkershawrh/governed-agent-fabric) | Red Hat-grounded workload qualification + governed execution testbed | `OpenShift` |
| [**`agent-passport`**](https://github.com/jkershawrh/agent-passport) | Scoped, short-lived, revocable credentials for agents | `Go` · `HMAC` |

> 🎓 This platform is *demonstrated* by → [**`governed-inference-lab`**](https://github.com/jkershawrh/governed-inference-lab) (75min, in [Launchpad](#3--intel-flightpath--launchpad)): Route → Price → Prove — composes `semantic-routing` + `token-cost` + `evidence-gate`.

---

### 2 — 🚀 Red Hat AI Quickstarts
*Atomic. Productized. Published to **[docs.redhat.com/learn/ai-quickstarts](https://www.docs.redhat.com/learn/ai-quickstarts)** — canonical published versions live at [github.com/rh-ai-quickstart](https://github.com/rh-ai-quickstart). Repos below are the dev/source versions.*

<p>

[![Quickstarts](https://img.shields.io/badge/RH_AI-Quickstarts-EE0000?style=flat-square&logo=redhat&logoColor=white)](https://www.docs.redhat.com/learn/ai-quickstarts)
[![Catalog](https://img.shields.io/badge/Catalog-rhpds%2Fshowroom-00A4CC?style=flat-square)](https://github.com/rhpds/showroom)

</p>

| Quickstart | One-liner |
| :--- | :--- |
| [`semantic-routing-quickstart`](https://github.com/jkershawrh/semantic-routing-quickstart) | Route every request to the right model by content — no app changes |
| [`token-cost-accounting-quickstart`](https://github.com/jkershawrh/token-cost-accounting-quickstart) | Meter & budget-guard every inference call (FinOps) |
| [`evidence-gate-quickstart`](https://github.com/jkershawrh/evidence-gate-quickstart) | Claims declare their bar *before* measurement — falsification sticks |
| [`agent-authority-quickstart`](https://github.com/jkershawrh/agent-authority-quickstart) | T0 probation → T3 autonomous with HITL |
| [`agent-passport-quickstart`](https://github.com/jkershawrh/agent-passport-quickstart) | Credentials that expire *before* they leak |
| [`key-broker-quickstart`](https://github.com/jkershawrh/key-broker-quickstart) | Kill the long-lived API key — short-lived scoped broker keys |
| [`key-usage-anomaly-quickstart`](https://github.com/jkershawrh/key-usage-anomaly-quickstart) | Detect leaked credential replay (idle/new-source/velocity) |
| [`value-evidence-quickstart`](https://github.com/jkershawrh/value-evidence-quickstart) | Only ROI with baseline + counterfactual + cost-to-realize reaches the portfolio |
| [`credential-lease-quickstart`](https://github.com/jkershawrh/credential-lease-quickstart) | Short-lived credential leases |
| [`are-ledger-quickstart`](https://github.com/jkershawrh/are-ledger-quickstart) | Prove what your agents did — export & verify offline in 5min |
| [`solution-advisor-quickstart`](https://github.com/jkershawrh/solution-advisor-quickstart) | Draft retail AI architectures from workload requirements |

**Publisher:** [`ai-quickstart-pub`](https://github.com/jkershawrh/ai-quickstart-pub) · [`quickstart-intake`](https://github.com/jkershawrh/quickstart-intake) · [`quickstart-onboard`](https://github.com/jkershawrh/quickstart-onboard)
**Canonical:** [github.com/rh-ai-quickstart](https://github.com/rh-ai-quickstart) — published quickstarts | **Dev/source:** repos above in `jkershawrh`

---

### 3 — 🎓 Intel Flightpath / Launchpad
*Red Hat + Intel enablement — Sovereign + Virt + Agentic labs on **Xeon 6 / Gaudi 3 + OpenShift**. Intel runs its own Launchpad instance; this is your Flightpath-tracked source (Intel mirrors `governed-inference-lab`).*

<p>

[![Flightpath](https://img.shields.io/badge/Flightpath-Intel-0071C5?style=flat-square&logo=intel&logoColor=white)](https://github.com/jkershawrh/intel-ai-launchpad)
[![Launchpad](https://img.shields.io/badge/Launchpad-Public-00A4CC?style=flat-square)](https://github.com/jkershawrh/launchpad)
[![Gaudi 3](https://img.shields.io/badge/Gaudi_3-0071C5?style=flat-square)](https://github.com/jkershawrh/launchpad)

</p>

| Repo | Track | Visibility |
| :--- | :--- | :--- |
| [**`intel-ai-launchpad`**](https://github.com/jkershawrh/intel-ai-launchpad) | PRIVATE roadmap + evidence — *source of truth* (Intel mirrors) | `PRIVATE` |
| [**`launchpad`**](https://github.com/jkershawrh/launchpad) | PUBLIC Gaudi 3 demo platform — one-click partner demos | `PUBLIC` |
| [**`governed-inference-lab`**](https://github.com/jkershawrh/governed-inference-lab) | ⭐ **Launchpad Lab (75min): Route, Price, Prove** — semantic-routing + token-cost + evidence-gate | `PUBLIC` |
| [**`sovereign-ai-lab`**](https://github.com/jkershawrh/sovereign-ai-lab) | 7-layer reference — *source build for Sovereign AI 101* (TDX proof chain) | `PUBLIC` |
| `sovereign-ai-101` *(distilled from `sovereign-ai-lab`)* · `201` · `301` · `401` · `501` | Progressive Launchpad Labs 101→501 | `PUBLIC` |
| `virtualization-ai-foundations` · `201` · `301` · `401` · `501` | Hybrid VM + AI on OpenShift Virtualization + Intel | `PUBLIC` |
| `agentic-ai-101` · `601` · `agentic-scale-501` | Governed agentic workflows + earned authority | `PUBLIC` |
| [`intel-xeon6-ai-agent-201`](https://github.com/jkershawrh/intel-xeon6-ai-agent-201) | Xeon 6 201 lab (canonical showroom source) | `PUBLIC` |
| [`ai-portfolio`](https://github.com/jkershawrh/ai-portfolio) | 8-layer stack map + hyperscaler comparison | `PUBLIC` |
| ~~`ocp-virt-roadshow-2026-showroom`~~ | *archived — canonical in `rhpds/ocp-virt-roadshow-2026-showroom`* | `ARCHIVED` |

> All Flightpath repos are tagged `flightpath` + `launchpad-lab` — filter by topic to see just Intel work.

---

### 4 — 🤖 Robotics & Physical AI
*Red Hat-primary, Intel-focused autonomy. Frozen contracts + simulator proof → hardware handoff.*

<p>

[![Robotics](https://img.shields.io/badge/Robotics-Physical_AI-333333?style=flat-square&logo=ros&logoColor=white)](https://github.com/jkershawrh/physical-ai-autonomy)
[![AERIS](https://img.shields.io/badge/AERIS-Aerospace-0071C5?style=flat-square)](https://github.com/jkershawrh/aeris)
[![Abacaba](https://img.shields.io/badge/Abacaba-Autonomy-00A4CC?style=flat-square)](https://github.com/jkershawrh/abacaba)

</p>

| Repo | Role |
| :--- | :--- |
| [`physical-ai-autonomy`](https://github.com/jkershawrh/physical-ai-autonomy) | 🧊 Frozen contracts + acceptance evidence + OpenCode handoff |
| [`physical-ai-autonomy-impl`](https://github.com/jkershawrh/physical-ai-autonomy-impl) | SIM01 integration (I1-I5 impl) |
| [`robotics-abacaba`](https://github.com/jkershawrh/robotics-abacaba) · [`robotics-abacaba-autonomy`](https://github.com/jkershawrh/robotics-abacaba-autonomy) · [`robotics-abacaba-cell`](https://github.com/jkershawrh/robotics-abacaba-cell) | Autonomy SIM family *(renamed from `abacaba*`)* |
| [`robotics-aeris`](https://github.com/jkershawrh/robotics-aeris) | Rust aerospace inspection — cinematic robotics + synthetic proof *(renamed from `aeris`)* |
| [`evy-aeris-edge-actions`](https://github.com/jkershawrh/evy-aeris-edge-actions) | EVY×AERIS — simulator fault controls + Intel/Red Hat handoff |
| [`fleet-lifecycle`](https://github.com/jkershawrh/fleet-lifecycle) | Fleet control plane (G0-G6 gates; G3 in eval) |
| [`from-change-to-work`](https://github.com/jkershawrh/from-change-to-work) | Robotics capability delivery demo + dashboard |
| ~~`solstice`~~ · ~~`fleet-llm-d`~~ | *archived — `fleet-llm-d` canonical is `llm-d-fleet`; `solstice` archived with it* |

> Tagged `robotics` + `physical-ai` — easy to separate from AI labs.

---

### 5 — 🔓 OSS Foundations
*Forkable. Independently versioned. Proves governance, compression, trust.*

<p>

[![OSS](https://img.shields.io/badge/OSS-Open_Source-00AA00?style=flat-square&logo=opensourceinitiative&logoColor=white)](https://github.com/jkershawrh/are-immutable-ledger)
[![Rust](https://img.shields.io/badge/Rust-CE422B?style=flat-square&logo=rust&logoColor=white)](https://github.com/jkershawrh/guardian)

</p>

| Repo | Proof |
| :--- | :--- |
| [`are-immutable-ledger`](https://github.com/jkershawrh/are-immutable-ledger) | Hash-chain, proof receipts — 116 tests |
| [`gcl-oss`](https://github.com/jkershawrh/gcl-oss) | Policy-as-code governance |
| [`guardian`](https://github.com/jkershawrh/guardian) | OPA sidecar (fork preserved) |
| [`cascade-compression`](https://github.com/jkershawrh/cascade-compression) | OSS — Cut LLM cost — 82-99% signals never touch a model |
| [`cascade-production-proof`](https://github.com/jkershawrh/cascade-production-proof) | Proof layer — self-tuning compression with institutional memory (private) |
| [`cascade-flightpath-lab`](https://github.com/jkershawrh/cascade-flightpath-lab) | Flightpath proof — Kafka + cross-corpus measurement for Cascade/GCL/ledger (private) |
| [`agentic-memory-cascade`](https://github.com/jkershawrh/agentic-memory-cascade) | Governed institutional memory |
| [`sdavl-inference-pool`](https://github.com/jkershawrh/sdavl-inference-pool) | Evidence-gated workload routing |
| [`slo-sli-automation`](https://github.com/jkershawrh/slo-sli-automation) | Prometheus/Thanos SLO drift detector |
| `shared-enterprise-memory` · `verge` · `synthetic-maas` · `triforce` · `deepfield-*` | Memory, substrate, fleet signal intelligence |

---

### 6 — 🏭 Showroom Factory (RHDP)
*The factory that **turns quickstarts into RHDP guided labs** — not to be confused with the OSS above (those are truly OSS, independently versioned).*

| Layer | Repos |
| :--- | :--- |
| **Factory** | [`praxis-lab`](https://github.com/jkershawrh/praxis-lab) · `rhdp-ai-layer` · `quickstart-factory` · `quickstart-to-showroom` · `platform-dashboard` |
| **Shipped labs** | `showroom-RAG` · `showroom-praxis-ai-gateway` · `showroom-predictive-observability` · `showroom-llm-cpu-serving` · `showroom-vllm-tool-calling` |
| **Archived stubs** | `showroom-agent-authority` · `showroom-agent-passport` · `showroom-evidence-gate` · `showroom-key-broker` · `showroom-semantic-routing` · `showroom-token-cost` (empty `description:""` — archived, restorable) |

---

### 7 — 🧪 Research Incubator + Personal
*Hidden from default view. Not deleted — incubator work is tracked, personal stays personal.*

<details>
<summary><b>Incubator — 40 private quickstart stubs (2026-07-10)</b> — click to expand</summary>

`agent-certification-battery` · `confidential-ai-inference` · `cost-aware-request-routing` · `cpu-model-optimization-benchmark` · `disaggregated-inference-scheduler` · `hardware-tiered-agent-swarm` · `hypothesis-driven-reasoning` · `inference-anomaly-detector` · `llm-adversarial-falsification` · `llm-stability-scoring` · `mcp-federated-tools` · `multimodal-evidence-classifier` · `three-tier-classification-cascade` … *(full list in [`research-spine`](https://github.com/jkershawrh/research-spine))*

Tagged `incubator` + `work-in-progress` · Chip: `chip-research-flywheel` · `governed-evidence` · `governed-quant`

</details>

<details>
<summary><b>Personal — arf! & Cognitive Overdrive</b></summary>

[`arf`](https://github.com/jkershawrh/arf) / `arf-away` · `cognitive-overdrive` (+ public [`cognitive-overdrive-framework`](https://github.com/jkershawrh/cognitive-overdrive-framework)) · `napkin` *(personal sketchpad)*

</details>

---

<div align="center">

### 📌 Pinned

`launchpad` · `sovereign-ai-lab` · `are-immutable-ledger` · `gcl-oss` · `verge` · `governed-ai-platform`

*Set via Profile → Customize your pins (API pinning is deprecated)*

</div>

---

### 🗂️ Reorg notes

- **URLs unchanged.** Reorg is logical (topics + Lists). `governed-inference-lab` is *logically* in Launchpad but *physically* at `github.com/jkershawrh/governed-inference-lab` — Intel mirrors/forks; no transfer, so `ai-quickstart-pub` + RHDP links keep working.
- **Topics to filter:** `rh-ai-quickstart` · `launchpad-lab` · `flightpath` · `sovereign-ai` · `robotics` · `oss` · `incubator` · `intel`
- **Archived (restorable):** 6 empty showroom stubs — `showroom-agent-authority`, `showroom-agent-passport`, `showroom-evidence-gate`, `showroom-key-broker`, `showroom-semantic-routing`, `showroom-token-cost`

<div align="center">

*Built with ❤️ on Red Hat OpenShift + Intel Xeon/Gaudi · Questions? Open an issue in [`launchpad`](https://github.com/jkershawrh/launchpad) or [`intel-ai-launchpad`](https://github.com/jkershawrh/intel-ai-launchpad)*

</div>
