# Claims Operations Planner

**Experimental harness for evaluating AI-assisted development — from problem hypotheses to independent tests and human decisions.**

[日本語](README_ja.md) · [Technical reference](docs/readme-reference-v033-en.md) · [Change log](CHANGELOG.md)

**Status:** Exploratory PoC (v0.33.0). The codebase has not undergone a comprehensive code review and is not production-ready. This repository is a trial-and-error environment, not a reference architecture or a demonstration of autonomous software delivery.

## Why this project exists

An AI-generated program can run successfully without solving the right business problem. Adding a domain model, a sandbox, structured outputs, and repeated repair loops does not by itself establish that a requirement is valid or that a solution should be adopted.

This experiment investigates those boundaries using a fictional insurance-software SaaS customer in Germany. The example separates claims-status notifications from claims-handler assignment under deadlines, qualifications, and capacity constraints. UK FCA/FOS publications provide background evidence, not approved customer requirements or proof of the causes of delays.

The central question is **where AI-assisted development should be automated, where an independent check is necessary, and where a human must make the decision**.

## What happened in the experiment

A synthetic v0.33 run recorded on 2026-11-22 illustrates why workflow completion and business readiness must be assessed separately.

| Evaluation | Observed result | What it means |
| --- | --- | --- |
| Workflow execution | 18/18 COMPLETE | All recorded stages finished |
| Dogwood negative authorization cases | 8/8 PASS | Limited denial cases passed |
| Notification acceptance tests | 4/4 PASS | Synthetic feature tests only; customer integration untested |
| Discriminating DEV cases | 0/11 | The development set did not distinguish candidates |
| Selected R1 vs. Bounded Beam | 1/4 vs. 4/4 matches to CP-SAT optimum | A difference emerged on four separate post-selection synthetic cases |
| Qwen / ODA fresh blind RAW diagnosis | Both 0/2 | Neither passed these independent initial-response checks |
| AI technical proposal | DRAFT_WITH_WARNINGS | Three options generated; semantic inconsistencies remained |
| Diagnostic quality / business adoption | **HOLD / NO_GO** | Completion was not approval for production |

**Lesson:** more completed steps and retries are not necessarily better evidence. Evaluation design, representative counterexamples, requirement traceability, and independent verification matter as much as execution speed. This is a single synthetic run, not a model ranking or evidence of customer ROI, TCO savings, or generalization.

Recorded evidence bundle: `claims_full_run_v033_f69162f1-1507-48fc-9514-e39f56716656.zip` (as identified in the original experiment documentation).

## Architecture

The harness deliberately separates generated artifacts, execution permission, independent evaluation, and business adoption.

```mermaid
flowchart TD
    A["Public evidence / problem hypotheses"] --> B["Human review and evaluation contract"]
    B --> C["Qwen: design / code<br/>ODA: domain diagnosis"]
    C --> D["Human approval / Dogwood authorization"]
    D --> E["E2B sandbox<br/>Generated code / fixed Domain Skills"]
    E --> F["Independent evaluation<br/>DEV / HOLDOUT / behavior / exact comparison"]
    F --> G["Business and delivery assessment<br/>GO / HOLD / NO-GO"]
    G --> H["10R: unapproved technical proposals"]
    H --> I["Human reviews assumptions and next experiment"]
    I -. "Explicit next iteration" .-> B
```

| Component | Role |
| --- | --- |
| Evidence and requirements | Lexical RAG, source IDs and SHA-256; human review of hypotheses, feature scope and KPIs |
| Local LLMs | Ollama: Qwen3-Coder 30B for design/code/proposals; ODA-Fin-RL-8B for domain diagnosis. Neither is an independent oracle |
| Contracts | Pydantic / JSON Schema, cross-field checks and traceability; not a proof of semantic correctness |
| Authorization | Human approval, SQLite journal and Rust Dogwood Local Engine; fail-closed temporal authorization, separate from quality |
| Execution | E2B sandbox for generated Python and fixed Domain Skills; retain execution evidence |
| Evaluation | Fixed rubrics, behavioral probes, synthetic DEV/HOLDOUT, Bounded Beam and optional OR-Tools CP-SAT / small-instance exhaustive search |
| Advisory and UI | React / Vite, FastAPI, Docker Compose, JSON/Markdown/ZIP evidence; human-reviewed proposals and version history |

