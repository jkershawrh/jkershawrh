<div align="center">

# Governed AI on Red Hat + Intel

I build tools for governing AI agents, testing model behavior and running hands-on labs.

[![Red Hat](https://img.shields.io/badge/Red_Hat-EE0000?style=for-the-badge&logo=redhat&logoColor=white)](https://www.redhat.com)
[![Intel](https://img.shields.io/badge/Intel-0071C5?style=for-the-badge&logo=intel&logoColor=white)](https://www.intel.com)
[![OpenShift](https://img.shields.io/badge/OpenShift-EE0000?style=for-the-badge&logo=redhatopenshift&logoColor=white)](https://www.redhat.com/en/technologies/cloud-computing/openshift)
[![Launchpad](https://img.shields.io/badge/Launchpad-Flightpath-00A4CC?style=for-the-badge)](https://github.com/jkershawrh/launchpad)

[Flagship](#01-governance) · [Quickstarts](#02-quickstarts) · [Launchpad](#03-launchpad) · [Robotics](#04-robotics) · [Open source](#05-cascade) · [Showrooms](#06-praxis) · [Research & personal](#07-research)

</div>

<a name="01-governance"></a>

## Core flagship · Agent governance

![An agent calls the VERGE gateway over MCP. Cascade handles signals and ARE stores assertions. Separately, GCL proposes actions for an external authority to review.](assets/diagrams/01-governance.svg)

Agents call the [VERGE](https://github.com/jkershawrh/verge) gateway over MCP. The private `governed-ai-platform` deployment brings together [Cascade](https://github.com/jkershawrh/cascade-compression), [ARE Ledger](https://github.com/jkershawrh/are-immutable-ledger) and model evaluation tools on OpenShift. Some integrations are still in development.

[GCL](https://github.com/jkershawrh/gcl-oss) prepares proposals. A separate authority decides whether to act. Explore [Guardian](https://github.com/jkershawrh/guardian) for tool policy, [Agent Passport](https://github.com/jkershawrh/agent-passport) for credentials and [Governed Agent Fabric](https://github.com/jkershawrh/governed-agent-fabric) for workload qualification.

<a name="02-quickstarts"></a>

## Red Hat AI Quickstarts

![Choose a quickstart by what you need to control: model selection, spend, agent access or evidence. Each example can run independently.](assets/diagrams/02-quickstarts.svg)

Start with one control you want to test on OpenShift. The Launchpad example below combines three of these projects.

<details>
<summary>Browse quickstarts by task</summary>

**Inference:** [Semantic routing](https://github.com/jkershawrh/semantic-routing-quickstart) · [Token cost accounting](https://github.com/jkershawrh/token-cost-accounting-quickstart) · [Solution advisor](https://github.com/jkershawrh/solution-advisor-quickstart)

**Agents:** [Agent authority](https://github.com/jkershawrh/agent-authority-quickstart) · [Agent passport](https://github.com/jkershawrh/agent-passport-quickstart) · [Agent reliability](https://github.com/jkershawrh/agent-reliability-quickstart)

**Credentials:** [Key broker](https://github.com/jkershawrh/key-broker-quickstart) · [Credential lease](https://github.com/jkershawrh/credential-lease-quickstart) · [Key usage anomaly](https://github.com/jkershawrh/key-usage-anomaly-quickstart)

**Evidence:** [Evidence gate](https://github.com/jkershawrh/evidence-gate-quickstart) · [ARE ledger](https://github.com/jkershawrh/are-ledger-quickstart) · [Value evidence](https://github.com/jkershawrh/value-evidence-quickstart)


</details>

**Authoring tools:** [quickstart-intake](https://github.com/jkershawrh/quickstart-intake) · [ai-quickstart-pub](https://github.com/jkershawrh/ai-quickstart-pub)

<a name="03-launchpad"></a>

## Intel Flightpath · Launchpad labs

![Choose a Sovereign AI, Virtualization and AI, or Agentic AI track. In the separate governed inference lab, requests pass through the router, cost meter and evidence gate to a model service.](assets/diagrams/03-launchpad.svg)

[Launchpad](https://github.com/jkershawrh/launchpad) provisions lab environments for individuals and workshops. `intel-ai-launchpad` covers private operations and planning.

**[Route, Price, and Prove Every Inference Request](https://github.com/jkershawrh/governed-inference-lab)** is a 75-minute lab in development. It combines semantic routing, token metering and evidence checks.

- **Sovereign AI:** [101](https://github.com/jkershawrh/sovereign-ai-101) · [201](https://github.com/jkershawrh/sovereign-ai-201) · [301](https://github.com/jkershawrh/sovereign-ai-301) · [401](https://github.com/jkershawrh/sovereign-ai-401) · [501](https://github.com/jkershawrh/sovereign-ai-501) · [Original reference build](https://github.com/jkershawrh/sovereign-ai-lab) (inspiration for 101)
- **Virtualization + AI:** [Foundations](https://github.com/jkershawrh/virtualization-ai-foundations) · [201](https://github.com/jkershawrh/virtualization-ai-201) · [301](https://github.com/jkershawrh/virtualization-ai-301) · [401](https://github.com/jkershawrh/virtualization-ai-401) · [501](https://github.com/jkershawrh/virtualization-ai-501)
- **Agentic AI:** [101](https://github.com/jkershawrh/agentic-ai-101) · [Scale 501](https://github.com/jkershawrh/agentic-scale-501) · [601](https://github.com/jkershawrh/agentic-ai-601) · [Xeon 6 agent lab](https://github.com/jkershawrh/intel-xeon6-ai-agent-201)

<a name="04-robotics"></a>

## Robotics & physical AI

![In the inspection simulation, engineering sends an approved work package. The robot cell checks the package and keeps execution local, including during a disconnect.](assets/diagrams/04-robotics.svg)

**[From Change to Work](https://github.com/jkershawrh/from-change-to-work)** demonstrates an inspection task in a simulator. The EVY gateway delivers the work package; the robot cell controls execution. AERIS explores recovery when an inspection is obstructed.

**Related private systems:** ABACABA defines the architecture. `abacaba-autonomy` handles perception and simulated arm control, while `abacaba-cell` deploys Cascade at the workcell. `physical-ai-autonomy` and its implementation cover a separate drone simulation. `fleet-lifecycle` manages models at the edge.

<a name="05-cascade"></a>

## Open source · Cascade

![Cascade handles validated repeats on CPU and sends unresolved signals to a model. Production proof evaluates behavior. Flightpath measures replay across datasets.](assets/diagrams/05-cascade.svg)

**[Cascade Compression](https://github.com/jkershawrh/cascade-compression)** can withdraw a CPU rule when later evidence contradicts it. The private projects test and operate the same engine.

- `cascade-production-proof` evaluates learning, memory and recovery. `cascade-flightpath-lab` measures event replay over Kafka.
- `cascade-platform-ops` handles OpenShift deployment. `cascade-biography-viewer` visualizes memory and event history.

**Other projects:** [agentic-memory-cascade](https://github.com/jkershawrh/agentic-memory-cascade) · [shared-enterprise-memory](https://github.com/jkershawrh/shared-enterprise-memory) · [sdavl-inference-pool](https://github.com/jkershawrh/sdavl-inference-pool) · [slo-sli-automation](https://github.com/jkershawrh/slo-sli-automation) · [synthetic-maas](https://github.com/jkershawrh/synthetic-maas)

<a name="06-praxis"></a>

## Praxis & RHDP Showrooms

![Java, Python and TypeScript clients use the Praxis gateway to reach approved models. The Showroom guide teaches this pattern.](assets/diagrams/06-praxis.svg)

**[Praxis](https://github.com/jkershawrh/praxis-lab)** is a gateway reference implementation. Application teams use one API while the platform team manages credentials, routing and model endpoints. The [guided Showroom lab](https://github.com/jkershawrh/showroom-praxis-ai-gateway) teaches the pattern.

**Other guides:** [Retrieval-augmented generation](https://github.com/jkershawrh/showroom-RAG) · [Predictive observability](https://github.com/jkershawrh/showroom-predictive-observability)

**Lab tooling:** [quickstart-onboard](https://github.com/jkershawrh/quickstart-onboard) prepares RHDP submissions. `quickstart-factory` and `quickstart-to-showroom` support content development.

<a name="07-research"></a>

## Research & personal projects

![Research Spine separates measurement from promotion decisions. Napkin turns a hummed melody into musical material for Ableton Live.](assets/diagrams/07-research.svg)

**Research:** `research-spine` lets an agent measure and report results while reserving promotion decisions for independent review. Related experiments include `chip-research-flywheel` and `governed-evidence`.

**Personal:** Napkin explores music transcription. `arf` and `arf-away` are personal work tools. [Cognitive Overdrive](https://github.com/jkershawrh/cognitive-overdrive-framework) is a public framework for interactive presentations.
