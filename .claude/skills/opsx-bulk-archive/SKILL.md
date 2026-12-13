---
name: opsx-bulk-archive
description: >-
  Bulk finalize and archive multiple completed OpenSpec changes at once: batch select changes,
  detect and agentically resolve delta spec conflicts against the codebase, move changes to the
  archive, and consolidate durable project knowledge and institutional memory in OpenWiki in a
  single pass. Use in this repository when the user invokes /opsx-bulk-archive or opsx-bulk-archive,
  or wants to archive multiple completed changes. For a single change use opsx-archive.
license: Apache-2.0
compatibility: Requires the openspec CLI, the openwiki skill, and git.
author: akatzmann (https://github.com/akatzmann)
attribution: >-
  Adapted from the Six-Pillar opsx-bulk-archive skill by akatzmann (Apache-2.0), with Beads closure and the git-commit step removed. Inspired by OpenSpec (MIT).
version: "1.1.0"
---
# OpenSpec Bulk Archive + OpenWiki Sync (`opsx-bulk-archive`)

> **Three-Pillar Agentic Engineering Suite** (derived from the Six-Pillar suite)  
> Adapted from the work of [@akatzmann](https://github.com/akatzmann) | Licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)  
> *Derived from OpenSpec (MIT) with Ponytail decision gates.*

Finalizes multiple completed changes in one cohesive batch across the pillars: **OpenSpec** and **OpenWiki (`openwiki/`)**.

It handles:
1. **Change discovery and multi-selection.**
2. **Batch readiness inspection** of artifact status, validation and task completion.
3. **Cross-change delta spec conflict detection and agentic resolution** against the codebase.
4. **One consolidated pre-archive review and a single confirmation gate.**
5. **Batch spec synchronization and archival** to `openspec/changes/archive/YYYY-MM-DD-<name>`.
6. **One consolidated OpenWiki synchronization** across all archived changes.
7. **A commit offer and a clean-tree check.**

---

## Step 1: Discover Active Changes & Prompt Selection

1. **Project check and query:**
   ```bash
   openspec list --json
   ```
   If `root` is `null`, stop and say so. If no active changes exist, tell the user "No active OpenSpec changes found to archive." and stop.
2. **Prompt for multi-selection** (AskUserQuestion with multi-select): show each active change with its schema and summary, plus an "All active changes" option. One or more selections are valid; two or more is the normal bulk case.
   - **Strict invariant:** never auto-select or auto-archive without an explicit user selection.

---

## Step 2: Batch Readiness & Status Inspection

For each selected change `<name>`:
1. **Artifact status:** `openspec status --change "<name>" --json`. Note completed (`done`) and pending artifacts among `proposal`, `specs`, `design`, `tasks`.
2. **Validate:** `openspec validate "<name>"`. Record warnings and errors.
3. **Task completion:** count `- [x]` against `- [ ]` in `tasks.md`.
4. **Catalog delta specs:** list each `specs/<capability>/spec.md` in the change and extract its requirement headers (`### Requirement: <name>`) with their `ADDED`, `MODIFIED`, `REMOVED` and `RENAMED` markers.

---

## Step 3: Cross-Change Delta Spec Conflict Detection & Agentic Resolution

1. **Map capability overlaps** as `capability -> [changes touching it]`:
   ```text
   conference-overview-ui -> [change-a, change-b]  <- CONFLICT (2+ changes touch capability)
   speakers-directory     -> [change-c]            <- OK (single change)
   ```
2. **Resolve conflicts agentically.** When two or more selected changes modify the same capability or overlapping requirements:
   - **Inspect the delta specs** to see what each proposes.
   - **Inspect the codebase** (`grep`, file inspection, `git log`) for concrete implementation evidence.
   - **Decide:**
     - *Only one change implemented:* sync only that change's delta. Mark the other's sync as skipped, with a warning.
     - *Both implemented:* choose a merge order: chronological by commit date or change creation (older first), or topological if one refines the other. If the requirements don't overlap, merge both additively.
     - *Neither implemented:* skip the sync for those requirements and warn.
   - **Record the rationale:** which change is applied, in what order, and why.

---

## Step 4: Consolidated Pre-Archive Table & Confirmation

Show one table for all selected changes:

```markdown
| Change | Artifacts | Tasks | Delta Specs | Conflicts | Readiness |
| :--- | :--- | :--- | :--- | :--- | :--- |
| change-alpha | Done (4/4) | 8/8 ticked | 1 spec | None | Ready |
| change-beta  | Done (4/4) | 12/12 ticked | 2 specs | ui-components (!) | Ready (Resolved) |
| change-gamma | 1 pending artifact | 4/6 ticked | None | None | Warning |
```

If conflicts were detected, list the resolution plan (for example: `ui-components`: both implemented, applying change-beta first, then change-alpha, chronological order). List any warnings explicitly (pending artifacts, unticked tasks, validation errors).

**Confirmation gate** (AskUserQuestion): "Proceed with bulk archiving N changes?"
- *(Recommended)* Archive all ready changes (skip warning changes)
- Archive all selected changes (including warnings)
- Cancel

**Strict invariant:** if the user cancels, stop immediately. Do not modify any files or move any directories.

---

## Step 5: Execute Delta Spec Synchronization & Archival

For each confirmed change, in the resolved order:
1. **Sync delta specs.**
   - Apply the resolved deltas (`ADDED`, `MODIFIED`, `REMOVED`, `RENAMED`) into `openspec/specs/<capability>/spec.md`, using the `openspec-sync-specs` skill if installed. Requirement headers, scenarios and descriptions must match the implemented code.
   - For non-conflicting changes with standard structure, the native command may be used instead: `openspec archive -y "<name>"`.
   - Afterwards run `openspec validate --specs` and confirm no delta-style headers remain in any main spec.
2. **Move the change to the archive.**
   - `mkdir -p openspec/changes/archive`
   - Target name: keep `<name>` if it already begins with `YYYY-MM-DD-`; otherwise `openspec/changes/archive/$(date +%Y-%m-%d)-<name>`.
   - **Collision guard:** if the destination exists, append `-1`, `-2` and so on, so nothing is overwritten.
   - `mv "openspec/changes/<name>" "openspec/changes/archive/<target-name>"`
   - Confirm `.openspec.yaml` is retained inside the archived change.

---

## Step 6: Consolidated OpenWiki Sync (`openwiki/`)

Instead of N separate documentation passes, invoke the **`openwiki`** skill once in **Mode B (Update Protocol)**:
1. **Pass the consolidated change context:** all archived change directories, the merged delta specs, and every newly introduced or expanded domain concept, research synthesis or thesis.
2. **Pass the consolidated institutional memory:** architectural decisions to record as ADRs (`openwiki/adr/`), caveats and invariants (`openwiki/caveats/`), and runbooks (`openwiki/runbooks/`). Include the sync items from `opsx-verify` and anything `opsx-apply` reported as discovered knowledge.
3. **Run a single-pass update:** apply the quality contract for each page's archetype, synchronize `openwiki/quickstart.md` and directory `index.md` files once, and audit frontmatter and link integrity.
4. **POSIX EOF newline hygiene:** every created or updated page ends with one trailing newline.

---

## Step 7: Confirm and Offer a Commit

1. Run `git status --porcelain` and list what changed: the archive moves, synced main specs and updated `openwiki/` pages.
2. Check the diff for secrets, personal data and absolute paths before any commit.
3. **Do not commit unless the user asks.** If they do, write one clear message summarizing the batch, then run `git status --porcelain` again to confirm a clean working tree.

---

## Step 8: Final Batch Summary

```markdown
## Bulk Archive Complete

### Archived Changes (N)
- `change-1` -> `openspec/changes/archive/YYYY-MM-DD-change-1/`
- `change-2` -> `openspec/changes/archive/YYYY-MM-DD-change-2/`

### Spec Sync & Conflict Resolution
- M delta specs synced to main specifications under `openspec/specs/`
- Resolved conflicts:
  - `capability-a`: synced change-1, then change-2 (both implemented, chronological order)

### OpenWiki Sync
- Consolidated project knowledge and institutional memory written to `openwiki/`

### Skipped / Warnings (if any)
- `change-3`: skipped by user request (2 unticked tasks)
```

---

## Guardrails & Non-Negotiables
- **Always prompt for selection:** never guess which changes to archive.
- **Never archive on cancellation:** abort without touching any file.
- **Investigate the codebase for conflicts:** do not blindly overwrite specs; check whether the code exists.
- **Preserve configuration:** keep `.openspec.yaml` inside archived changes.
- **Single OpenWiki pass:** consolidate updates across all archived changes to avoid churn and broken cross-links.
- **Never restrict OpenWiki to code:** domain concepts, empirical findings and theses are first-class subjects.
