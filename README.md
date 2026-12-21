# Patch-Eval & Triage Harness — Hour 1 Collaborator README

> **Sprint:** 8-Hour SWE-ML & GSoC Build Sprint  
> **Current Block:** Hour 1 of 8 — Repo & Fixture Contract  
> **Goal:** Establish a reproducible, typed repository contract and a baseline failing task fixture before writing any execution or scoring logic.

---

## 1. Aim of Hour 1

The objective of this first hour is to eliminate ambiguity across collaborators by locking down:
1. A clean, predictable directory layout.
2. Typed data schemas (`TaskSpec`, `PatchCandidate`, `EvalResult`) that act as the contract between all future harness stages.
3. One self-contained seed fixture (`fixtures/task_01_parser/`) with both public tests and regression tests so every teammate observes the exact same baseline failure.
4. An append-only audit log (`logs/runs.jsonl`) ready to record runs without overwriting prior history.

**Non-goals for Hour 1:** Do not build the subprocess runner, LLM/patch generator, scoring weights, or Markdown reporting yet.

---

## 2. Expected Outcomes (Definition of Done)

By the end of Minute 60, the team must have:
- [ ] Repository directory tree created under `patch-eval-harness/`.
- [ ] `harness/schema.py` implemented with JSON-serializable dataclasses and explicit validation/serialization helpers.
- [ ] `fixtures/task_01_parser/` containing `code.py`, `test_public.py`, and `test_regression.py`.
- [ ] Verified baseline run showing `test_public.py` passing (or clearly documented) and `test_regression.py` failing on the unmodified seed.
- [ ] `logs/runs.jsonl` initialized (empty or containing a single schema-verified baseline record).

---

## 3. 60-Minute Roadmap & Execution Plan

| Time Window | Stage | Owner Focus | Deliverable |
| :--- | :--- | :--- | :--- |
| **00–15 min** | **Scaffold & Hygiene** | Repo setup | Directory tree, `.gitignore`, empty `logs/runs.jsonl` |
| **15–35 min** | **Data Contract** | Core harness | `harness/schema.py` (`TaskSpec`, `PatchCandidate`, `EvalResult`) |
| **35–55 min** | **Seed Fixture** | Test/benchmark author | `fixtures/task_01_parser/{code.py, test_public.py, test_regression.py}` |
| **55–60 min** | **Baseline Verification** | QA / Integrator | Recorded baseline failure + quick handoff note for Hour 2 |

---

## 4. Collaborator Instructions

### Step 1: Scaffold the Repository (Minutes 00–15) ![Done](https://shields.io)
Create the following structure from your working directory:

```text
patch-eval-harness/
├── README.md
├── .gitignore
├── cli.py                        # Stub entrypoint for Hour 2+
├── harness/
│   ├── __init__.py
│   ├── schema.py                 # Typed contracts (Hour 1)
│   ├── runner.py                 # Subprocess sandbox (Hour 2)
│   ├── scorer.py                 # Hard gates + tie-breakers (Hour 4)
│   └── report.py                 # Taxonomy & lineage output (Hour 5)
├── fixtures/
│   └── task_01_parser/
│       ├── code.py
│       ├── test_public.py
│       └── test_regression.py
└── logs/
    └── runs.jsonl
```
Add standard Python/artifact ignores to `.gitignore` (`__pycache__/`, `*.pyc`, `.pytest_cache/`, `*.egg-info/`). Keep `logs/runs.jsonl` tracked only if intentionally storing small fixture baselines; otherwise ignore large local run dumps.

### Step 2: Implement the Schema Contract (Minutes 15–35)
In `harness/schema.py`, use Python `dataclasses` with explicit types and `to_dict()` / `from_dict()` helpers so every module communicates through one contract:
- `TaskSpec`: `task_id`, `title`, `target_file`, `public_tests`, `regression_tests`, `timeout_sec`, `max_diff_lines`.
- `PatchCandidate`: `patch_id`, `task_id`, `parent_id` (optional for lineage), `strategy` (`baseline`, `minimal_fix`, `edge_case_guard`, `refactor_clean`), `unified_diff`.
- `EvalResult`: `run_id`, `task_id`, `patch_id`, `stage` (`public`, `regression`), `passed`, `exit_code`, `duration_ms`, `failure_category` (optional: `assertion`, `timeout`, `syntax`, `regression`, `none`), `stderr_excerpt`.

**Rule for collaborators**: Do not pass raw dicts between modules once `schema.py` is merged.

### Step 3: Author the Seed Fixture (Minutes 35–55)
Build `fixtures/task_01_parser/` around a small, deterministic problem (e.g., parsing key-value `query/config` strings with quoted values or escaped delimiters):
- `code.py`: Intentionally incomplete or buggy implementation (handles simple `a=1&b=2` pairs, mishandles empty values, duplicate keys, or quoted delimiters).
- `test_public.py`: Basic happy-path assertions that contributors can see upfront.
- `test_regression.py`: Edge-case assertions that catch regressions and incomplete fixes (the hard gate).

**Rule for collaborators**: Keep fixtures self-contained with zero network calls and deterministic execution order.

### Step 4: Baseline Sanity Check & Handoff (Minutes 55–60)
Run the fixture tests manually to confirm the baseline reproduces the expected failure before touching `runner.py`. Record:
- Python version and OS environment.
- Which tests passed vs. failed.
- Any ambiguity in TaskSpec fields that needs resolution before Hour 2.

## 5. Coordination & Review Norms
- **Small, scoped edits**: Each collaborator owns one file during Hour 1 to avoid merge conflicts.
- **No silent contract drift**: If a field must change in `schema.py`, announce it in the group before editing downstream fixtures.
- **Evidence over intuition**: Always attach failing test names and exit codes when reporting a broken fixture.
