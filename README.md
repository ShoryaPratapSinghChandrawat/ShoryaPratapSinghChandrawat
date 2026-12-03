<p align="center">
  <img src="assets/cyberpunk-header.svg" alt="Shorya Pratap — Build. Experiment. Evolve." width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shorya-pratap-singh-chandrawat-188296436/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/ShoryaPratapSinghChandrawat/Projects"><img src="https://img.shields.io/badge/Project%20Collection-Explore-172033?style=for-the-badge&logo=github&logoColor=white" alt="Project collection" /></a>
</p>

## About

I'm a **B.Tech Computer Science and Engineering (AI/ML) student at SRM University–AP**.

I build software to understand how systems behave in practice: from adaptive AI pipelines and browser applications to secure application workflows and reproducible ML experiments. My current focus is **applied AI/ML and full-stack engineering**, supported by an interest in application security and research-driven development.

**Interests:** Applied AI/ML · Full-stack systems · Secure application engineering · Audio-spoofing research · Quantum simulation

## Featured projects

### ⚡ [NeuroRoute](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute)

A cost-aware adaptive LLM routing prototype. NeuroRoute estimates query complexity, plans a directed execution graph, combines retrieval and deterministic tools, verifies generated answers where required, escalates within configured budgets, and can abstain when evidence is insufficient.

**Stack:** Python · FastAPI · SQLite · React · TypeScript · Vite

- Adaptive S/M/L routing and asynchronous DAG execution.
- Hybrid TF-IDF and BM25 retrieval, deterministic tools, vision path, and server-sent event (SSE) execution traces.
- Provider registry, caching, cost accounting, spend controls, evaluation harness, and policy/rollout governance.

**Status and evidence:** Offline/mock implementation and CI are available. The repository reports 250 backend tests and 28 frontend tests in its README; current GitHub Actions runs also show successful offline CI. Quantitative evaluation results are **mock-only software verification**, not real-model performance. Live held-out evaluation remains pending.

**Important limitations:** The risk classifier is a deterministic keyword heuristic, not a safety system. Live model tiers and provider readiness have documented caveats; the configured M and L tiers currently share a model ID, and paid provider dispatch is disabled in the current release.

