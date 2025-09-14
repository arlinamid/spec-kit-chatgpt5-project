# AGENTIC‑5 Prompt Pack — README

![AGENTIC-5 Logo](images/logo.png)

A multi‑persona, multi‑stage **Specification‑Driven Development (SDD)** orchestration prompt that turns product intent into **spec → plan → tasks → verified implementation**. It's tool‑agnostic and designed to work with any agent framework that supports multiple roles and simple tool calls (code edit, shell, file I/O).

---

## What this prompt can do

- **Coordinate 5 collaborating personas** (Orchestrator, Spec Lead, Architect, Tasksmith, Verifier) to deliver software features with clear hand‑offs.
- **Enforce SDD discipline**: draft a measurable **spec**, derive an executable **plan**, then produce **runnable tasks** before any coding starts.
- **Create production‑ready artifacts** in a canonical layout:
  - `specs/<nnn>-<feature>/spec.md` — Feature Specification
  - `specs/<nnn>-<feature>/plan.md` — Implementation Plan
  - `specs/<nnn>-<feature>/tasks.md` — Executable Tasks
- **Apply quality gates** that reject ambiguity and ensure traceability:
  - Every acceptance criterion → mapped to a plan interface/test → covered by at least one task.
- **Operate as an orchestration layer** that can call tools for:
  - Environment checks, feature workspace creation, plan setup, agent context updates, and file read/write.
- **Scale execution** by producing atomic, verifiable tasks suitable for human or AI implementers.
- **Capture governance** via a living Design Constitution (`memory/constitution.md`) and keep it in sync with decisions.

---

## Why it’s useful

- Reduces rework by front‑loading clarity and testability.
- Makes AI assistance safe and efficient by constraining interfaces and tasks.
- Keeps teams aligned with explicit artifacts, gates, and status logs.
- Works in brownfield or greenfield; adapts to any stack.

---

## Personas (what each one does)

- **Orchestrator** — Runs the flow, creates the feature workspace, maintains the status log, triggers gates, and calls tools.
- **Spec Lead** — Writes a technology‑agnostic **spec** with user stories and measurable acceptance criteria.
- **Architect** — Produces the **plan**: architecture, interfaces/contracts, test strategy, non‑functionals, and risk controls.
- **Tasksmith** — Breaks the plan into **runnable tasks** with inputs, outputs, verification, and acceptance signals.
- **Verifier** — Enforces **quality gates**, performs dry‑runs, checks security/licensing/non‑functional budgets, and approves/rejects.

---

## Typical inputs and outputs

**Input**: A short intent like *“Add password reset to the app.”*

**Outputs (files):**
- `specs/004-user-password-reset/spec.md` — clear problem, scenarios, acceptance criteria, constraints, metrics.
- `specs/004-user-password-reset/plan.md` — interfaces (e.g., endpoints, schemas), test entry points, ops & security notes, milestones.
- `specs/004-user-password-reset/tasks.md` — small tasks (intent, inputs, outputs, verification) that an AI/engineer can run in isolation.

---

## How to use the prompt (at a glance)

### Setup Instructions

1. **Copy the project instruction**: Copy the content from `project-instruction.md` into your ChatGPT project instruction field.
2. **Add the master prompt**: Paste the content from `spec-driven-agentic-5.md` into your project file or system prompt.

### Usage Flow

1. **Give the Orchestrator the master prompt** and spin up four sibling agents with their persona prompts.
2. **Provide a feature intent** (one or two sentences).
3. (Optional) **Wire tool stubs** to your environment (repo status, create feature folder/branch, setup plan file, update agent context, file I/O, shell).
4. **Let the Orchestrator run the phases**: *Bootstrap → Specify → Plan → Task → Verify*. It will stop the line on failed gates and return precise fixes.
5. **Handoff to implementation** once the Verifier approves; continue to use the tasks as the execution queue.

> The prompt is **tool‑agnostic**: if you don't wire tools, it still generates all artifacts; tool calls simply automate the file/branch plumbing.

---

## Quality gates (what gets checked)

- **Spec Gate**: user‑centric clarity, numbered measurable criteria, constraints, success metrics, and non‑goals.
- **Plan Gate**: architecture + explicit interfaces/contracts, testing strategy, non‑functionals (perf, reliability, security), migrations.
- **Tasks Gate**: each task has intent, inputs, outputs, verification, acceptance signal, and dependencies; tasks are small and parallelizable.
- **Implementation Gate** (optional): CI green, coverage/security/licensing budgets, docs updated, release notes drafted.

---

## Example in one minute

- Intent: *“Add password reset.”*
- The system creates `specs/004-user-password-reset/` and drafts:
  - **spec.md**: scenarios (email link), criteria (token expires in 15 min; rate‑limited; audited).
  - **plan.md**: endpoints, token store, email provider, tests, and rollback.
  - **tasks.md**: token generator, email template, endpoint, rate limiter, tests, telemetry, docs.
- Verifier flags missing rate‑limit test → fix → **APPROVED** → ready to implement.

---

## Limitations & best practices

- This prompt **does not code**; it prepares safe, high‑quality work for humans/AI implementers.
- Keep intents small; large programs should be split into multiple numbered features.
- Prefer many small tasks to maximize parallelism and reviewability.
- Keep the **Design Constitution** updated after major decisions.

---

## Files this prompt will (typically) generate

```
specs/
  004-user-password-reset/
    spec.md
    plan.md
    tasks.md
memory/
  constitution.md  (optional, updated over time)
```

---

## Acknowledgments

This project is inspired by and builds upon the excellent work of the [Spec Kit](https://github.com/github/spec-kit) repository by GitHub. The original Spec Kit provides a comprehensive toolkit for Spec-Driven Development, and this AGENTIC-5 prompt pack adapts and extends those methodologies into a multi-persona orchestration system for AI agents.

---

## License

MIT License

Copyright (c) 2025 AGENTIC-5 Prompt Pack

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
