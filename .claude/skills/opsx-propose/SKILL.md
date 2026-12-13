---
name: opsx-propose
description: >-
  Project propose workflow: turn an explored idea into an OpenSpec change (proposal, specs,
  design, tasks) grounded in OpenWiki and the Ponytail ladder, with sized tasks.
  Use in this repository when the user invokes /opsx-propose or opsx-propose, or wants a
  formal proposal and task list ready for apply. Prefer this over the generic openspec-propose here.
license: Apache-2.0
compatibility: Requires the openspec CLI. Reads openwiki/ and AGENTS.md.
author: akatzmann (https://github.com/akatzmann)
attribution: >-
  Adapted from the Six-Pillar opsx-propose skill by akatzmann (Apache-2.0), with Beads decomposition removed. Inspired by OpenSpec (MIT).
version: "1.1.0"
---
# OpenSpec Propose (`opsx-propose`)

> **Three-Pillar Agentic Engineering Suite** (derived from the Six-Pillar suite)  
> Adapted from the work of [@akatzmann](https://github.com/akatzmann) | Licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)  
> *Derived from OpenSpec (MIT) with Ponytail decision gates.*

Creates a complete OpenSpec change (`proposal.md`, `specs/`, `design.md`, `tasks.md`) grounded in OpenWiki and the Ponytail ladder.

> **Planning boundary (Agreement-Trap Invariant):** This workflow writes planning artifacts only. Never edit application code, even if the request says "build it", "go ahead" or "proceed". When the artifacts are done, stop and wait for a new request to start `openspec-apply-change`.

---

## Step 1: Clarify Intent, Consult OpenWiki, Apply the Ponytail Gate

1. **Derive the change name.** If the scope is unclear, ask one concise question. Use `kebab-case` (e.g., `add-token-cache`). If a change with that name exists, ask whether to continue it or create a new one.
2. **Consult OpenWiki.** Use the `openwiki` skill (Mode A): read `openwiki/quickstart.md`, relevant domain pages, **ADRs** and **caveats** in full. Respect documented constraints, or state explicitly which ADR the change supersedes.
3. **Ponytail design gate.** Run the idea through the 7-step ladder in `AGENTS.md`: does it need to exist (Rung 1), is it already in the codebase (Rung 2), stdlib, native platform, installed dependency (Rungs 3-5). Remove speculative abstractions before designing anything new.
4. **Inspect the real project** (read-only) before drafting, so tasks are grounded in what exists, not generic "explore the codebase" steps.

---

## Step 2: Scaffold and Write the Artifacts

1. **Project check.** Run `openspec list --json`. If `root` is `null`, stop and ask the user whether to run `openspec init`. Never create `openspec/` as a side effect.
2. **Create the change** with the CLI, never by hand:
   ```bash
   openspec new change "<name>"
   openspec status --change "<name>" --json
   ```
3. **For each artifact in dependency order** (follow `requires` edges from `status --json`, re-read completed dependencies from disk):
   ```bash
   openspec instructions <artifact-id> --change "<name>" --json
   ```
   Follow the returned `template`, `instruction`, `context` and `rules` as constraints. Do not copy `context` or `rules` into the files. Check `openspec list --specs` first so `proposal.md` reuses existing capability paths.
4. **`design.md` must:** cite the relevant OpenWiki pages, ADRs and caveats, and explain why the chosen approach is the minimal one under the Ponytail ladder.

---

## Step 3: Write `tasks.md` with the Sizing Rules

Use plain OpenSpec format: `## N.` topic headings (no checkbox) and `- [ ] N.M` leaf tasks. Note ordering in text, e.g. `(after 1.2)`.

Split a task if any check fails:
1. **"And" test:** its title is one sentence with no "and" or enumerations.
2. **One commit:** it lands as one coherent commit.
3. **Testable:** 1-5 concrete acceptance checks, at least one automated or observable.
4. **Reviewable:** roughly 300 changed lines or fewer, a handful of files.

A topic is a vertical slice that delivers independently verifiable value and owns its own tests and docs (no trailing "tests" or "docs" topic).

**Change size:** if a change exceeds about 3 topics or 7 tasks, or bundles features that could ship independently, split it into separate OpenSpec changes, or justify keeping it whole in `design.md`.

---

## Step 4: Validate and Report

```bash
openspec status --change "<name>"
openspec validate "<name>"
```

Report: the change location and artifacts, any size-split justification, which OpenWiki pages were consulted, and which wiki pages will need updating on archive. End with: *"The plan is ready for review. Ask me to apply it when you are ready."* Then stop.
