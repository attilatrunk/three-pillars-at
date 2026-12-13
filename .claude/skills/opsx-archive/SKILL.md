---
name: opsx-archive
description: >-
  Finalize and archive a completed OpenSpec change: confirm task completion, sync delta specs to
  the main OpenSpec specs, move the change to archive, update OpenWiki with durable project
  knowledge and institutional memory, and confirm a clean working tree. Use in this repository
  when the user invokes /opsx-archive or opsx-archive, or wants to archive a finished change.
  Prefer this over the generic openspec-archive-change here.
license: Apache-2.0
compatibility: Requires the openspec CLI, the openwiki skill, and git.
author: akatzmann (https://github.com/akatzmann)
attribution: >-
  Adapted from the Six-Pillar opsx-archive skill by akatzmann (Apache-2.0), with Beads closure and the git-commit step removed. Inspired by OpenSpec (MIT).
version: "1.1.0"
---
# OpenSpec Archive + OpenWiki Sync (`opsx-archive`)

> **Three-Pillar Agentic Engineering Suite** (derived from the Six-Pillar suite)  
> Adapted from the work of [@akatzmann](https://github.com/akatzmann) | Licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)  
> *Derived from OpenSpec (MIT) with Ponytail decision gates.*

Finalizes a completed change across the pillars: **OpenSpec** (specs and archive) and **OpenWiki** (`openwiki/`).

---

## Step 1: Select Change & Verify Readiness

1. **Project check.** Run `openspec list --json`. If `root` is `null`, stop and say so.
2. **Select the change.** Use the provided name, or list active changes and ask. Announce: "Using change: <name>".
3. **Check OpenSpec artifact status:**
   ```bash
   openspec status --change "<name>" --json
   ```
   If any artifact is neither `done` nor `skipped`, warn and ask for confirmation before proceeding.
4. **Check task completion** via the `tasks.md` checkboxes (`- [x]` vs `- [ ]`) or the task counts from `openspec list --json`. If any task is incomplete, warn with the list and ask for confirmation. Recommend `opsx-verify` if it has not been run.

---

## Step 2: Sync Delta Specs & Archive the OpenSpec Change

1. **Validate the change before archive:**
   ```bash
   openspec validate "<name>"
   ```
2. **Sync delta specs and move the change to the archive:**
   - Run OpenSpec's native archive command:
     ```bash
     openspec archive -y "<name>"
     ```
   - Or, when an intelligent partial merge is needed (`ADDED`, `MODIFIED`, `REMOVED`, `RENAMED` requirements under `openspec/changes/<name>/specs/*/spec.md`), merge the deltas into `openspec/specs/<capability>/spec.md` first (using the `openspec-sync-specs` skill if installed), then move `openspec/changes/<name>` to the archive directory. If `<name>` already begins with `YYYY-MM-DD-`, keep it; otherwise use `openspec/changes/archive/$(date +%Y-%m-%d)-<name>`. Stop if the archive target already exists.
3. **Check the result:** run `openspec validate --specs` and confirm no delta-style headers (`## ADDED Requirements` etc.) remain in any main spec.

---

## Step 3: Synchronize OpenWiki (`openwiki/`)

Invoke the **`openwiki`** skill in **Mode B (Update Protocol)**:
1. **Pass completed change context:** the archived change directory (`openspec/changes/archive/...`), delta specs, design rationale, and any newly introduced or expanded domain concepts, research syntheses or theses.
2. **Pass discovered institutional memory:** architectural decisions to record as ADRs (`openwiki/adr/`), non-obvious gotchas or invariants (`openwiki/caveats/`), operational playbooks (`openwiki/runbooks/`). Include the "OpenWiki sync items" from `opsx-verify` and anything `opsx-apply` reported under "Discovered OpenWiki knowledge".
3. **Execute the update protocol:** the `openwiki` skill applies the quality contract for the page's archetype, synchronizes `openwiki/quickstart.md` routing and directory `index.md` files, and audits frontmatter and link integrity.
4. **POSIX EOF newline hygiene:** every created or updated wiki page ends with a single trailing newline.

---

## Step 4: Confirm and Offer a Commit

1. Run `git status --porcelain` and list what changed: the archive move, synced specs and updated `openwiki/` pages.
2. Check the diff for secrets, personal data and absolute paths before any commit.
3. **Do not commit unless the user asks.** If they do, write a clear message summarizing the archived change, then run `git status --porcelain` again to confirm a clean working tree.
