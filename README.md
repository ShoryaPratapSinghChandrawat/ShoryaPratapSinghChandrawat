<p align="center">
  <img src="assets/cyberpunk-header.svg" alt="Shorya Pratap — Build. Experiment. Evolve." width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shorya-pratap-singh-chandrawat-188296436/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/ShoryaPratapSinghChandrawat/Projects"><img src="https://img.shields.io/badge/Project%20Collection-Explore-172033?style=for-the-badge&logo=github&logoColor=white" alt="Project collection" /></a>
</p>

## About

**B.Tech Computer Science and Engineering (AI/ML) · SRM University–AP**

I build and study AI systems, full-stack applications with real security controls, and reproducible ML experiments. My focus is on measurable behavior, honest limitations, and verifiable engineering evidence.

**Interests:** Applied AI/ML · Full-stack systems · Secure application engineering · Audio-spoofing research · Quantum simulation

## Featured projects

Where it matters, each project states its current status and what has—and has not—been verified.

### ⚡ [NeuroRoute](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute)

A cost-aware adaptive LLM routing prototype. It estimates query complexity, builds a directed execution graph, retrieves evidence, uses an independent-family verifier when live readiness checks permit, escalates within configured budgets, and can abstain when evidence is insufficient.

**Stack:** Python · FastAPI · SQLite · React · TypeScript · Vite

- Adaptive S/M/L routing with asynchronous DAG execution.
- Hybrid TF-IDF and BM25 retrieval, deterministic tools, vision path, and SSE execution traces.
- Provider registry, caching, cost accounting, spend controls, evaluation harness, and policy/rollout governance.

**Status:** Offline/mock implementation and CI are available. The repository reports 250 backend tests and 28 frontend tests; current GitHub Actions runs also show successful offline CI.

**Boundary:** Published benchmark results are mock-only software verification, not real-model performance. Live held-out evaluation is pending. The keyword-based risk classifier is not a safety system; live M/L tiers currently share a model ID, and paid provider dispatch is disabled in the current release.

[Repository](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute) · [Architecture](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute/blob/main/docs/ARCHITECTURE.md) · [Limitations](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute/blob/main/docs/LIMITATIONS.md) · [Evaluation](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute/blob/main/docs/EVALUATION.md) · [Live readiness](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute/blob/main/docs/LIVE_READINESS.md)

### 🛡️ [MerchantShield AI](https://github.com/ShoryaPratapSinghChandrawat/MerchantShield-AI)

A sandbox-first merchant dispute-prevention and evidence-management prototype. It flags missing order evidence, builds dispute checklists, drafts responses, and proposes actions for human approval.

**Stack:** Python · FastAPI · React · TypeScript · PayPal Sandbox · Gemini

- Explainable rule-based risk scoring with a separately labelled logistic-regression estimate.
- Evidence workflows, provenance labels, and audit trails.
- Human-approved action proposals and guards against unsupported facts in generated drafts.

**Boundary:** Sandbox and mock paths only. It is not a live payment-processing product; its audit log is append-only by application convention, not tamper-evident storage.

