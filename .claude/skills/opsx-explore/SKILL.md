---
name: opsx-explore
description: >-
  Project explore workflow: a read-only thinking partner for investigating problems,
  consulting OpenWiki (project encyclopedia, domain knowledge, architecture, ADRs, caveats),
  mapping the codebase, and evaluating options through the Ponytail Decision Ladder before
  creating a proposal. Use in this repository when the user invokes /opsx-explore or opsx-explore,
  or wants to think through an idea or problem before proposing a change. Prefer this over the
  generic openspec-explore here.
license: Apache-2.0
compatibility: Requires the openspec CLI. Reads openwiki/ and AGENTS.md.
author: akatzmann (https://github.com/akatzmann)
attribution: >-
  Adapted from the Six-Pillar opsx-explore skill by akatzmann (Apache-2.0), with Beads removed. Inspired by OpenSpec (MIT).
version: "1.1.0"
---
# OpenSpec Explore (`opsx-explore`)

> **Three-Pillar Agentic Engineering Suite** (derived from the Six-Pillar suite)  
> Adapted from the work of [@akatzmann](https://github.com/akatzmann) | Licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)  
> *Derived from OpenSpec (MIT) with Ponytail decision gates.*

Enter **explore mode**: a read-only thinking partner that grounds discussions in **OpenWiki**, **OpenSpec**, and the **existing codebase**, while filtering ideas through the **Ponytail Decision Ladder**.

> **CRITICAL GUARDRAIL (The Agreement-Trap Invariant):** Explore mode is strictly for thinking, reading, and visualizing, never for writing application code. Even when the user indicates agreement (*"Agreed"*, *"Sounds good"*, *"Proceed"*, *"Go ahead"*, or asks to build it), you MUST NOT write or modify application code. Stop and ask: *"Now that we agree on the approach, shall we run `/opsx-propose` to formalize the OpenSpec change before implementing?"* You may create or update OpenSpec artifacts only when the user explicitly asks to capture an insight, and you must name the files and wait for a yes first.

---

## Step 1: Ground Context in OpenWiki and OpenSpec

Before theorizing, ground yourself in the repository's institutional memory and active state:

1. **Read OpenWiki (`openwiki/`) first.**
   - Check that `openwiki/` exists; use the `openwiki` skill (Mode A).
   - Read relevant pages in full: `quickstart.md` / `index.md`, domain and research knowledge, concepts, architecture overviews, **ADRs** (`openwiki/adr/`), and **known caveats** (`openwiki/caveats/`).
2. **Check active OpenSpec changes and specs:**
   ```bash
   openspec list --json
   openspec list --specs
   ```
   `openspec list --json` also tells you whether the project is set up. If `root` is `null`, there is no `openspec/` directory: do not create one as a side effect. Ask whether to run `openspec init`, or continue without OpenSpec.
   If the user is exploring an existing change, run `openspec status --change "<name>" --json` and read its `proposal.md`, `design.md`, `specs/`, and `tasks.md`. To inspect a capability, run `openspec show "<spec-id>" --type spec` and read the full spec before deciding what is already covered.
3. **Read `openspec/config.yaml`** (`context` and `rules`) as constraints. Do not copy them into the conversation or into artifacts.

---

## Step 2: Apply the Ponytail Decision Ladder to Every Idea

When investigating a problem or comparing options, explicitly evaluate candidates against Rungs 1-5 of the **Ponytail Decision Ladder** (from `AGENTS.md`) before recommending any new code or architecture:

1. **Rung 1 (YAGNI):** Does this feature, service, or abstraction need to exist at all?
2. **Rung 2 (Existing Codebase):** Search the codebase thoroughly. Does an existing module, helper, or pattern already solve 80-100% of this?
3. **Rung 3 (Standard Library):** Can the language's standard library handle it directly?
4. **Rung 4 (Native Platform):** Does the runtime, OS, database, or browser provide this natively?
5. **Rung 5 (Installed Dependencies):** Does an already-installed package in the manifest cover this without adding new dependencies?

---

## Step 3: Explore, Visualize, and Challenge Assumptions

- **Curious, not prescriptive:** Surface trade-offs and open threads rather than forcing a rigid questionnaire. Ask one focused question at a time, and say which decision it unlocks.
- **Verify before asking:** Do not ask the user for facts you can read from the code, specs, or OpenWiki.
- **Visualize liberally:** Use plain-ASCII diagrams (borders `+ - |`, arrows `--> v ^`), state machines, data-flow sketches, and comparison tables. Unicode box glyphs drift across terminals.
- **Highlight OpenWiki knowledge, caveats and ADR constraints:** Call out explicitly when an idea aligns with or contradicts existing domain knowledge, an ADR, or a documented caveat in `openwiki/`.
- **Keep a conversational record:** Track decisions in the conversation, not in files. Separate confirmed decisions from proposed defaults and open questions. Silence is not acceptance.

---

## Step 4: Capturing Insights (Only When Asked)

If a change already exists and a decision is made, offer (do not auto-capture):

| Insight | Capture in |
| :--- | :--- |
| New or changed requirement | `specs/<capability>/spec.md` |
| Design decision | `design.md` |
| Scope change | `proposal.md` |
| New work identified | `tasks.md` |

Name the file, ask a direct yes/no question, and wait for the answer in a separate message. Answering design questions is never consent to write. Never create a change directory by hand; if the user asks to start a change, use `openspec new change "<name>"`. Never change `openspec/config.yaml`, schemas, or templates from explore mode.

---

## Step 5: Transitioning Out of Explore Mode

When the problem and approach crystallize, summarize:
- **The Problem:** crystallized understanding grounded in the repository and domain context.
- **The Minimal Approach (Ponytail-vetted):** which rung of the ladder resolves the problem with minimum complexity.
- **OpenWiki Impact:** which pages, ADRs, caveats, or architecture pages will need adding or updating.
- **Open Questions:** anything still unresolved.
- **Next Step:** offer to run **`opsx-propose`** to scaffold the OpenSpec change. Under no circumstances begin implementing in explore mode.

Ending without a proposal is fine: sometimes the clarity is the whole value.
