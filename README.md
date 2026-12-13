# Three Pillars

A lean agent-workflow template, derived from [Six Pillars](https://github.com/attilatrunk/six-pillars-at) (Apache-2.0, by [@akatzmann](https://github.com/akatzmann)) with Beads, Superpowers and git-commit removed.

| Pillar | Role | Where |
| :--- | :--- | :--- |
| **OpenSpec** | Spec lifecycle: explore -> propose -> apply -> verify -> archive. Task state in `tasks.md` checkboxes. | `openspec/`, [`.claude/skills/opsx-*`](.claude/skills/) |
| **Ponytail** | 7-step anti-bloat decision ladder | [`AGENTS.md`](AGENTS.md), global `ponytail` skill |
| **OpenWiki** | Project encyclopedia and institutional memory | `openwiki/`, [`.claude/skills/openwiki/`](.claude/skills/openwiki/SKILL.md) |

## Prerequisites

`git`, `openspec` CLI, `openwiki` CLI, Python 3 (for `wiki_scout.py`). The `opsx-*` and `openwiki` skills ship in `.claude/skills/`. The `ponytail` skill is not vendored: install it globally (`npx skills add dietrichgebert/ponytail --global`). `opsx-archive` can use the stock `openspec-sync-specs` skill if installed, and falls back to a manual merge otherwise.

## Quick start

```bash
[ -d .git ] || git init
[ -f openspec/config.yaml ] || openspec init --tools none --no-animation
```

Then drive each change through `opsx-explore` -> `opsx-propose` -> `opsx-apply` -> `opsx-verify` -> `opsx-archive` (or `opsx-bulk-archive` for several changes). Explore and propose never write application code.

## Layout

```text
AGENTS.md          # constitution + Ponytail ladder
LICENSE, NOTICE    # Apache-2.0 and attributions
openspec/          # config.yaml, specs/, changes/
openwiki/          # INSTRUCTIONS.md, index.md
.claude/skills/openwiki/   # skill + wiki_scout.py
```

Older Claude Code versions need a `CLAUDE.md` containing `@AGENTS.md`.

## License

Apache-2.0, see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) for upstream credits (Ponytail, OpenWiki, OpenSpec).