[Repository](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute) · [Architecture](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute/blob/main/docs/ARCHITECTURE.md) · [Evaluation](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute/blob/main/docs/EVALUATION.md) · [Limitations](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute/blob/main/docs/LIMITATIONS.md) · [Live readiness](https://github.com/ShoryaPratapSinghChandrawat/NeuroRoute/blob/main/docs/LIVE_READINESS.md)

### 🛡️ [MerchantShield AI](https://github.com/ShoryaPratapSinghChandrawat/MerchantShield-AI)

A sandbox-first prototype for helping small merchants prepare evidence and responses for PayPal disputes.

**Stack:** Python · FastAPI · React · TypeScript · PayPal Sandbox · Gemini

- Explainable rule-based risk scoring, with a separately labelled logistic-regression estimate.
- Evidence packets, provenance labels, and human-approved action proposals.
- Audit logging and guards against unsupported facts in generated drafts.

**Boundary:** Mock and PayPal Sandbox paths only. It is not a live payment-processing product, and the audit log is append-only by application convention rather than tamper-evident storage.

[Repository](https://github.com/ShoryaPratapSinghChandrawat/MerchantShield-AI) · [Reviewer guide](https://github.com/ShoryaPratapSinghChandrawat/MerchantShield-AI/blob/main/REVIEWER_GUIDE.md)

### 🚪 [Doorway Relay](https://github.com/ShoryaPratapSinghChandrawat/doorway-relay)

A full-stack event and accountable-handoff application for carers and shared spaces. It tracks who owns an event, what has happened, and whether it was resolved.

**Stack:** React · TypeScript · Node.js · Express · SQLite

- Event intake, assignment, acknowledgement, resolution, and activity history.
- Authentication, CSRF protection, rate limiting, database migrations, and server-side secret handling.
- Local signed simulation and a documented Ring integration boundary.

**Boundary:** Local synthetic and mocked tests do not establish a verified Ring event or live WHEP session. The repository explicitly marks those live behaviors as unverified.

[Repository](https://github.com/ShoryaPratapSinghChandrawat/doorway-relay) · [Evidence and setup](https://github.com/ShoryaPratapSinghChandrawat/doorway-relay#evidence-snapshot-2026-10-20)

### 🎧 [AudioGuard](https://github.com/ShoryaPratapSinghChandrawat/audioguard-deepfake-audio-detection)

A reproducible research workspace for spoofed-speech detection on the ASVspoof 2019 Logical Access dataset.

**Stack:** Python · MFCC · SVM · Log-Mel CNN

- Compares classical MFCC/SVM and Log-Mel CNN approaches.
- Includes clean evaluation, error analysis, and robustness experiments.
- Documents attack-specific failure cases and the limits of fixed-subset robustness results.

**Boundary:** Findings apply to the documented ASVspoof 2019 LA partitions and experiments, not universal deepfake detection. The official dataset is not redistributed with the repository.

[Repository](https://github.com/ShoryaPratapSinghChandrawat/audioguard-deepfake-audio-detection) · [Research reports](https://github.com/ShoryaPratapSinghChandrawat/audioguard-deepfake-audio-detection#research-reports)

### 🔎 [FlipTrace](https://github.com/ShoryaPratapSinghChandrawat/FlipTrace-Decision-Reversal-Detection-Analytics-Platform)

A browser-based tool that analyses imported decision histories and highlights repeated changes of direction.

**Stack:** JavaScript · Web Workers · IndexedDB · Browser APIs

- Imports supported chat, email, and task-board formats.
- Extracts decisions using editable phrase rules, groups related topics, and detects reversals over time.
- Provides timelines, alerts, topic exploration, and JSON/CSV/print exports.

**Boundary:** English phrase lexicons are tuned to the documented demo corpus and common phrasing. The score is descriptive software output, not a psychological or personality assessment.

[Repository](https://github.com/ShoryaPratapSinghChandrawat/FlipTrace-Decision-Reversal-Detection-Analytics-Platform)

## Research and team projects

### 🧬 [QFF 2026 — Quantum VQE](https://github.com/ShoryaPratapSinghChandrawat/qff2026-phase1-s1-ising_chain)

Team simulation work on a transverse-field Ising chain using the Variational Quantum Eigensolver (VQE).

**Stack:** Python · Qiskit · Jupyter

- VQE experiments checked against exact reference calculations.
- Processor-topology and two-qubit gate resource analysis.
- Noise simulation and supplementary finite-size experiments.

**Boundary:** Simulation and numerical analysis only; no quantum-hardware execution or quantum-advantage claim.

[Phase 2 repository](https://github.com/ShoryaPratapSinghChandrawat/qff2026-phase1-s1-ising_chain) · [Phase 1 repository](https://github.com/ShoryaPratapSinghChandrawat/qff2026-phase1-s1-chicken-leg-piece)

### 🎮 [Neon Bastion](https://github.com/ShoryaPratapSinghChandrawat/Projects/tree/main/neon-bastion-tower-defense)

A browser tower-defense game built as a creative-coding project with HTML, CSS, JavaScript, Canvas, and Web Audio.

[Project folder](https://github.com/ShoryaPratapSinghChandrawat/Projects/tree/main/neon-bastion-tower-defense) · [More projects](https://github.com/ShoryaPratapSinghChandrawat/Projects)

## Technical focus

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,js,ts,react,nodejs,express,fastapi,sqlite,git,github&perline=5" alt="Python, JavaScript, TypeScript, React, Node.js, Express, FastAPI, SQLite, Git and GitHub" />
</p>

| Area | Tools and topics used in my projects |
| --- | --- |
| Languages | Python, JavaScript, TypeScript, C/C++ |
| Backend | FastAPI, Node.js, Express, REST APIs |
| Frontend | React, Vite, browser APIs, Web Workers |
| Data and storage | SQLite, IndexedDB, TF-IDF, BM25 |
| AI / ML | scikit-learn, MFCC, SVM, Log-Mel CNN, Gemini API |
| Research | Qiskit, VQE, numerical optimisation, evaluation and error analysis |
| Testing | pytest, Vitest, Playwright, GitHub Actions |

These are tools and topics represented in specific projects, not a claim of professional expertise in every area.

## Engineering principles

- **Evidence over labels:** distinguish unit tests, CI, mock runs, simulations, and live integrations.
- **Reproducibility:** document environments, datasets, evaluation methods, and commands.
- **Safe boundaries:** keep credentials out of source control and use explicit sandbox or synthetic modes for external integrations.
- **Honest limitations:** report failure cases and unfinished work alongside successful results.

## Collaboration

I'm interested in collaborating on applied AI/ML, full-stack applications, secure-by-design workflows, and reproducible technical experiments. I welcome focused feedback, reproducible bug reports, and thoughtful architecture discussions.

## Connect

<p align="center">
  <a href="https://www.linkedin.com/in/shorya-pratap-singh-chandrawat-188296436/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/ShoryaPratapSinghChandrawat"><img src="https://img.shields.io/badge/GitHub-Profile-172033?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile" /></a>
</p>

<p align="center"><i>Curiosity is the interface. Building is the process. Learning is the loop.</i></p>
