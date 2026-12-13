---
name: opsx-apply
description: >-
  Project apply workflow: implement the tasks of an OpenSpec change one by one, grounded in
  OpenWiki and the Ponytail ladder, ticking each checkbox and capturing discovered caveats for archive.
  Use in this repository when the user invokes /opsx-apply or opsx-apply, or asks to implement
  or continue an OpenSpec change. Prefer this over the generic openspec-apply-change here.
license: Apache-2.0
compatibility: Requires the openspec CLI and git. Reads openwiki/ and AGENTS.md.
author: akatzmann (https://github.com/akatzmann)
attribution: >-
  Adapted from the Six-Pillar opsx-apply skill by akatzmann (Apache-2.0), with Beads dispatch and Superpowers worktrees removed. Inspired by OpenSpec (MIT).
version: "1.1.0"
---
# OpenSpec Apply (`opsx-apply`)

> **Three-Pillar Agentic Engineering Suite** (derived from the Six-Pillar suite)  
> Adapted from the work of [@akatzmann](https://github.com/akatzmann) | Licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)  
> *Derived from OpenSpec (MIT) with Ponytail decision gates.*

Implements the tasks of one OpenSpec change. This is the **only** phase in which application code is written (`AGENTS.md`, rule 3).

---

## Step 1: Select the Change and Check the Project

1. **Project check.** Run `openspec list --json`. If `root` is `null`, stop and ask whether to run `openspec init`. Never create `openspec/` as a side effect.
2. **Select the change.** Use the given name, infer it from the conversation, or auto-select if exactly one change is active. Otherwise list changes and ask. Announce: "Using change: <name>".
3. **Read the state:**
   ```bash
   openspec status --change "<name>" --json
   openspec instructions apply --change "<name>" --json
   ```
   - `state: "blocked"`: show the message and the missing artifacts, then stop. Do not implement.
   - `state: "all_done"`: report completion and suggest verification before archive. Stop.
   - Otherwise continue.
4. **Read every file in `contextFiles`** (proposal, specs, design, tasks). Treat `context` and `operationGuidance` from the response as constraints, and never copy them into files.

---

## Step 2: Ground in OpenWiki, Branch, and Apply the Ponytail Gate

1. **OpenWiki.** Read the `openwiki/` pages cited in `design.md` (and relevant ADRs and caveats) in full, using the `openwiki` skill (Mode A).
2. **Branch.** If on the default branch, create and switch to `change/<name>` before editing. Never commit unless the user asks.
3. **Ponytail.** For every task, walk the ladder in `AGENTS.md`: reuse existing code, stdlib, native features and installed dependencies before writing new code. Write the minimum implementation. Never skip validation, error handling, security, accessibility or tests (the protected non-negotiables).

---

## Step 3: Implement Tasks (Loop Until Done or Blocked)

For each pending task from the apply instructions:
1. Announce the task ("Working on task 3/7: ...").
2. Implement it with minimal, focused changes, and add or run tests for the specified behaviour.
3. Before ticking, confirm the checkbox at the returned `sourcePath` and `line` still matches the task text. If not, re-run the apply instructions.
4. Tick it `- [ ]` -> `- [x]` only when its specified behaviour is fully implemented, then re-run the apply instructions to confirm progress changed.

**Pause and ask** when: a task is unclear; the implementation reveals a design issue (suggest updating the artifacts); a task needs work beyond what the specs and tasks describe, or you are tempted to narrow, defer or drop specified behaviour; or an error or blocker appears. Never absorb added scope silently.

**Discovered knowledge.** If you find a non-obvious caveat, a platform quirk or an architectural decision worth keeping, list it for the archive step (under "Discovered OpenWiki knowledge" in your status report). Do not edit `openwiki/` during apply.

**Discovered work.** If new work is required, add it to `tasks.md` as a new task, applying the sizing rules of `opsx-propose`. Do not create a separate change unless the size trigger there is exceeded.

---

## Step 4: Report

Show tasks completed this session, overall progress ("N/M complete"), any discovered OpenWiki knowledge, and the branch name. If all tasks are done, recommend verifying against the specs before archiving, then stop. If paused, explain why and wait.
