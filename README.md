# Solution Flow CLI

**Solution Flow** is an opinionated, pluggable CLI that gives **LLMs context, structure, and guardrails** so “vibe coding” becomes **focused, safe to iterate, and productive**.

Think of it as **architecture aware vibe-coding-on-rails** for humans and AI assistants:
- Standardized project and repo structure for better LLM grounding  
- Pre-commit & CI guardrails to prevent foot-guns  
- Pluggable engines (OPA, PlantUML, Mermaid, Spec/BDD) so teams choose their tools

  
## Why this helps LLMs
- **Consistent structure** (templates) → better grounding and fewer hallucinations  
- **Explicit policies** (naming, mandatory files, security baselines) → LLM suggestions align with standards  
- **Guardrails** (pre-commit + CI) → safe iteration loops for AI-generated diffs  
- **Diagrams/specs** → shared context for architectural reasoning and testable behavior  
- **Contextual, guided iteration** → instead of “barreling downhill” with unbounded generation, Solution Flow provides rails that let LLMs (and humans) co-create step by step, advancing toward an intended end state

## Hierarchy
- **EA**: org-wide policies, approved plugins/templates, signed bundles  
- **SA**: program-level governance; inherits EA and **tightens** rules  
- **Feature repos**: standalone service repos that **reference** an SA. Feature can add local constraints but cannot loosen higher level constraints.

## Quick Start

### 1) Install