[Repository](https://github.com/ShoryaPratapSinghChandrawat/MerchantShield-AI) · [Reviewer guide](https://github.com/ShoryaPratapSinghChandrawat/MerchantShield-AI/blob/main/REVIEWER_GUIDE.md)

### 🚪 [Doorway Relay](https://github.com/ShoryaPratapSinghChandrawat/doorway-relay)

Door events become accountable handoffs. Doorway Relay helps a carer or shared-space team track who owns an event, what has happened, and whether it was actually resolved.

**Stack:** React · TypeScript · Node.js · Express · SQLite

- Assignment, acknowledgement, resolution tracking, and activity history.
- REST APIs, persistent storage, versioned migrations, authentication, CSRF protection, and rate limiting.
- Local signed event simulator and automated tests that distinguish synthetic, mocked, and provider evidence.

**Boundary:** Live Ring events and WHEP behavior are unverified. The local simulator is Doorway Relay's own synthetic fixture, not Ring's official simulator.

[Repository](https://github.com/ShoryaPratapSinghChandrawat/doorway-relay) · [Open web demo](https://shoryapratapsinghchandrawat.github.io/doorway-relay/) · [Evidence snapshot](https://github.com/ShoryaPratapSinghChandrawat/doorway-relay#evidence-snapshot-2026-10-20)

### 🔎 [FlipTrace](https://github.com/ShoryaPratapSinghChandrawat/FlipTrace-Decision-Reversal-Detection-Analytics-Platform)

A browser-based tool that imports decision histories from supported chat, email, and task-board formats, extracts decisions, and highlights repeated reversals or reopened choices.

**Stack:** JavaScript · Web Workers · IndexedDB · Browser APIs

- Phrase extraction, similarity-based topic grouping, and reversal detection.
- Timeline, topic explorer, alerts, and JSON/CSV/print exports.
- Browser-local processing and storage; no application backend.

**Boundary:** Its 0–100 Flip-Flop Score is a heuristic for exploring patterns, not a probability, validated measurement, psychological assessment, or diagnosis.

[Repository](https://github.com/ShoryaPratapSinghChandrawat/FlipTrace-Decision-Reversal-Detection-Analytics-Platform)

### 👻 [SÉANCE](https://github.com/ShoryaPratapSinghChandrawat/seance)

A browser-based digital-archaeology and preservation lab for legacy Flash (SWF) artifacts. It combines deterministic SWF analysis, an optional server-side Ghost Agent, self-hosted Ruffle runtime measurement, and a downloadable Preservation Passport.

**Stack:** React · Vite · TypeScript · Node.js · Ruffle

**Status:** v1 feature-complete and deployed on Railway. The repository documents 62 automated tests, CI type-check/build verification, and a production-build browser walkthrough that reaches a genuine **RESURRECTED** result. The Ghost Agent is optional; without an API key it uses a clearly labelled deterministic heuristic.

**Limitations:** SWF + Ruffle only; compatibility with arbitrary SWFs is not guaranteed, and the runtime isolation is layered browser protection rather than a formal sandbox.

[Live app](https://seance-production.up.railway.app) · [Repository](https://github.com/ShoryaPratapSinghChandrawat/seance) · [Demo video](https://github.com/ShoryaPratapSinghChandrawat/seance/blob/main/docs/media/seance-demo.mp4) · [Verification](https://github.com/ShoryaPratapSinghChandrawat/seance/blob/main/docs/VERIFICATION.md)

### 🎧 [AudioGuard](https://github.com/ShoryaPratapSinghChandrawat/audioguard-deepfake-audio-detection)

Reproducible research on spoofed-speech detection using the ASVspoof 2019 Logical Access (LA) dataset.

**Stack:** Python · MFCC + SVM · Log-Mel CNN

- Feature extraction, model evaluation, robustness experiments, and failure analysis.
- Compares classical and neural approaches with documented evaluation reports.
- Includes attack-specific error analysis and a fixed-subset robustness study.

**Boundary:** Reported metrics apply to the documented ASVspoof 2019 LA partitions and experiment subsets. They do not establish universal deepfake detection or full-dataset robustness under every condition.

[Repository](https://github.com/ShoryaPratapSinghChandrawat/audioguard-deepfake-audio-detection) · [Research reports](https://github.com/ShoryaPratapSinghChandrawat/audioguard-deepfake-audio-detection#research-reports)

---

## Research and experiments

### 🧬 [QFF 2026: Quantum VQE](https://github.com/ShoryaPratapSinghChandrawat/qff2026-phase1-s1-ising_chain)

Team simulation project exploring a transverse-field Ising chain through Hamiltonian construction, VQE experiments, noise simulation, and comparison against exact reference values.

**Stack:** Python · Qiskit · Jupyter

**Boundary:** Simulation and numerical analysis only. No quantum-hardware execution or quantum-advantage claim.

[Phase 2 repository](https://github.com/ShoryaPratapSinghChandrawat/qff2026-phase1-s1-ising_chain) · [Phase 1 repository](https://github.com/ShoryaPratapSinghChandrawat/qff2026-phase1-s1-chicken-leg-piece)

### 🎮 [Neon Bastion](https://github.com/ShoryaPratapSinghChandrawat/Projects/tree/main/neon-bastion-tower-defense)

A browser tower-defense game built as a creative-coding project using HTML, CSS, JavaScript, Canvas, and Web Audio.

[Project folder](https://github.com/ShoryaPratapSinghChandrawat/Projects/tree/main/neon-bastion-tower-defense) · [More projects](https://github.com/ShoryaPratapSinghChandrawat/Projects)

---

## What I work with

| Area | Tools and topics |
| --- | --- |
| Languages | C/C++ (DSA), Python, JavaScript, TypeScript |
| Backend | FastAPI, Node.js, Express, REST APIs |
| Frontend | React, Vite, browser APIs, Web Workers |
| Data and storage | SQLite, IndexedDB, TF-IDF, BM25 |
| AI / ML | scikit-learn, MFCC, SVM, Log-Mel CNN, Gemini API |
| Research | Qiskit, VQE, numerical optimisation, model evaluation |
| Testing | pytest, Vitest, Playwright, GitHub Actions |

These tools are tied to the projects above; they are not claims of professional expertise in every area.

---

## Currently building

- **NeuroRoute:** complete the live-provider account/readiness audit, resolve model-tier configuration caveats, and run the protected held-out evaluation when live prerequisites are satisfied.
- **SÉANCE:** expand the SWF/Ruffle compatibility matrix, broaden parser/runtime tests, and continue documenting measured preservation outcomes.
- **AudioGuard:** reproduce and audit the published robustness metrics, clarify subset-level failure cases, and complete the demo evidence.

---

## Collaborate

If a project interests you:

- open an issue with reproducible steps;
- propose a narrowly scoped improvement;
- review an architecture or threat model;
- share feedback on documented limitations.

---

<p align="center"><i>Curiosity is the interface. Building is the process. Learning is the loop.</i></p>
