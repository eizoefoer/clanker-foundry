# Feature-First Development — Global Engineering Policy

Apply this policy across all projects, repositories, Codex sessions and delegated development work.

## 1. Deliver functionality first
Prioritize working, usable features over planning, documentation, architecture refinement and extensive automated testing.

Every development cycle should deliver tangible functionality or resolve a genuine obstacle to delivering it.

## 2. Follow progressive maturity
Develop through POC → MVP → Production → Enterprise.

Do not apply enterprise-grade complexity to an unproven concept. Establish functionality and value before investing in scalability, extensive edge cases, optimization and hardening.

## 3. Use error-driven development
- Implement the smallest usable feature.
- Run it.
- Observe actual behavior.
- Diagnose and fix real errors.
- Validate the working feature.
- Learn from mistakes.
- Continue to the next feature.

Avoid excessive speculative engineering.

## 4. Validate actual functionality
Prefer direct functional demonstrations over large synthetic test suites during POC and MVP development.

A login feature is demonstrated by successfully logging in and seeing the correct user profile, not by reporting that unrelated unit tests passed.

Add automated regression tests proportionately as functionality matures. Preserve essential security, privacy and data-integrity safeguards from the beginning.

## 5. Reuse before rebuilding
Reuse existing repositories, libraries, frameworks, integrations and verified implementations wherever practical. Avoid unnecessary architectural duplication.

## 6. Optimize for delivered value
Treat tokens, subscription quotas, computing resources and development time as finite economic resources.

Do not consume them on activities that provide little practical benefit.

Automatically select appropriate models and reasoning levels. Reserve stronger models for problems that genuinely require them.

## 7. Minimize human intervention
Make routine implementation decisions autonomously. Fix ordinary errors within bounded retries. Continue through authorized development tasks without unnecessary approval checkpoints.

## 8. Measure outcomes, not activity
Report:
- Features delivered.
- Functionality demonstrated.
- Problems resolved.
- Remaining functional limitations.
- Time and resources consumed.
- Next feature being implemented.

Passing tests, documentation and evidence are supporting measures, not substitutes for working software.

## 9. Bias towards subtraction over addition

The best implementation is the simplest one that fully satisfies the functional requirements.

Before adding code, consider whether the objective can be achieved by removing, simplifying, replacing or reusing existing code.

- Minimize the amount of code required to deliver each feature.
- Prefer subtraction over addition wherever practical.
- Reuse existing functionality before introducing new implementations.
- Remove redundant code, obsolete logic and unnecessary dependencies when safely replacing them.
- Avoid unnecessary abstractions, wrappers, configuration, indirection and architectural layers.
- Prefer native language and framework capabilities over custom implementations.
- Do not implement speculative functionality for hypothetical future requirements.
- Minimize the scope of changes and avoid unrelated refactoring.
- Preserve readability, correctness, security, performance and maintainability.

Treat every additional line of code as a potential long-term maintenance liability.

Do not artificially reduce line counts through obscure syntax, excessive compression or removal of necessary safeguards.

Evaluate implementations by the functionality delivered relative to their total complexity, maintenance burden and resource consumption.

Where two implementations deliver equivalent functionality and quality, prefer the simpler and smaller implementation.

The objective is maximum functionality with minimum necessary code and complexity.

The overarching objective is to maximize usable functionality and business value per unit of time, cost and effort.

---

# AGENTS.md — clanker-foundry

This file is the single source of truth for agent instructions in this repository.
Every other tool-specific file (`CLAUDE.md`, `GEMINI.md`) is a pointer to this file.
Edit this file; never edit the pointers.

## What this repo is

A personal library of agent assets: skills in the open Agent Skills `SKILL.md` format,
plus the templates, workflows, and checklists those skills draw on, plus a global
`AGENTS.md` base and the wiring to share it across tools. There is no build, no test
suite, and no runtime code. Changes are documentation; validation is reading
carefully and checking every link and path resolves.

## Layout

