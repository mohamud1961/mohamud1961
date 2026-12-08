### Mohamud Mohamud

**Independent AI researcher directing [Aether](https://github.com/mohamud1961/Aether) — research into reliable autonomous intelligence.**

> **Core question:** Why do intelligent AI agents produce incorrect work when they possess the intelligence, tools and information required to produce correct work?

I design the research questions, hypotheses, evaluation standards, experimental architecture, and scientific interpretation across the programme. AI coding and research agents (Claude, Codex, Gemini) are used extensively for implementation, trajectory analysis, and auditing under my direction; every published number is verified against primary run logs, with negative results and retractions kept on the record.

---

### Aether Research Programme (Four Connected Pillars)

| Pillar | Repository / Report | Headline Evidence |
|---|---|---|
| **Failure Science & Lab Hub** | **[Aether](https://github.com/mohamud1961/Aether)** | **7,484** graded agent trials studied/classified (`797/853` internal failures ended in reported success; `15/16` audited failures had the deciding fact already in the workspace). Full [dated timeline](https://github.com/mohamud1961/Aether/blob/main/notebook/timeline.md) and [32 retired mechanisms](https://github.com/mohamud1961/Aether/blob/main/research/cemetery.md). |
| **Evaluation Science** | **[AssumptionBench](https://github.com/mohamud1961/Aether/blob/main/research/assumptionbench.md)** | Frontier agents inspected decisive contradicting evidence in **8/8** runs and acted on it in **0/8**. Preregistered pricing experiment: resolving one premise cut checking the next from **5/6 → 1/6** (`p = 0.042` one-sided). **9/10** L1 tasks pass five validity gates. |
| **Model-Level & Weight Research** | **[Unstated Values](https://github.com/mohamud1961/unstated-values)** · **[Weight-Level Report](https://github.com/mohamud1961/Aether/blob/main/research/weight-level-research.md)** | Mid-layer linear probes read "not stated" at **AUROC 1.00** (`Qwen2.5 0.5B–7B`); probe-gated steering cuts example copying **33 → 0/48** (`7B`). `Flint 40B` LoRA cut fill-ins **118 → 36/180** while exposing merged closing-bracket damage (`14/32 → 11/32` TB 2.1). `77` promotional `30B` SFT runs causally proved $1/L$ length bias (`0.490` vs `0.486` pred) and `4` preserved `Qwen3-8B` adapters isolated *verification syntax without verification semantics*. |
| **Harness Engineering** | **[Core Agent](https://github.com/mohamud1961/core-agent)** | Lean Python agent runtime built as Aether's clean measurement instrument: matched Codex on 25 Terminal-Bench 2.1 tasks (**25/25** each, same model) at **26% lower cost** (`$0.416` vs `$0.563`). |

---

### Related Research Programme

- **[latent-handoff-safety-evidence](https://github.com/mohamud1961/latent-handoff-safety-evidence):** Public pre-registered evidence, sealed results, and checksums on monitoring and authorising AI-to-AI latent state handoffs (early-warning firewall AUROC `0.967`, harm `47% → 4%`; pre-output tool prediction `98.2%` vs `85.5%` text baseline).

---

### Current Status & Collaboration

- **Research status:** Active independent programme — temporarily paused from running new compute to prepare for funded open-weight autonomous validation, outcome-grounded environmental RL, and AssumptionBench L2 workflows.
- **Open to:** Research grants, fellowships, research engineering / evaluation collaborations, and RL environment or benchmark work. UK, remote.
- **Links:** [Aether Research Hub](https://github.com/mohamud1961/Aether) · [Weight-Level Research](https://github.com/mohamud1961/Aether/blob/main/research/weight-level-research.md) · [LinkedIn](https://www.linkedin.com/in/mohamud-m-33558328a/)
