---
name: opsx-verify
description: >-
  Verify that an implemented OpenSpec change satisfies its delta specs, design, tests, the Ponytail
  ladder and OpenWiki requirements before archiving. Report only: it never edits code.
  Use when the user invokes /opsx-verify or opsx-verify, or wants to validate an implementation
  before archive.
license: Apache-2.0
compatibility: Requires the openspec CLI and git. Reads openwiki/ and AGENTS.md.
author: akatzmann (https://github.com/akatzmann)
attribution: >-
  Adapted from the Six-Pillar opsx-verify skill by akatzmann (Apache-2.0), with Beads and Superpowers worktree checks removed. Inspired by OpenSpec (MIT).
version: "1.2.0"
---
# OpenSpec Verify (`opsx-verify`)

> **Three-Pillar Agentic Engineering Suite** (derived from the Six-Pillar suite)  
> Adapted from the work of [@akatzmann](https://github.com/akatzmann) | Licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)  
> *Derived from OpenSpec (MIT) with Ponytail decision gates.*

Validates an implemented change across four dimensions: **Completeness**, **Correctness**, **Coherence & Ponytail**, and **OpenWiki readiness**.

> **Read-only:** this skill reports and never edits application code or specs. On a CRITICAL finding it offers to un-tick the affected tasks in `tasks.md` and send you back to `opsx-apply`.

---

## Step 1: Load the Change

1. **Project check.** Run `openspec list --json`. If `root` is `null`, stop and say so.
2. **Select the change.** Use the given name, or list changes and ask.
3. **Read state and artifacts:**
   ```bash
   openspec status --change "<name>" --json
   openspec instructions apply --change "<name>" --json
   ```
   Read `proposal.md`, `design.md`, `specs/` and `tasks.md`.
4. **Find the diff.** Use the change branch (`change/<name>`) against its base, or the commits the user names: `git diff <base>...HEAD`.

---

## Step 2: Run the Four Checks

### 1. Completeness
- **Tasks:** every `- [ ]` in `tasks.md` is ticked. An unticked task is **CRITICAL**.
- **Requirement coverage:** every `### Requirement:` in `specs/*/spec.md` has a corresponding implementation in the diff.
- **Decomposition audit (WARNING):** flag tasks that break the `opsx-propose` sizing rules (fail the "and" test, bundle independent items, need more than one commit).

### 2. Correctness
- For every `#### Scenario:` in the delta specs, verify the code handles the condition and a test covers it.
- Run the relevant test suite and confirm it passes.
- **E2E gate:** if a repo-local `verify` skill or workflow exists (e.g., `.claude/skills/verify/SKILL.md`), run it. A failure is **CRITICAL**.
- **Invariants and flakiness:** changes to parsers, serializers, state machines, codecs or migrations need at least one property, invariant or differential test. Tests must not hide flakiness with `sleep`, blind retries or skipped assertions.

### 3. Coherence & Ponytail Audit
- **Diff-triggered review:** from the diff, list the touched modules. If `REVIEW.md` exists, audit the diff against every applicable rule. Read the relevant `openwiki/caveats/` notes and confirm known invariants and gotchas are preserved.
- **Design and ADRs:** the implementation follows `design.md` and respects existing ADRs in `openwiki/`.
- **Ponytail ladder (`AGENTS.md`):** flag needless new dependencies (Rung 5), speculative abstractions or dead helpers (Rungs 1, 2, 6), and any weakened validation, error handling or security check (protected non-negotiables).

### 4. OpenWiki Readiness and Integrity
- **Sync items:** list the ADRs, caveats, architecture, runbook or domain pages that must be added or updated when the change is archived, including anything `opsx-apply` reported under "Discovered OpenWiki knowledge".
- **Integrity** (for pages touched or planned):
  - `rg -n "openwiki_generated" openwiki/` returns nothing.
  - `python3 .claude/skills/openwiki/scripts/wiki_scout.py overview --root openwiki --stale-only` shows no unexpected stale pages.
  - Pages have double-quoted `type`, `title` and `description`, valid UTC timestamps, and no broken relative `.md` links.
  - Claims match primary sources, with no attribution inversions or lossy omissions.

---

## Step 3: Report

```markdown
## Verification Report: <change-name>

| Dimension | Status | Summary |
| :--- | :--- | :--- |
| **Completeness** | PASS / FAIL | X/Y tasks ticked, N/N requirements implemented |
| **Correctness** | PASS / FAIL | M/N scenarios tested, suite and verify gate green |
| **Coherence & Ponytail** | PASS / WARN | design, REVIEW.md, caveats, ADRs and ladder respected |
| **OpenWiki Readiness** | READY / ISSUES | <pages to update on archive, integrity findings> |

### Issues by Priority
- **CRITICAL** (must fix before archive): ...
- **WARNING** (should fix): ...
- **SUGGESTION** (nice to fix): ...
```

If CRITICAL issues exist, offer to un-tick the affected tasks in `tasks.md` and return to `opsx-apply`. Otherwise, recommend `openspec-archive-change` and remind the user that it should hand the OpenWiki sync items to the `openwiki` skill (Mode B). Then stop.