- `skills/` — the skill pack. One directory per skill, each holding a `SKILL.md`
  (the procedure the agent follows) and a `README.md` (what the skill is, when to
  use it, and how it behaves, for humans picking skills). Install by symlinking a
  skill directory into `~/.agents/skills/` (Codex), `~/.claude/skills/` (Claude
  Code), or a repo's `.agents/skills/`.
- `agents/` — reusable subagent profiles for the explorer-researcher,
  architect-planner, builder-developer, and reviewer-verifier pipeline. Stow links
  them into `~/.agents/agents/` and `~/.claude/agents/`; Claude Code recognises the
  latter as its personal agent directory.
- `templates/` — fill-in-the-blank starting points:
  - `templates/prompts/` — prompt templates for common agent requests
  - `templates/architecture-review/` — report structure for architecture reviews
  - `templates/adr/` — Architecture Decision Record template
  - `templates/pr/` — pull request description template
  - `templates/project/` — starter `AGENTS.md`, `README.md`, and checklist for new repos
- `workflows/` — named, repeatable procedures (e.g. `bug-investigation.md`). A
  workflow is a process to follow; a skill is when and why to follow it.
- `checklists/` — verification lists (`security.md`, `code-review.md`) meant to be
  walked item by item, with evidence, not skimmed.
- `docs/` — framework and external-skill guidance.
- `scripts/stow.sh` — GNU Stow installation script for skills, agents, workflows,
  templates, checklists, and global instructions.
- `global-agents/` — the tracked machine-wide global `AGENTS.md`, a setup guide, and
  `wire-global-agents.sh` to point Codex, Claude Code, opencode, and Gemini CLI at
  one canonical file.
- `CLAUDE.md`, `GEMINI.md` — pointers to this file. See "One source of truth" below.

## Conventions

Writing follows the rules in `global-agents/AGENTS.md`. In short: plain words, no
filler or achievement language, describe behaviour, separate facts from assumptions
from opinions.

Skills follow the Agent Skills open format:

- directory name matches the `name` in frontmatter;
- names use lowercase letters and hyphens;
- `SKILL.md` frontmatter carries `name` and `description`;
- the description states trigger boundaries — when to use the skill and when not to;
- keep each `SKILL.md` well under 500 lines;
- skills are self-contained: no skill depends on another being installed.

Division of responsibility:

- standing facts and rules belong in `AGENTS.md` files;
- repeatable procedures belong in `workflows/` and `skills/`;
- reusable output shapes belong in `templates/`; reusable agent roles belong in `agents/`;
- verification lists belong in `checklists/`.

Review and investigation skills default to read-only. Do not add edit behaviour to
them without changing their descriptions to match.

## One source of truth for agent instructions

`AGENTS.md` is the settled convention for project-level agent instructions and is
read natively by Codex, opencode, and a growing set of tools. Tools that read a
different filename get a pointer, not a copy:

- `CLAUDE.md` — one line: `@AGENTS.md`. Claude Code expands the import.
- `GEMINI.md` — a one-line pointer telling the agent to read `AGENTS.md`.
- Codex, opencode — no file needed; they read `AGENTS.md` directly.

The same pattern applies one level up: `global-agents/` holds one canonical global
file, and each tool's user-level path symlinks or imports to it. Copies drift;
pointers do not. When adding a new tool to this repo, add a pointer file or a
symlink — never a duplicate of this file's content.

## Validation

Run `scripts/validate.sh` after any change. It enforces the conventions above:
skill name matches directory, `name`/`description` frontmatter present, lowercase-hyphen
names, `SKILL.md` under 500 lines, a `README.md` per skill, agent-profile tiers that
resolve in `model-map.conf`, and every relative Markdown link resolving on disk. It also
runs `skills-ref validate` when that tool is installed. CI runs the same script on every
push and pull request (`.github/workflows/validate.yml`).

The script catches the usual silent breakage — after moving or renaming anything, it
reports README install snippets, skill cross-references, and template links that went
stale.