R0 starts with FIFO assignment. R1 compares generated code and fixed skills under the same assignment constraints. Selection uses DEV, not HOLDOUT or the post-selection optimum comparison. Exact optimality is claimed only when established by the solver or exhaustive search.

The notification feature has its own acceptance contract. Better scheduling KPIs cannot substitute for notification acceptance, and the causal link between assignment improvements and notification delays is unverified.

## Design lessons and next experiments

| Boundary | Observation / risk | Next validation (proposed) |
| --- | --- | --- |
| Problem → specification | Public evidence does not establish the customer's actual problem | Review hypotheses with domain experts; test alternative causal explanations |
| Specification → implementation | Valid JSON and executable code can still contradict requirements | Separate semantic checks from structural checks; strengthen feature-specific acceptance cases |
| Candidate → selection | DEV ties can conceal inferior candidates | Design discriminating cases before selection; keep independent tests held out |
| Execution → adoption | Sandbox success and authorization are not business validation | Compare against a simple fixed baseline; evaluate downstream business KPIs separately |
| Iteration → improvement | More repairs can obscure raw diagnostic failures | Preserve initial results, control retries, and measure incremental benefit and cost |

These are research directions, not demonstrated improvements. A simpler harness using a strong existing LLM, fixed skills and explicit checks should be a comparison baseline before adding complexity. Future work could evaluate whether predictive state-transition models help choose the next action (continue, repair, escalate or stop) at task boundaries. **World Models / JEPA, formal proof and autonomous CI/CD are not implemented here.**

## 10R: human-led iteration

The advisory layer reads saved evaluation results and generates three **unapproved** options: low-complexity, balanced PoC, and R&D. Demo inputs (EUR 30,000, two developers, 0.2 PM FTE, eight weeks) are editable fictional assumptions, not customer commitments. Semantic contradictions remain visible as `DRAFT_WITH_WARNINGS`; outdated proposals are marked `STALE_ADVISORY`. A reviewer can adjust assumptions and explicitly regenerate proposals or rerun necessary tests. Drafts never grant execution permission or production approval.

## Run locally

Prerequisites: Docker Compose, native Ollama (Mac Studio supported), and an E2B API key. The standard build also compiles the Rust authorization component.

```bash
ollama pull qwen3-coder:30b
ollama pull hf.co/alexsabaka/ODA-Fin-RL-8B-GGUF:Q4_K_M
bash scripts/setup-env.sh
# Set E2B_API_KEY in .env; do not commit secrets.
bash scripts/preflight-mac.sh
docker compose up --build
```

Open http://localhost:5173. The ODA GGUF is a third-party quantization, not a guarantee of equivalence to the original model. Real E2B runs require network access and may incur costs.

Use screen 10 for the full workflow. Review public evidence and approve the R1 experiment explicitly when prompted. Screen 10R shows the resulting advisory draft and stage-level evidence. Historical and new runs are stored under `artifacts/`.

## Documentation and limitations

- [Original full reference: setup, APIs, evaluation contracts and historical details](docs/readme-reference-v033-en.md)
- [Experiment protocol](docs/v08-claims-experiment-protocol.md) · [Domain Skill comparison](docs/v020-domain-skill-and-comparison.md)
- [Dogwood approval gate](docs/v024-dogwood-approval-gate.md) · [Candidate selection and gap evaluation](docs/v029-lexicographic-gap-selection-review-and-targeted-repair.md)
- [Human-led advisory loop](docs/v030-ai-advisory-human-loop.md) · [v0.33 draft handling](docs/v033-demo-assumptions-and-reviewable-drafts.md)

This is a single-user local demo with no production authentication, rate limiting or production-grade secret management. Actual customer data, legal/regulatory compliance, business ROI and end-to-end production integration are not validated. Do not expose it publicly or use it to make actual insurance decisions. Results and implementation claims in this README are based on the recorded project documentation; no comprehensive independent review or new execution is implied.