The Solution-Driven Development CLI is distributed via [`uv`](https://docs.astral.sh/uv/).


#### Prerequisites
- [Python ≥3.10](https://www.python.org/downloads/)
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

#### Install globally

[![Latest Release](https://img.shields.io/github/v/release/<your-org>/<your-repo>?sort=semver)](https://github.com/<your-org>/<your-repo>/releases)

```bash
uv tool install --from git+https://github.com/<your-org>/<your-repo>.git@v.0.1.0 sfd
```

### 2) Initialize an EA repo
```bash
sfd init-ea enterprise-architecture
```

Creates:

```bash
enterprise-architecture/
├─ policy/         # org-wide policies (yaml + rego)
├─ templates/      # approved scaffolds
├─ plugins/        # plugin registry
└─ docs/           # EA documentation
```

### 3) Initialize a Solution Architecture repo
```bash
# SA repo with Mermaid
sfd init-sa project-name --diagrams mermaid

# SA repo with PlantUML (default)
sfd init-sa project-name
```
(init-sa installs Solution Architecture guardrails by default: pre-commit + CI)

#### Repository Structure

This Solution Architecture Repository (SAR) is organized into the following components:

- **`conops/`**  
  Optional, lightweight **Concept of Operations** — background mission context and stakeholder scenarios.

- **`capabilities/`**  
  Organization-wide **capability registry** (`registry.yaml`) mapping business outcomes to IDs (CAP-###).

- **`domains/`**  
  **Domain map** and **bounded contexts**, plus **invariants** that must always hold true.

- **`contexts/`**  
  C4 model diagrams:  
  - `c4-context.puml` (Level 1 Context: system in its environment)  
  - `c4-container.puml` (Level 2 Container: major services, databases, interfaces)

- **`views/`**  
  Cross-cutting architectural views:  
  - `security.md` (identity, tokens, secrets, data classification)  
  - `deployment.puml` (infra topology)  
  - `data/` (ERDs such as `payments-erd.puml`)

- **`standards/`**  
  Shared rulesets (e.g., `openapi-ruleset.yaml`) for linting contracts and enforcing **secure-by-default** practices.

- **`contracts/`**  
  Golden source of truth for service interfaces:  
  - `openapi/*.yaml` — synchronous REST APIs  
  - `asyncapi/*.yaml` — event streams/topics  
  - `schemas/*.json` — shared data schemas  
  - `_bundles/` — bundled outputs for distribution

- **`adrs/`**  
  **Architecture Decision Records** (ADRs) that capture the “why” behind decisions.

- **`catalog/`**  
  **Service catalog** mapping services → owners, capabilities, contract refs, SLAs.

- **`docs/`**  
  Additional documentation and `solutionflow.yaml` (links this repo to service repos via Solution Flow).

- **`scripts/`**  
  CLI tooling (`sf`) and helper scripts for validation, checks, and enforcement.

- **`.github/workflows/`**  
  CI workflows for contract validation, diagram rendering, and Solution Flow checks.

##### Key Concepts

- **Capabilities → Domains → Contexts → Views → Contracts → ADRs → Catalog**  
  A traceable chain from business intent down to executable architecture and service delivery.

- **Fitness Functions**  
  Standards, contracts, and invariants are enforced automatically via CI/CD using the `sf` CLI.


### 4) Scaffold a new feature repo (standalone) and link it to the SA
create the feature repo in its own directory (not inside the SA repo)
```bash
sfd init sd-orders-api \
  --template go-http-service \
  --sa-url https://github.com/yourorg/payments-platform.git
```
(init adds guardrails by default: pre-commit + CI)

--template allows you to sepcify a curated generator packs (e.g., go-http-service, node-express-service, python-fastapi, aws-worker) that create opinionated but pluggable scaffolding (dirs, handlers, tests, observability, CI). They set a solid baseline so LLMs have consistent context.

#### Repository Structure

This service repository is organized to align with **Solution-Driven Development (SDD)** and Solution Flow:

- **`spec/`**  
  Feature-level specs and design intent. Each feature lives in its own subdirectory:
  - `feature.yaml` — feature metadata (ID, linked capabilities, owner, status).
  - `ACCEPTANCE_CRITERIA.md` — acceptance criteria derived from spec.
  - `stories/*.md` — implementation stories/tasks.
  - `specflow/` — optional Spec-Flow plugin outputs (`spec.md`, `plan.md`, `tasks.md`).

- **`contracts/`**  
  Service-specific API and event definitions:
  - `openapi/*.yaml` — service REST APIs (local copy, linked to SAR golden contracts).
  - `asyncapi/*.yaml` — event definitions.
  - `schemas/*.json` — service-scoped schemas.

- **`src/`**  
  Application source code. Enforced by dependency rules (e.g., layering checks).

- **`tests/`**  
  Automated tests, including contract and invariant validation.

- **`docs/`**  
  Local documentation and references. Can include service ADRs if decisions are service-scoped.

- **`scripts/`**  
  Helper tooling:
  - `sf` — Solution Flow CLI dispatcher.
  - `specflow_sync.py` — keeps specflow outputs and scaffold in sync.
  - `sf_check_*` — individual fitness function checks.

- **`.github/workflows/`**  
  CI pipelines for:
  - Solution Flow checks (`solutionflow.yml`)
  - Build/test jobs
  - Optional specflow sync enforcement

##### Key Concepts

- **Spec → Feature → Code**  
  Features flow from high-level specs into acceptance criteria and stories, then into code.

- **Contracts as Guardrails**  
  Contracts in this repo are validated against SAR golden copies; drift is detected in CI.

- **Fitness Functions**  
  `sf check` runs local/CI checks (contracts, standards, invariants, deps) to enforce consistency with SAR.

- **Optional Plugins**  
  Spec-Flow integration is optional; when enabled, outputs (`spec.md`) auto-sync to feature metadata and ACs.

---

## Template Packs (examples)

- `go-http-service` — Go HTTP API with tests & observability  
- `node-express-service` — Node/TS service with eslint/prettier/jest  
- `python-fastapi` — FastAPI with pytest & typing  
- `aws-worker` — Queue-triggered worker (SQS/PubSub/Kafka variants)

Each pack:
- Defines required variables (validated schema)  
- Generates files via safe templates (no code eval)  
- May run plugin post-steps (e.g., render a sample C4 diagram)

### Commands (by layer)

#### EA-level
- `init-ea <name>` — bootstrap an Enterprise Architecture repo  
- `policy publish` — cut & sign a policy bundle for distribution (EA → SA/feature)  
- `plugin list|install|use|doctor` — manage approved plugin versions

#### SA-level
- `init-sa <name>` — bootstrap a Solution Architecture repo (installs guardrails)  
- `policy sync|show` — pull and view EA policies; SA may **tighten**, not loosen  
- `validate` — check SA internal consistency and referenced feature repo manifests

#### Feature-level
- `init <service>` — create a service repo from a template (**adds guardrails by default**)  
- `scaffold <slice>` — add api/worker/job/lib slices to an existing repo  
- `add guardrails` — (re)install pre-commit, CI, CODEOWNERS, SECURITY.md  
- `validate` — run local checks (same as CI) with effective policy (EA ⊕ SA ⊕ Feature)

---

## Plugins

**Goal:** Let teams pick tools while keeping execution safe and predictable.

- **Policy engine:** OPA/Rego (embedded lib by default; external allowed via plugin) 
- **Spec/BDD:** SpecFlow / Cucumber (optional)  
- **Linters & scanners:** gitleaks, dependency audit, language linters (Go/Node/Python, etc.)

Plugins are declared in the **EA repo** registry, may be narrowed at SA, and selected at Feature.  
All invocations are **arg-vector execs** with checksum pinning and timeouts.

---

## Default Guardrails

- **Pre-commit** installed on `init-ea`, `init-sa`, and Feature `init` by default  
- **CI workflow** dropped automatically (see below)  
- Mandatory files: `README.md`, `LICENSE`, `SECURITY.md`, `CODEOWNERS`, `CONTRIBUTING.md`  
- Security baseline: secrets scan (`gitleaks`), dependency audit, language lints/formatters  
- Policy inheritance: EA sets floor → SA tightens → Feature can add local constraints (cannot loosen)

---

## GitHub Actions we include (out of the box)

1. **Validate** (`.github/workflows/validate.yml`)  
   - Runs `sfd validate --strict` on PRs/pushes  
   - Executes linters/scanners (per language), OPA policy eval, and checks diagram/spec freshness

2. **Policy Sync Check** (`policy-sync.yml`)  
   - On schedule and on EA release events, checks if SA/feature repos are **behind** the EA policy bundle  
   - Fails with actionable output (what changed, how to sync)

3. **Pre-commit Enforcement** (`pre-commit.yml`)  
   - Verifies hooks ran (or re-runs in CI for belt-and-suspenders)  
   - Prevents bypass drift

4. **Diagram Build** (`diagrams.yml`)  
   - Renders PlantUML/Mermaid sources to `docs/diagrams/`  
   - Fails if sources changed but outputs weren’t updated

5. **Spec/BDD** (`spec.yml`) *(optional; enabled when plugin selected)*  
   - Compiles/runs SpecFlow/Cucumber suites and publishes results

6. **Release (CLI)** (`release.yml`)  
   - Cross-compiles `sfd` for darwin/linux/windows, signs artifacts, publishes checksums  
   - (EA repo) may also build & sign **policy bundles**

> Branch protection: We include a **branch protection recipe** (optional API step) to require the `Validate` check and minimum reviews.

---

## Validate (what it checks)

- Naming & structure (repo, dirs, module)  
- Mandatory files & license headers  
- Pre-commit presence and recent run  
- CI workflow healthy and pinned  
- Security baselines (secrets, deps, lang linters)  
- **Policy compliance** via OPA (EA ⊕ SA ⊕ Feature)  
- Diagram/spec freshness (if enabled)

