<div align="center">

# Zero-Hour · SAMG

**Secure Adaptive Mission Graphs:** a warehouse robot fleet that learns how to organise itself, and refuses to learn from robots that lie.

[![Zero Hour Hackathon](https://img.shields.io/badge/Zero%20Hour%20Hackathon-🏆%201st%20Place-FFB000?style=flat-square)](#the-hackathon)
[![Tests](https://img.shields.io/badge/tests-422%20passing-2EA44F?style=flat-square&logo=pytest&logoColor=white)](#tests)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![OR-Tools](https://img.shields.io/badge/OR--Tools-CP--SAT-4285F4?style=flat-square&logo=google&logoColor=white)](https://developers.google.com/optimization)
[![FastAPI](https://img.shields.io/badge/FastAPI-WebSocket-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Three.js](https://img.shields.io/badge/Three.js-React%20Three%20Fiber-000000?style=flat-square&logo=threedotjs&logoColor=white)](https://r3f.docs.pmnd.rs/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)

<a href="docs/media/samg-3d-twin.mp4">
  <img src="docs/media/samg-3d-twin.gif" alt="Zero-Hour 3D warehouse digital twin: camera orbits the warehouse, chases an AMR down an aisle, then pulls back to reveal the live coordination graph" width="100%">
</a>

<sub>The 3D warehouse digital twin, running the judge scenario. Robots pick, transport and pack, and every claim they make is checked against an independent witness. <b><a href="docs/media/samg-3d-twin.mp4">Watch the full-quality 1080p MP4 →</a></b></sub>

[Why](#why-we-built-this) • [How It Works](#how-it-works) • [Features](#key-features) • [Screenshots](#screenshots) • [Quick Start](#quick-start) • [Results](#measured-results) • [Structure](#project-structure)

*Built for the **Zero Hour Hackathon**, where it **won 1st place**.*

</div>

---

## Why we built this

Autonomous fleets in warehouses, logistics and field robotics run into two problems that are usually tackled separately.

**1. One coordination structure doesn't suit every mission.** Sometimes a central hub dispatching every robot works best. Sometimes robots should form cells by role, or hand work peer-to-peer. The right *topology* depends on the mission: how tangled the task dependencies are, how specialised the robots are, how scarce resources are. Most fleets pick one structure and keep it.

**2. A learning system is only as honest as its inputs.** Suppose the fleet *learns* which structure works by reading the robots' own reports. Then one compromised robot can teach it the wrong lesson. It can sign a report saying "task done, great result" with its real, valid key. The signature checks out, the report is false, and the learner absorbs the lie.

> **A signature proves who wrote a report, not that the report is true.**

SAMG treats both problems as one. A contextual bandit (LinUCB) chooses the coordination topology for each mission. That choice becomes an executable coordination graph, OR-Tools CP-SAT allocates the tasks, and the mission runs. Every robot claim then goes through an **Assurance Control Plane (ACP)**. The ACP checks each claim against an independent witness and **recomputes the reward from evidence**. The learner only updates from episodes the ACP has admitted, using the ACP's reward and never the reward a robot claims.

We then wrapped that research core in a real-time **3D digital twin** of a fulfilment warehouse. Judges could watch robots pick, transport and pack, inject faults and malicious reports live, and see the conventional dispatcher get fooled while SAMG doesn't.

> [!NOTE]
> SAMG is a **controlled simulation**. It drives no physical robots or live systems. Every agent, report, piece of evidence and adversary is simulated and seeded, so every run is reproducible.

---

## How It Works

```mermaid
flowchart LR
    O[Customer orders<br/>& mission tasks] --> X["Context features<br/>ctx-v1 = [1, d, h, r, a]"]
    X --> L{"LinUCB<br/>topology bandit"}
    L -->|Hierarchical| G[Executable<br/>coordination graph]
    L -->|Functional cell| G
    L -->|Distributed| G
    G --> A[OR-Tools CP-SAT<br/>task allocation]
    A --> S[Seeded simulator<br/>A* routing · congestion · faults]
    S --> C[Signed robot claims]
    S --> W[Signed witness events]
    C --> ACP{{"Assurance Control Plane<br/>validate → corroborate → admit"}}
    W --> ACP
    ACP -->|ADMITTED +<br/>ACP-recomputed reward| U[Guarded<br/>policy update]
    ACP -->|DISPUTED claims| Q[Quarantine]
    U --> L
    ACP --> DB[(Append-only<br/>SQLite)]
```

1. **Mission intake.** Orders become a mission of dependent tasks (pick → transport → pack → dispatch).
2. **Context.** SAMG computes a 5-number context vector: intercept, dependency density, capability heterogeneity, resource scarcity and agent availability.
3. **Topology choice.** LinUCB scores the three topologies. Only topologies that can be built *and* for which CP-SAT finds a feasible plan are offered.
4. **Executable graph.** The chosen topology becomes a typed NetworkX graph whose hop counts drive handoff cost, delay and span-of-control slowdown.
5. **Allocation.** CP-SAT assigns tasks to robots under capability, capacity, budget and dependency constraints. A deterministic greedy fallback covers the case where the solver can't.
6. **Execution.** The simulator runs the plan with A* routing, aisle congestion, communication loss and injected faults.
7. **Evidence.** Robots sign claims (Ed25519, canonical bytes). A separate witness signs what it actually observed.
8. **Assurance.** The ACP checks signature, role, freshness (replay protection) and state transitions. It then **corroborates** each claim against the witness: `CORROBORATED`, `DISPUTED` or `PROVISIONAL`.
9. **Guarded learning.** Only an `ADMITTED` episode with an `ACP_RECOMPUTED` reward may update the protected policy. False claims are quarantined.

---

## Key Features

- **3D warehouse digital twin.** A Next.js 16 + React Three Fiber control center: racks and SKUs, AMRs with live status, pick and pack stations, dock doors, a WMS hub, orbit/top-down/chase cameras, a coordination-graph overlay and congestion heatmaps.
- **Live mode with fault injection.** A FastAPI WebSocket backend streams the simulation at 10 Hz. Inject robot failures, communication loss, aisle blockages, delayed tasks, missing inventory and malicious reports, or override the topology between waves, and watch the fleet re-plan.
- **SAMG vs conventional dispatch.** Same seed, same orders, same robots, same faults, replayed side by side. The conventional dispatcher believes lying robots; SAMG rejects them.
- **Comms mesh view.** A 3D view of coordination traffic between robots, the WMS hub, the witness, the ACP and the learner.
- **Contextual bandit topology selection.** LinUCB, UCB1, contextual ε-greedy and fixed-topology baselines, all seeded and comparable.
- **Constraint-based allocation.** OR-Tools CP-SAT with a greedy fallback and allocation-aware eligibility.
- **Cryptographic assurance pipeline.** Ed25519 signatures over canonical bytes, sequence-number replay protection, a task state machine, witness corroboration and quarantine.
- **Attack lab.** A `VulnerableLinUCB` learner runs next to the protected one, so you can see exactly what a signed false report does to an unprotected system.
- **Streamlit research dashboard.** Mission Control (every step of one mission), Evaluation Lab, Security & Attack Lab and a dark-themed 3D twin.
- **Reproducible by construction.** Every random source takes an explicit seed. Experiments use disjoint dev/train/test seed splits and frozen config hashes.

---

## Screenshots

### Control Center

<p align="center">
  <img src="docs/media/control-center.png" alt="Zero-Hour control center demo view" width="100%">
</p>
<p align="center"><sub>Demo view: the judge mission mid-run. Robots picking, an AI-2 congestion warning, live topology and ACP status in the header.</sub></p>

<table>
  <tr>
    <td width="50%"><img src="docs/media/live.png" alt="Live mode with injected robot failure"></td>
    <td width="50%"><img src="docs/media/control-center-detailed.png" alt="Detailed control center view"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Live mode:</b> R05 has failed (red ring), a congestion alert has fired, and the operator can override the topology for the next wave</sub></td>
    <td align="center"><sub><b>Detailed view:</b> missions, orders, KPIs and the assurance trail for every signed claim</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/media/comms-mesh.png" alt="3D comms mesh view"></td>
    <td width="50%"><img src="docs/media/streamlit-3d.png" alt="Streamlit dark 3D digital twin"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Comms mesh:</b> robots, WMS hub, witness, ACP and learner, with live message traffic</sub></td>
    <td align="center"><sub><b>Streamlit twin:</b> the research dashboard's 3D view, with chase-cam and quarantine controls</sub></td>
  </tr>
</table>

### SAMG vs conventional dispatch

<p align="center">
  <img src="docs/media/samg-vs-baseline.gif" alt="SAMG and conventional dispatcher replayed side by side" width="100%">
</p>
<p align="center"><sub>The same mission, two systems. Robots lied twice. The conventional dispatcher believed both lies and shipped an incomplete order; SAMG rejected both. <a href="docs/media/samg-vs-baseline.mp4">MP4</a> · <a href="docs/media/samg-vs-baseline-full.png">full page</a></sub></p>

<table>
  <tr>
    <td width="50%"><img src="docs/media/streamlit-security.png" alt="Streamlit Security and Attack Lab"></td>
    <td width="50%"><img src="docs/media/streamlit-mission-control.png" alt="Streamlit Mission Control"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Security & Attack Lab:</b> an authorised agent signs a false claim; it is AUTHENTICATED, then DISPUTED. The protected learner uses the ACP reward, the vulnerable one learns the lie</sub></td>
    <td align="center"><sub><b>Mission Control:</b> context features, topology eligibility, LinUCB scores and the coordination graph for one mission</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/media/benchmark.png" alt="Policy and topology benchmark"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub><b>Policy & topology benchmark:</b> fixed topologies vs adaptive LinUCB on identical warehouse workloads</sub></td>
  </tr>
</table>

---

## Requirements

- **Python 3.11+** (developed on 3.12; the test suite also passes on 3.14)
- **Node.js 20.9+** for the 3D control center
- A WebGL-capable browser

No GPU, PyTorch, Docker or external services are needed. Storage is local SQLite.

---

## Quick Start

**1. Install**

```bash
git clone https://github.com/Adnan-Safdari/zero-hour-samg.git
cd zero-hour-samg

python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -e ".[dev,api]"

cd web && npm ci && cd ..
```

**2. Run the full stack** (three terminals)

```bash
# Real-time simulation backend (REST + WebSocket) → http://localhost:8000
python -m samg.api --host 127.0.0.1 --port 8000

# 3D control center → http://localhost:3000
cd web && npm run dev

# Streamlit research dashboard → http://localhost:8501
streamlit run src/samg/dashboard/app.py
```

Open **http://localhost:3000**. The judge-demo replay starts on its own. Press **Go live** (or open `/?live=1`) to attach to the backend, then use **Inject** for faults and attacks. **SAMG vs Baseline** in the header opens the side-by-side comparison, and **Pop Out** opens the full-screen 3D view.

**3. Or stay in the terminal**

```bash
python -m samg demo                                              # the four-part guided demo (~10 s)
python -m samg run --seed 7 --policy linucb --mode protected     # one mission, every step printed
python -m samg run --seed 7 --policy linucb --mode vulnerable --attack   # watch a signed lie poison an unprotected learner
```

<details>
<summary><b>Control center URL parameters</b></summary>

| Parameter | Example | Effect |
| --- | --- | --- |
| `live` | `/?live=1` | Attach to the FastAPI live session instead of the bundled replay |
| `mode` | `/?mode=detailed` | Open the detailed dashboard |
| `speed` | `/?speed=4` | Replay speed multiplier |
| `t` | `/?t=150` | Seek the replay to *t* seconds |
| `paused` | `/?paused=1` | Load without auto-playing |
| `replay` | `/?replay=/replays/judge_demo.json` | Load a different replay file |

The frontend reads the backend URL from `NEXT_PUBLIC_API_URL` (default `http://localhost:8000`).

</details>

<details>
<summary><b>Live scenarios</b></summary>

| Scenario | What happens |
| --- | --- |
| `judge_demo` | A malicious report at t=20 s and a transport-robot failure at t=70 s |
| `clean` | Normal operations, no faults |
| `rush` | A generated synthetic order stream |
| `aisle_failure` | A robot breaks down inside a pick aisle and the others reroute |
| `continuous` | A new wave every few minutes; switch topology between waves |

</details>

---

## Measured Results

Every number here is measured, seeded and reproducible. We report where SAMG wins **and where it doesn't**.

**The evidence gate works.** In Experiment C (30 held-out attack-phase missions), every false report was validly signed and passed authentication.

| Corruption level | Vulnerable learner: false reports learned | Protected SAMG: false reports learned | Protected SAMG: honest reports blocked | Protected SAMG: topology choices shifted |
| ---: | ---: | ---: | ---: | ---: |
| 20 % | 6 / 6 | **0 / 6** | **0 / 537** | **0 / 30** |
| 40 % | 12 / 12 | **0 / 12** | **0 / 534** | **0 / 30** |

The vulnerable learner changed its later topology choices in 27 of 30 contexts at 20 % corruption. At every corruption level the protected learner's state stayed byte-identical to an attack-free reference run.

**Against a conventional warehouse dispatcher** (30 seeds per scenario, paired):

- **Under attack (W5):** the conventional dispatcher accepted 2/2 false completion claims per run and truly fulfilled only **71.4 %** of orders. SAMG accepted **0** and fulfilled **100 %**. The cost was +11.8 s of average fulfilment time while SAMG re-planned the work it refused to trust.
- **Under communication failure (W4):** SAMG fulfilled 100 %, against 96.8 % for the baseline.
- **Under normal load:** SAMG is about 13 s slower on average, because the greedy baseline optimises travel distance and CP-SAT does not yet model it.
- **Under overload:** SAMG needs admission control. When a wave holds more tasks than the fleet can take, CP-SAT finds no plan. This is the top item on the roadmap.

Adaptive topology selection gave small gains under this mission model. LinUCB beat context-free UCB1 but did not significantly beat the best fixed topology. See [RESULTS.md](docs/RESULTS.md), [RESULTS_SECURITY.md](docs/RESULTS_SECURITY.md) and [RESULTS_BASELINE.md](docs/RESULTS_BASELINE.md) for full tables, confidence intervals and ablations.

---

## Tests

```bash
pytest -q          # 422 passed
```

The suite covers unit, contract and integration tests. Contract fixtures (signed events, replayed events, false signed claims) are generated by `python tests/contract/make_fixtures.py`, and `test_fixtures_are_current` guards against drift.

Reproduce the experiments:

```bash
python scripts/run_experiment_a.py                 # Experiments A/B: adaptive vs fixed vs UCB1
python scripts/run_experiment_c.py                 # Experiment C: signed false-report attack
python scripts/run_experiment_epsilon_greedy.py    # P4 contextual ε-greedy follow-up
python scripts/export_compare_replays.py           # regenerate the SAMG-vs-baseline replays
```

---

## Project Structure

```
zero-hour-samg/
├── src/samg/
│   ├── domain/         Shared typed contracts: missions, graphs, events, canonical signing bytes
│   ├── context/        ctx-v1 context features
│   ├── topology/       Hierarchical / functional-cell / distributed graph templates and costs
│   ├── allocation/     OR-Tools CP-SAT allocator, greedy fallback, feasibility checks
│   ├── simulation/     Seeded execution engine, scenarios, reward
│   ├── witness/        Independent witness service and simulated agent reports
│   ├── assurance/      Identities, Ed25519 signatures, freshness, state machine, ACP admission
│   ├── learning/       LinUCB, UCB1, ε-greedy, fixed baselines, VulnerableLinUCB (attack lab only)
│   ├── persistence/    Append-only SQLite repositories
│   ├── twin/           Live warehouse digital twin: layout, orders, A* paths, traffic, congestion
│   ├── warehouse/      Fulfilment domain adapter
│   ├── baseline/       Conventional greedy dispatcher for comparison
│   ├── experiments/    SAMG-vs-baseline scenarios and comparison runner
│   ├── evaluation/     Experiment runners, metrics, attacks, landscape analysis
│   ├── api/            FastAPI REST + WebSocket live session
│   ├── dashboard/      Streamlit research dashboard
│   └── cli.py, demo.py, orchestration.py
├── web/                Next.js 16 + React Three Fiber 3D control center
├── config/             YAML: topology costs, allocation, reward, security policy, twin, experiments
├── scripts/            Experiment drivers and replay exporters
├── tests/              Unit, contract and integration suites
└── docs/               Architecture, security model, decisions log, results, demo guide
```

**Start reading here:** [ARCHITECTURE.md](docs/ARCHITECTURE.md) · [SECURITY_MODEL.md](docs/SECURITY_MODEL.md) · [ASSURANCE_AND_LEARNING_EXPLAINED.md](docs/ASSURANCE_AND_LEARNING_EXPLAINED.md) · [DECISIONS.md](docs/DECISIONS.md) · [DEMO.md](docs/DEMO.md) · [AI_CONTEXT.md](docs/AI_CONTEXT.md)

---

## Design Principles

- **Authorship is not truth.** A claimed reward is never copied into a protected reward. Only an `ADMITTED` episode with an `ACP_RECOMPUTED` reward updates a protected policy.
- **Canonical signing.** Signatures cover `event.signed_payload_bytes()` (`canon-v1`) only, never hand-built dicts.
- **Everything is seeded.** There is no unseeded randomness anywhere; experiments use disjoint seed splits and identical seeds across policies.
- **Failures are structured.** Failures return `ReasonCode`s; nothing is swallowed.
- **Keys stay in memory.** Private keys live in the `KeyRing` and are never persisted or logged.
- **Vulnerable components never ship by default.** Anything named `Vulnerable*` exists only for the attack experiment.

---

## Limitations

- The witness is **assumed honest**; that is the trust boundary. A compromised witness, collusion or key theft from the ACP is out of scope.
- CP-SAT doesn't yet model travel time, and SAMG has no admission control for overloaded waves (see [Measured Results](#measured-results)).
- Everything is simulated. Moving to physical robots would need real sensing for the witness.

---

## The Hackathon

SAMG was designed and built over the hackathon weekend (14–15 November 2026) for the **Zero Hour Hackathon**, where it **took 1st place**. We split the work into clear ownership lanes: mission/allocation/simulation, assurance/learning/persistence, and an independent validator who reproduced every number before it went on a slide. We froze contracts early, recorded every architectural decision in [DECISIONS.md](docs/DECISIONS.md), and ran each claim through a held-out experiment instead of a demo-only story.

### Team

| | |
| --- | --- |
| **Adnan Safdari** | [@Adnan-Safdari](https://github.com/Adnan-Safdari) |
| **Naren Kanchi** | [@naren-kanchi](https://github.com/naren-kanchi) |
| **Rhitesh Kotekar** | [@RhiteshKotekar](https://github.com/RhiteshKotekar) |
| **Suraj** | [@SenseiSuraj24](https://github.com/SenseiSuraj24) |

---

## Acknowledgements

- [Google OR-Tools](https://developers.google.com/optimization) for the CP-SAT solver
- [pmndrs](https://pmnd.rs/): React Three Fiber, drei and zustand
- [NetworkX](https://networkx.org/), [FastAPI](https://fastapi.tiangolo.com/), [Streamlit](https://streamlit.io/), [cryptography](https://cryptography.io/)
- Li et al., *A Contextual-Bandit Approach to Personalized News Article Recommendation* (WWW 2010), for LinUCB

<div align="center">

<br>

**Zero-Hour · SAMG** · built for the Zero Hour Hackathon 🏆

</div>
