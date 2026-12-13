---
type: "Architecture"
title: "Project Quickstart and Topic Router"
description: "Entry point to this repository's workflow: three pillars (OpenSpec, Ponytail, OpenWiki), where each lives, and where to add new knowledge."
tags:
  - "quickstart"
  - "workflow"
status: "stable"
verified:
  by: "claude"
  at: "2026-12-13T09:00:00Z"
sources:
  - resource: "AGENTS.md"
  - resource: "README.md"
---

# Quickstart

This repository runs on three pillars, defined in [AGENTS.md](../AGENTS.md):

| Pillar | What it does | Where it lives |
| :--- | :--- | :--- |
| OpenSpec | Spec lifecycle: explore, propose, apply, archive. Task state is the `tasks.md` checkboxes of each change. | `openspec/` |
| Ponytail | 7-step anti-bloat ladder applied to design and code. | `AGENTS.md`, section 1 |
| OpenWiki | Encyclopedia and institutional memory. | `openwiki/` |

## Rules worth knowing first

- Explore and propose never write application code, even when asked to proceed.
- Read this wiki before exploring or proposing, and update it when an OpenSpec change is archived.
- The wiki charter is in [INSTRUCTIONS.md](INSTRUCTIONS.md); the page format is defined by the `openwiki` skill.

## Adding knowledge

Create pages under the section that matches the topic, for example `architecture/`, `adr/`, `caveats/` or `runbooks/`, and link them from here.
