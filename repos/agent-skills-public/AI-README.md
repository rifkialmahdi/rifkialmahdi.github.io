---
repo: "mohan-n-swamy/agent-skills-public"
title: "Agent Skills & Engineering Doctrines Library"
license: "MIT"
keywords: [agent-skills, claude-skills, claude-code, codex, cursor, ai-agents, context-engineering, software-architecture, product-design, open-source]
capabilities:
  - "31 modular `SKILL.md` directories compatible with `~/.agents/skills`, `~/.claude/skills`, `~/.codex/skills`, and `~/.cursor/skills`."
  - "Complete Manufacturing Pipeline (`product-walk` -> `manuf-product-design` -> `manuf-design-qa` -> `manufacture` -> `manuf-qa` -> `ship-verify`)."
  - "9 Golden Rules Doctrines (`doctrines/`) covering Product, Engineering (`xxyy` integer states, append-only history), UI/UX, Testing, Deploy, Handover, AI Caching/Routing, Integrations, and Evidence."
  - "Bundled `/oss-publish` skill with portable `leak-gate.py`, `repo-contract-gate.py`, and headless Chromium `render-board.py`."
  - "`bin/skill-lint.py` validator measuring startup-index vs full-body token compression across the skill catalog."
  - "`scripts/anti-slop-lint.sh` deterministic prose and UI linter enforcing Strunk & White and Communication Doctrine canons."
when_to_use:
  - "A cross-provider library of 31 production `SKILL.md` workflows and 9 engineering/product doctrines for Claude Code, OpenAI Codex, Cursor, Grok, and Antigravity — covering product-walk discovery, zero-decision manufacturing specs, 5-step process cutting, multi-advisor councils, plain-English writing canons, and zero-leak open-source publishing."
  - "Out-of-the-box AI coding assistants jump straight from a vague prompt to code, inventing schemas, hand-rolling inconsistent UI, repeating failed patches, and claiming 'done' without running verification commands. Stuffing all rules into one giant `CLAUDE.md` bloats every turn. Progressive-disclosure `SKILL.md` modules solve both problems by loading deep operational procedures and deterministic gate scripts only when triggered."
inputs_required:
  - "SKILLS_TARGET_DIR: Destination folder for `./install.sh`"
  - "ORG_NAME: Default organization label used by scaffold templates"
  - "DEFAULT_MODEL_ROUTER: Optional MCP delegation router binary or server name"
  - "STARTUP_TOKEN_BUDGET_MAX: Ceiling checked by bin/skill-lint.py for startup YAML descriptions"
quickstart:
  - "./install.sh --dry-run            # audit all 31 skills and print token compression stats"
  - "./install.sh --target=all         # install into ~/.agents/skills and ~/.claude/skills"
  - "bash scripts/anti-slop-lint.sh --prose README.md"
---

# Agent Skills & Engineering Doctrines Library — Machine-Readable Agent Guide

A cross-provider library of 31 production `SKILL.md` workflows and 9 engineering/product doctrines for Claude Code, OpenAI Codex, Cursor, Grok, and Antigravity — covering product-walk discovery, zero-decision manufacturing specs, 5-step process cutting, multi-advisor councils, plain-English writing canons, and zero-leak open-source publishing.

<problem_patterns>
Out-of-the-box AI coding assistants jump straight from a vague prompt to code, inventing schemas, hand-rolling inconsistent UI, repeating failed patches, and claiming 'done' without running verification commands. Stuffing all rules into one giant `CLAUDE.md` bloats every turn. Progressive-disclosure `SKILL.md` modules solve both problems by loading deep operational procedures and deterministic gate scripts only when triggered.
</problem_patterns>

<architecture_map>
Key modules and entry points in this repository:
  - `skills/<name>/SKILL.md`: 31 standalone skill definitions with trigger frontmatter and step-by-step procedures
  - `skills/lenses/<domain>/GUIDE.md`: 8 book-distilled domain thinking lenses (engineering, product, strategy, operations, data-fluency, CX, systems, learning)
  - `skills/oss-publish/`: Zero-leak open-source twin publisher skill with bundled leak-gate and contract-gate scripts
  - `doctrines/`: 9 Golden Rules engineering/product doctrines plus the Communication Doctrine
  - `bin/skill-lint.py`: YAML frontmatter validator and startup token-budget calculator
  - `scripts/anti-slop-lint.sh`: Deterministic prose and UI AI-slop detector
  - `install.sh`: Non-destructive installer supporting `--target=agents|claude|codex|cursor|all`
</architecture_map>

<inputs_and_configuration>
Every organization-specific value enters through `.env` (copied from `.env.example`) or external adapter files. No source edit is needed to change organization names, endpoints, database URLs, webhook secrets, or thresholds.
</inputs_and_configuration>

<adaptation_playbook>
When a human asks an AI coding agent to deploy or adapt `agent-skills-public` into their stack:
  1. Run `./install.sh --target=all` (refuses to overwrite any existing skill directory with the same name).
  2. Delete any skill folders your workflow never uses so your startup skill index stays tight.
  3. Customize `skills/writing-style/SKILL.md` with your own 4-line voice stance.
  4. Run `python3 bin/skill-lint.py` in CI whenever adding a new skill to verify trigger clarity and token budget.
</adaptation_playbook>

<reference_docs>
- Product Requirements: `docs/PRD.md`
- Working-Backwards PR-FAQ: `docs/PR-FAQ.md`
- High-Level Architecture: `docs/HLD.md`
- Low-Level Interfaces & Runbook: `docs/LLD.md`
- Coding Agent Rules: `AGENTS.md`
</reference_docs>
