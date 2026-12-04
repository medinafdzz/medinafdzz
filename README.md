# Alejandro Medina Fernández

**Engineering reliable AI.**  
AI verification · Mechanistic interpretability · AI safety & evaluation

[![Portfolio](https://img.shields.io/badge/%20-medinafdzz.is--a.dev-325EBA?style=flat-square&logo=googleearth&logoColor=white&labelColor=171A1D)](https://medinafdzz.is-a.dev/) &nbsp;
[![CommitCoffee](https://img.shields.io/badge/%20-CommitCoffee-8B5A2B?style=flat-square&logo=buymeacoffee&logoColor=white&labelColor=171A1D)](https://commitcoffee.com/) &nbsp;
[![CV](https://img.shields.io/badge/%20-CV%20PDF-DC2626?style=flat-square&logo=googledocs&logoColor=white&labelColor=171A1D)](https://medinafdzz.is-a.dev/CV.pdf) &nbsp;
[![LinkedIn](https://img.shields.io/badge/in-medinafdzz-0A66C2?style=flat-square&labelColor=171A1D)](https://www.linkedin.com/in/medinafdzz) &nbsp;
[![Email](https://img.shields.io/badge/%20-amedinaf.it%40gmail.com-059669?style=flat-square&logo=protonmail&logoColor=white&labelColor=171A1D)](mailto:amedinaf.it@gmail.com) &nbsp;

I build tools for verifying, evaluating, and understanding AI systems. My work focuses on deterministic verification boundaries for coding agents and preregistered empirical methods for inspecting internal model representations beyond black-box behavior.

---

## Selected recognition

- **First Prize, University of Oviedo** — *Cátedra INDRA Awards (2025–2026)* · Awarded to CodeGuardian (`9.82/10`, 1st among 22 B.Sc. and M.Sc. submissions) · [Official resolution](https://www.funiovi.org/empresas/noticias/-/asset_publisher/wBPvnuGZI84p/content/catedra-ind-8)
- **Thesis Honors (10/10)** — B.Sc. in Computer Engineering, Escuela Politécnica de Ingeniería de Gijón, University of Oviedo
- **M.Sc. in Artificial Intelligence** — *In progress (2026–2027)* · Focus on mechanistic interpretability, LLM safety evaluation, and AI control

---

## Selected engineering & research

| Project | Status & Focus | Verified Evidence |
| --- | --- | --- |
| **[CodeGuardian](https://github.com/medinafdzz/CodeGuardian)** | Completed · Open source<br>Deterministic AI verification | Local-first code review separating offline static analysis (`OpenGrep` / `SonarQube`), bounded LLM patch synthesis (`Ollama` / opt-in `OpenAI`, no write or exec), and credential-free offline Docker testing (`UID 10001`, `--network none`, `--read-only`). Verified **4,132 JUnit tests** (`0` failures) on Apache Commons Compress 1.28.0 (`852d9c23`) while catching **3 of 4** compiling batch patches failing JUnit. |
| **[Biprism](https://github.com/medinafdzz/Biprism)** | Active research · M.Sc. thesis<br>Mechanistic interpretability & AI safety | Completed three preregistered, commit-frozen H1 studies evaluating layer-17 internal readouts against output-side baselines: TruthfulQA (`+0.02899`), PopQA (`+0.02130`), and NQ-Open (`8,000` rows, `+0.03072`). Pooled Brier reduction **`+0.03043`** (95% CI `[0.02757, 0.03330]`, `I² = 0%`, blind judge audits `κ = 0.88 / 0.87`, all negative controls near zero; predictive, not causal). Exploratory Tier-2 causal pilot in progress. |

---

## Research & technical writing

| Date | Type | Document | Access |
| --- | --- | --- | --- |
| Nov 2026 | Technical report | **Beyond Compilation: Empirical Failure Modes of Bounded LLM Code Patches Under Fail-Closed Verification** | [PDF](https://medinafdzz.is-a.dev/papers/beyond-compilation-llm-verification.pdf) · [Web](https://medinafdzz.is-a.dev/papers/beyond-compilation-llm-verification.html) · [Evidence](https://github.com/medinafdzz/CodeGuardian/blob/main/examples/apache-commons-compress/README.md) |
| Nov 2026 | Architecture report | **Local-First, Credential-Free Verification: Isolating Coding Agents via Two-Process Execution** | [PDF](https://medinafdzz.is-a.dev/papers/local-first-credential-free-verification.pdf) · [Web](https://medinafdzz.is-a.dev/papers/local-first-credential-free-verification.html) · [Docs](https://github.com/medinafdzz/CodeGuardian/blob/main/docs/developer-quickstart.md) |
| 2026–2027 | Research report & protocol | **Biprism: Internal-State Predictive Gains Across Three Preregistered Studies and Causal Interpretability Protocol** | [PDF](https://medinafdzz.is-a.dev/papers/biprism-causal-interpretability-protocol.pdf) · [Web](https://medinafdzz.is-a.dev/papers/biprism-causal-interpretability-protocol.html) · [Validation](https://github.com/medinafdzz/Biprism/blob/main/docs/validation/h1-study3-nqopen-result.md) |

---

## Technical skills

Grouped by verified usage, separating production competencies from active research and planned learning.

| Tier | Basis | Technologies & Methods |
| --- | --- | --- |
| **Core engineering** | Production ATM tooling & public repos | `Python` · `Java` · `C` · `C++` · `Bash` · `SQL` · `Linux` · `Git` · `Static analysis & AST` · `OpenGrep` · `SonarQube` · `Docker isolation` · `Maven` · `JUnit` · `pytest` · `JaCoCo` · `PiTest` · `Jenkins` · `GitHub Actions` |
| **Applied AI & verification** | Implemented in CodeGuardian & web tooling | `Ollama` · `OpenAI API` · `Structured outputs` · `Bounded coding agents` · `Fail-closed CI gates` · `Model Context Protocol (MCP)` · `PostgreSQL / MySQL / MariaDB` · `React & Tailwind CSS` · `CSP & security headers` |
| **Active research** | M.Sc. specialization & Biprism | `PyTorch` · `Hugging Face Transformers` · `NumPy / SciPy / scikit-learn` · `Residual stream analysis` · `Sparse autoencoders` · `Causal activation patching` · `LLM evaluation harnesses` · `AI control` · `uv & ruff` |
| **Learning roadmap** | Next practical milestones *(not claimed as mastered)* | `TransformerLens` · `NNsight` · `SAELens & Gemma Scope` · `Inspect AI` · `vLLM` · `PEFT / LoRA / QLoRA` · `CUDA / Triton basics` · `Weights & Biases / MLflow` · `Kubernetes & Terraform` |

---

## Background

- **Software Engineer** — *Indra Sistemas · Air Traffic Management (ATM)* (`Aug 2026 – Present`; Intern `Jan 2026 – Jul 2026`) — Internal engineering tools, backend components, static quality gates, and CI/CD workflows in safety-critical aviation systems (`Java`, `C`, `Python`, `Shell`, `Jenkins`, `SonarQube`).
- **M.Sc. in Artificial Intelligence** — *Universidad Alfonso X el Sabio* (`2026 – 2027`, In progress).
- **B.Sc. in Computer Engineering** — *University of Oviedo* (`2021 – 2026`, Thesis Honors `10/10`) · Erasmus Exchange at *Università degli Studi di Salerno* (`2024 – 2025`).

---

Open to AI research, safety, evaluation, and systems engineering roles across Europe or internationally — [medinafdzz.is-a.dev](https://medinafdzz.is-a.dev/) · [amedinaf.it@gmail.com](mailto:amedinaf.it@gmail.com)
