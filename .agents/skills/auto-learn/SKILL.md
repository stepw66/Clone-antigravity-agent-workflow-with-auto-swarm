---
name: auto-learn
description: "Post-task rule and skill capture workflow (replaces native /learn & /compound) triggered when fixing recurring errors or when the user provides new instructions to modify workflow rules — always proposes updates for /approve before editing."
---

# Skill: auto-learn

> **Purpose:** Turn recurring error fixes and user-provided rule modifications into durable, non-duplicated workflow improvements without relying on the user to type Antigravity's native `/learn` slash command.

## 1. When to Suggest or Trigger `auto-learn`
Proactively suggest `auto-learn` (via a clickable `ask_question` choice at task closure or immediately after a user correction) whenever:
1. **Recurring Error Fixed:** The current task resolved a bug, hook/test failure, or operational mistake that has happened before or could easily recur.
2. **User Rule Modification:** The user gave additional instructions, preferences, or guardrails that alter how agents should behave in future turns.
3. **Agent Self-Mistake:** An agent discovered its own error and needs a permanent preventive guard (`AGENTS.md` §9.2).

## 2. 4-Step Auto-Learn Procedure (Cheapest Effective Guard First)
1. **Classify the Lesson (Smallest Durable Target):**
   - **Automated Test or Linter Check *(Preferred for deterministic bugs)*:** Add a regression test in `{{TEST_DIR}}` / `.agents/scripts/test_*.py` or a deterministic check in `verify_workflow.py` / `workflow_hooks.py`.
   - **Rule (`AGENTS.md` or `.agents/rules/*.md`):** For universal invariants, hard constraints, or task-scoped governance that a linter cannot enforce (keep `AGENTS.md` $\le 24,000$ bytes; prefer task-based `.agents/rules/*.md` for detailed rules).
   - **Skill (`.agents/skills/<name>/SKILL.md`):** For repeatable multi-step procedures or domain-specific checklists (keep each `SKILL.md` $\le 300$ lines).
   - **Solution / Lesson Record (`artifacts/solutions/` or `artifacts/Lessons/`):** Only for rich troubleshooting context that does not belong in always-loaded rules.
2. **Check Existing Files First (Zero Redundancy):**
   - Search existing `AGENTS.md`, `.agents/rules/*.md`, and `.agents/skills/*/SKILL.md` before proposing anything.
   - **Update or consolidate an existing rule/skill** rather than creating duplicate files or repeating paragraphs across multiple files.
3. **Draft Proposal & Clickable `/approve` Gate:**
   - Never silently modify `AGENTS.md`, `.agents/rules/`, or `.agents/skills/`.
   - Present a concise **Auto-Learn Proposal**: target file(s), exact rule/skill change, why it prevents recurrence, and any Conflict/Redundancy check result.
   - Offer a clickable `ask_question` menu (`Approve & apply Auto-Learn update (Recommended)` / `Adjust wording` / `Skip for now`).
4. **Backup, Apply & Verify (Post-`/approve` Only):**
   - Run Pre-Action Backup (`workflow_ops.py backup`), apply the minimal approved edit, verify `verify_workflow.py` (`Exit 0`) and `AGENTS.md` byte cap (`<= 24,000` bytes), and record the update via `workflow_ops.py log-turn`.
