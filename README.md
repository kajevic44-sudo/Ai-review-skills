# Ai-review-skills
Ai review skills

phased-code-review — multi-phase automated code review system
This repository contains a Claude Code skill designed for deep, structured analysis of large or multi‑component codebases. It performs technical, logical, security, concurrency, and cross‑module bug detection using a phased workflow that stores progress on disk, allowing any review session to be paused and resumed without losing state.

What this repository includes
File	Description
REVIEW_PLAYBOOK.md	Detailed description of the multi‑phase review workflow, JSON schemas, prompts, and operational notes.
SKILL.md	Entry point used by Claude Code when the skill is activated.


Overview of the review workflow
The review process is built around the principle that disk is the persistent source of truth, while in‑session context is disposable. The orchestrator coordinates review agents, collects structured JSON outputs, and writes all artifacts to disk so the process can continue seamlessly across sessions.

Phases
Inventory — enumerate all source files and collect basic metadata.

Clustering — group files into manageable subsystems plus an integration cluster for cross‑file contract checks.

Baseline — maintain a minimal index of previously known issues to avoid duplicates.

Distributed review — run one agent per cluster, producing structured JSON findings.

Verification — re‑validate each candidate issue directly against the code to eliminate false positives.

Consolidation — merge duplicates, sort by severity, and assign stable IDs.

Drafting — generate human‑readable write‑ups for each confirmed issue.

Documentation — insert findings into project documentation with safety checks.

Packaging — optional generation of PDFs or archives.

Handoff — store session notes so future passes can continue without re‑starting.

The playbook also includes guidance for scaling to very large projects and a protocol for resuming after interruptions.

Installation
Place the skill folder (containing SKILL.md and REVIEW_PLAYBOOK.md) into one of the following locations:

User‑level:  
~/.claude/skills/phased-code-review/

Project‑level:  
<project>/.claude/skills/phased-code-review/

Claude Code automatically detects the skill on the next session.

Usage (CLI)
Open a terminal in the target project:

Code
cd path/to/project
claude
Activate the skill:

Code
/phased-code-review
or simply describe the task in natural language, e.g.:

“Review this codebase in phases.”

“Audit the services subsystem.”

“Continue the previous review.”

If a session ends due to token limits, start a new one and say “continue the review”.

Usage (Desktop)
Open the project folder in Claude Code Desktop.
Use /phased-code-review or describe the task naturally.
Progress is stored on disk, so long reviews can be resumed at any time.

Notes
All artifacts are written to a scratch directory and a review/ folder.

The source code is never modified.

Only verified, non‑duplicate issues are included in the final report, each with exact file and line references.
