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

### Step 1: Scaffold the Repository (Minutes 00–15)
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
