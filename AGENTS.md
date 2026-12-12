# AI Agent Workflow & Core Engineering Constitution

> **Three-Pillar Agentic Engineering Architecture**  
> Derived from the Six-Pillar architecture formulated by [@akatzmann](https://github.com/akatzmann) | Licensed under [Apache-2.0](LICENSE).  
> *Integrates OpenSpec (MIT), OpenWiki (MIT), and the Ponytail Decision Ladder (Dietrich Gebert, MIT).*

This file defines the always-on workflow, tool boundaries, and engineering principles for all repository interactions.

---

## 1. The Ponytail Decision Ladder & Core Principles (Always-On)

> **The Ponytail Decision Ladder**  
> Formalized into a 7-step lifecycle gate by [@akatzmann](https://github.com/akatzmann).  
> Based on the Ponytail minimalism principles and ladder concept by [Dietrich Gebert](https://github.com/dietrichgebert/ponytail) (MIT License).

Before proposing an architecture, decomposing tasks, adding dependencies, or writing any code, you **must** adopt the Ponytail mindset: **rigorous about reading, lazy about writing new code**.

### Core Operational Principles
1. **Proportional Depth & Parallel Tool Batching:**
   - **Tier 1 (Conversational & Status Queries):** Answer directly or use only the minimal required lookup without scanning `openspec/` or `openwiki/`.
   - **Tier 2 (Targeted Operations, Research & Single-File Fixes):** Read only the directly relevant skill/file or run a focused search; batch independent read/status calls in parallel within a single turn.
   - **Tier 3 (Architecture, Multi-File Engineering & OpenSpec Workflows):** Read first and trace deeply — thoroughly inspect `openwiki/`, `openspec/`, and existing codebase execution paths before proposing or modifying code.
2. **Walk the 7-Step Ponytail Decision Ladder (Stop at the First Rung That Works):**
   - **Rung 1 — Does this need to exist at all? (YAGNI):** If a feature, layer, abstraction, or config option is not strictly required by the user request or spec, do not build it.
   - **Rung 2 — Is the solution already in the codebase?** Search for and reuse existing helpers, components, patterns, and utilities instead of inventing parallel ones.
   - **Rung 3 — Does the standard library handle it?** Prefer built-in language and runtime primitives over third-party packages.
   - **Rung 4 — Does a native platform feature provide it?** Use native OS, runtime, database, CLI, or browser capabilities before custom code.
   - **Rung 5 — Does an already-installed dependency solve it?** Inspect package manifests (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, etc.) before introducing any new dependency.
   - **Rung 6 — Can it be written in one clear line?** Favor direct, idiomatic expressions over multi-file ceremony or premature abstraction.
   - **Rung 7 — Only then: Write the minimum implementation.** Write the smallest, cleanest, most maintainable code that satisfies the requirement.
3. **Protected Non-Negotiables:** Minimalism **never** compromises safety. Trust-boundary validation, error handling, security checks, PII/secret hygiene, accessibility, and automated tests are strictly protected and must never be skipped.

---

## 2. Three-Pillar Workflow Architecture

| Pillar | Role | Scope & Ownership |
| :--- | :--- | :--- |
| **A) OpenSpec (`openspec-*` skills)** | Lifecycle & Spec Control | Owns `openspec/`. Lifecycle: `openspec-explore` -> `openspec-propose` -> `openspec-apply-change` -> `openspec-archive-change`. Task state lives in `openspec/changes/<name>/tasks.md` checkboxes. |
| **B) Ponytail** | Anti-Bloat Decision Ladder | Cross-cutting. Applied during design (`openspec-explore`, `openspec-propose`) and implementation (`openspec-apply-change`). |
| **C) OpenWiki (`openwiki`)** | Project Encyclopedia & Institutional Memory | Owns `openwiki/` (guided by `openwiki/INSTRUCTIONS.md`). The general encyclopedia for the entire project: domain knowledge, concepts, research, architecture, ADRs, implementation caveats, and runbooks. |

---

## 3. Invariant Rules

1. **OpenWiki First & Last (Mandatory):**
   - **Read:** Consult `openwiki/` during `openspec-explore`, `openspec-propose`, and whenever domain or project context is needed. For unfamiliar or multi-concept topics, orient first with `python3 .claude/skills/openwiki/scripts/wiki_scout.py` (`search`, `overview --section`, `neighbors`) before falling back to `rg` (reserve `rg` inside `openwiki/` for regex, punctuation, or exact-literal patterns; use it freely outside `openwiki/`). **Always** read complete matched `.md` pages before answering rather than synthesizing from search snippets.
   - **Write:** Update `openwiki/` (via the `openwiki` skill / CLI, respecting `openwiki/INSTRUCTIONS.md`) whenever durable project knowledge is added or modified, and during `openspec-archive-change`. Never restrict OpenWiki to code-only documentation.
2. **Task State in `tasks.md`:** Track task progress with the checkboxes in `openspec/changes/<name>/tasks.md`. Keep tasks atomic: one sentence, one reviewable diff.
3. **Strict Explore/Propose Boundary (The Agreement-Trap Invariant):**
   - `openspec-explore` is strictly read-only for thinking, mapping, and evaluating — never write application code.
   - `openspec-propose` creates specification artifacts under `openspec/changes/`, but is read-only with respect to the application codebase.
   - Even if the user says *"Agreed"*, *"Sounds good"*, *"Proceed"*, *"Go ahead"*, or asks to build it during explore or propose, you MUST NOT begin modifying application code. Stop and prompt for the next lifecycle phase (`openspec-propose` after explore, `openspec-apply-change` after propose).
   - Application code may ONLY be written during `openspec-apply-change`.
4. **Bootstrap (idempotent, never overwrites existing files):**
   ```bash
   [ -d .git ] || git init
   [ -f openspec/config.yaml ] || openspec init --tools none --no-animation
   mkdir -p openwiki
   ```
