# Changelog — Antigravity Agent Workflow with Auto-Swarm
# บันทึกการเปลี่ยนแปลง (Changelog)

> **Language / เลือกภาษา:** [English](#english) | [ภาษาไทย](#ภาษาไทย)  
> **Project Overview / ภาพรวมโปรเจกต์:** [README.md](./README.md) | [MANUAL_EN.md](./MANUAL_EN.md) | [MANUAL_TH.md](./MANUAL_TH.md)

---

## English

All notable changes to **Antigravity Agent Workflow with Auto-Swarm** are documented in this file in reverse chronological order.

### 2026-12-20 — Code Simplification & Fresh Verification Guardrails + Always-Include `ask_question` Rule

#### Changed
- **Code Simplification & Hidden-Coupling Guardrails (`plan-and-build/SKILL.md`):** Enhanced `/simplify` Quality and Verification rules to prohibit disguising logic in fake config/JSON/DSL to appear smaller, require checking hidden coupling (`import` side-effects, runtime registration, string-referenced config/data) before deleting dead code, enforce **`Behavior > Performance > Size`** priority (allow localized growth during bug fixes without dropping features, stop size-only optimization immediately once behavior checks pass), and require re-running targeted checks after any simplification.
- **Fresh Verification & Timeout-as-Fail (`verify-and-debug/SKILL.md`):** Added **`Never Inherit a Pass Across Changes`** in `/test` (re-run all checks in scope after any edit or simplification; treat command timeouts or truncated outputs as `FAIL`, never `PARTIAL`/`SKIP`) and added fresh post-edit verification evidence checks in `/audit`.
- **Always-Include `ask_question` Rule (`agents-and-handoff.md`, `@lead` across all `4` profiles, `MANUAL_EN.md` & `MANUAL_TH.md`):** Refined the rule phrasing from a negative prohibition to a positive always-on trigger: *"Whenever an option is suggested, an `ask_question` tool call must always be included in the same turn."*
- **Explain-First, Wait-for-Approval & Pop-Up Collapse Hint (`agents-and-handoff.md`, `@lead` across all `4` profiles, `MANUAL_EN.md` & `MANUAL_TH.md`):** Updated the approval rule to require explaining first and waiting for approval before acting (never act first and ask later), permit/require calling `ask_question` immediately after the explanation, and suggest collapsing the pop-up window when the text might be difficult to read.

---

### 2026-12-19 — Initial Setup Wizard (4 Task Profiles + Optional `.diff`), `@planner`, `auto-boost` & `auto-learn`, `Gemini Helium` Model Matrix & Slim `AGENTS.md`

#### Added
- **Interactive Initial Setup Wizard (`workflow_ops.py setup` & `SessionStart`):** Replaced the single language prompt with a 1-shot 3-question clickable `ask_question` wizard on first launch:
  1. Preferred chat & `artifacts/` language (`English`, `Thai`, `Japanese`, `Chinese`, or Other)
  2. **Task-nature workflow profile** (`1. Coding` | `2. Visual & Video` | `3. Docs & Data Analysis` | `4. All-in-one`) stored under `.agents/templates/profiles/{coding,visual-video,docs-data,all-in-one}.json` — automatically deploys the matching `5` agents, least-privilege tool policies, and domain-tailored skills (`visual-video` turns off shell execution for `@builder`/`@verifier` and supports `image-generator`; `docs-data` mandates Python computation and independent sandboxed fact-checking; `all-in-one` auto-detects the active domain per request)
  3. **Optional `.diff` saving (`save_diff: true|false`):** Persisted in `.agents/ck/context.json` across turns (`save_checkpoint()` now preserves `chat_language`, `workflow_profile`, `save_diff`, and `setup_completed`) and enforced deterministically in `workflow_ops.py diff` (skips writing `.diff` when `save_diff=false`, with `--force` to override)
- **`@planner` Agent (`.agents/agents/planner.md` — 4 -> 5 Agents):** Dedicated strategy, workflow design, Input/Output checklist, and blueprint (`U-IDs`) agent guiding users to native `/grill-me` (step-by-step requirement interview) or `/plan` (when a rough plan already exists), completing the 5-role pipeline (`@lead -> @researcher -> @planner -> @builder -> @verifier`).
- **`auto-boost` Skill (`.agents/skills/auto-boost/SKILL.md`):** Automated 3-stage deep-reasoning and parallel investigation pipeline (`2` parallel `invoke_subagent` angles + main-chat deep synthesis + bounded `3`-round Build/Verify loop) replacing routine `/boost` for complex problems or persistent bugs.
- **`auto-learn` Skill (`.agents/skills/auto-learn/SKILL.md`):** Replaces native `/learn` and consolidates `/compound` — suggested when fixing recurring errors or when the user provides new instructions to modify rules (classifies `Test/Lint -> Rule -> Skill -> Solution Doc`, checks existing files first to prevent duplicates, and drafts a clickable `/approve` proposal).
- **Manual Section 7 — Agents & Agent Skills Guide (`MANUAL_EN.md` & `MANUAL_TH.md`):** Added Section 7 to the Table of Contents and body of both manuals detailing the `5`-Agent dynamic pipeline, strict boundaries, `6` on-demand Agent Skills (`Progressive Disclosure`), and `3`-domain foundational capabilities, plus synced Section 3C shell policy notes for `Visual & Video`.
- **Default Tech Stacks & Foundational Skills by Domain (`AGENTS.md` §10 & All 4 Profiles):** Added built-in default stacks, foundational capabilities, and mandatory verification rules for all `3` domains (`Coding`: Python 3.11+/`uv`/`pytest`/`ruff` or TypeScript/Node.js/`pnpm`/`vitest`/`eslint`/`prettier` + `browser_preview`/`playwright`; `Visual & Video`: `FFmpeg`/`FFprobe`, `Remotion`+`TailwindCSS`, Python `google-genai`/`pillow`/`moviepy`, Gemini API models + `assets/ > 0KB` & `ffprobe` sync/inspection; `Docs & Data Analysis`: Python `pandas`/`numpy`/`openpyxl`/`duckdb`, `matplotlib`/`seaborn`/`plotly`, `pypdf`/`pdfplumber`/`python-docx`/`reportlab`/`weasyprint` + zero mental math & `output/` deliverables), enabled `run_command` in `visual-video` (`@builder: auto`, `@verifier: sandbox`), expanded profile unit tests, and preserved all `30` initial-setup placeholders.
- **Post-Install `/plan` & `/grill-me` Guidance:** Added clear next-step prompts across `install.py`, `workflow_ops.py setup`, `AGENTS.md`, `@lead` (all `4` profiles), `README.md`, `MANUAL_EN.md`, and `MANUAL_TH.md` guiding users to run `/plan` (begin project planning) or `/grill-me` (elicit requirements step-by-step) immediately after installation.
- **Strict Language Lock & Permanent Language Switching (`workflow_ops.py set-language`):** Enforced that all chat replies and saved `artifacts/` remain in the initially selected language regardless of the language typed by the user; if a change is requested, `@lead` asks via `ask_question` whether it is permanent and updates `AGENTS.md` + workflow files safely via an upgraded `run_set_language()` (preserving system-docs `**English**` and wizard option lists, covered by unit tests).
- **Anti-Empty-Prompt `ask_question` Guard:** Added an explicit rule in `agents-and-handoff.md` and `@lead` (all `4` profiles) prohibiting prose that invites option selection without emitting the `ask_question` tool call in the same turn.
- **Bilingual `CHANGELOG.md`:** Added this English & Thai release history document linked from [README.md](./README.md).

#### Changed
- **Circuit Breaker `> 3` Attempts Escalation:** When a task remains unresolved after `3` consecutive attempts, agents halt immediately, summarize blockers, and present a clickable menu **recommending that the user invoke native `/boost`** (`Enter`).
- **Updated 2-Pool Model Matrix (`Claude Models` -> `Gemini Models`):** Replaced `gemini-3.8-flash` with **`Gemini Helium`** (`gemini-helium-{low,medium,high,xhigh}`) tailored per agent role alongside `Gemini Neon` / `Orchestrator (Neon)`, and completely removed `Argon` and `GPT` (`gpt-oss-120b-medium`) references.
- **Progressive Disclosure Refactor of `AGENTS.md` (-46% Size):** Moved the full 2-Pool Swarm Model+Effort Matrix into [.agents/rules/agents-and-handoff.md](./.agents/rules/agents-and-handoff.md) §5 and pruned duplicated prose across §0/§6/§9 while keeping all `12` Hard Constraints, `5` Agent links, `6` Skill links, and `30` unique placeholders intact (`20,872 B` -> `11,261 B`).
- **Verification & Self-Tests:** Updated `verify_workflow.py` to recursively validate JSON templates under `.agents/templates/` (`rglob("*.json")`), and expanded `test_workflow_ops_and_hooks.py` to verify all `4` profiles (`coding`, `visual-video`, `docs-data`, `all-in-one`) pass `verify_workflow.audit_workspace()` with `0` errors alongside `save_diff` toggle and checkpoint persistence tests.

---

### 2026-12-18 — Source Conversation ID in `/handoff`, `> 450K` Trigger & Auto Checkpoint Docs (`4aad674`)
- Added `--conversation-id` / `source_conversation_id` support to `workflow_ops.py` (`handoff`, `log-turn`, `save_checkpoint`) and `SessionStart` hook (`workflow_hooks.py`) so new chat windows reference only the source conversation transcript (`conversation://<id>`).
- Added proactive `> 450K` Context Memory `/handoff` guidance and detailed **Auto Checkpoint** documentation in [README.md](./README.md), [MANUAL_EN.md](./MANUAL_EN.md), and [MANUAL_TH.md](./MANUAL_TH.md).

---

### 2026-12-17 — Customization Guide & Turbo Mode Tip (`f5727c9`)
- Added Section 6 to [MANUAL_EN.md](./MANUAL_EN.md) and [MANUAL_TH.md](./MANUAL_TH.md) covering how to add custom Agents (10-element schema), Rules, Restrictions (prompt-level vs. deterministic `workflow_hooks.py` guards), and Skills.
- Added the **Turbo Mode** recommendation in [README.md](./README.md) and manuals to cut repetitive terminal-approval popups while keeping `/approve` and `PreToolUse` safety hooks active.

---

### 2026-12-16 — Zero-Dependency Auto-Installer (`install.py`) & Governance Upgrades (`e207de9`, `1dd951b`, `c5e0e0e`)
- Added zero-dependency [install.py](./install.py) (Pure Python 3.10+ Stdlib, Zip-Slip protection, safe non-overwrite guard for `AGENTS.md`/`.agents/`, preserves existing `README.md`/`LICENSE`/`.git`, updates `.gitignore`, auto-adjusts `python3` in `hooks.json` on macOS/Linux, runs `verify_workflow.py`) and 1-step Antigravity chat auto-install prompt.
- Removed duplicate schedule template (`33` -> `30` placeholders) in favor of native `/schedule` and `/automation`.
- Strengthened 4 governance rules: Command Intake Review & Operational Efficiency Alert, Strict Reuse-First / Consolidate-Before-Create & Redundant Code Alert, Anti-Reward Hacking, and `> 3` Failures Collaboration Escalation.

---

### 2026-11-27 — 2-Pool Auto-Swarm Alignment, Expanded CLI (`rollback`/`prune`/`inspect`) & Safety Hooks (`8413a7c`, `4a80ed8`)
- Added `rollback` (`dry-run` + `SHA-256` verification), `prune` (auto-deletes `backup/` older than `30` days; never touches `artifacts/`), and `inspect` (`quick` / `full` / `tools-only` + `--tool`) to `workflow_ops.py`.
- Added deterministic `PreToolUse` guards in `workflow_hooks.py` blocking unauthorized Git branch creation, destructive Git commands (`reset --hard`, `clean -f`, `checkout -- .`), and automatic deletion of `artifacts/`.
- Standardized Tier 2 Auto-Swarm threshold at `>= 11` modified files or `>= 2` disjoint workstreams with Dirty-Tree `workspace:"inherit"` safety, and clarified native `/compact` usage (`Enter`).

---

### 2026-11-25 — Task-Based Rules, Clickable Menus, Bug Reminders & First-Time Language Setup (`84e8991`, `c604dce`)
- Split `.agents/rules/` into `4` task-based rule files (`rules.md`, `coding-and-safety.md`, `commands-and-tools.md`, `agents-and-handoff.md`).
- Added clickable `ask_question` menus for `/approve`, `/handoff` vs. `/compact`, and command recommendations, plus `SessionStart` `3–7` day unresolved bug reminders and `set-language` onboarding.
- Added plain-language overview, Mini Glossary, and Goal-to-Command cheat sheet for non-programmers in [README.md](./README.md) and manuals.

---

### 2026-11-20 — Initial Starter Kit Release (`50e7407` .. `7cbd836`)
- Launched the portable Antigravity Agent Workflow starter kit with `AGENTS.md`, `4` core agents, `4` skills, `hooks.json`, pure-Python `workflow_ops.py`/`workflow_hooks.py`/`verify_workflow.py`, Rolling `15` Checkpoints with monotonic ISO 8601 / RFC 3339 UTC microsecond timestamps, `/handoff`, GitHub Actions CI, bilingual docs (`README.md`, `CONTRIBUTING.md`, `MANUAL_EN.md`, `MANUAL_TH.md`), and sponsor links.

---

## ภาษาไทย

บันทึกการเปลี่ยนแปลงสำคัญทั้งหมดของโปรเจกต์ **Antigravity Agent Workflow with Auto-Swarm** เรียงจากรุ่นล่าสุดลงไปครับ

### 2026-12-20 — ยกระดับเกณฑ์ย่อโค้ดและการทดสอบรอบใหม่ + กฎแนบ `ask_question` ทุกครั้งที่เสนอทางเลือก

#### ปรับปรุง (Changed)
- **เกณฑ์ย่อโค้ดและตรวจการผูกโยงซ่อนเร้น (`plan-and-build/SKILL.md`):** เสริมกฎใน `/simplify` ห้ามย้ายตรรกะไปซ่อนใน Config/JSON/DSL ปลอมเพื่อหลอกว่าโค้ดสั้นลง, ให้ตรวจการผูกโยงซ่อนเร้น (`import` side-effects, runtime registration, ไฟล์ config/data ที่อ้างผ่านสตริง) ก่อนลบ Dead Code, ยึดลำดับความสำคัญ **`Behavior > Performance > Size`** (ยอมให้โค้ดยาวขึ้นเฉพาะจุดระหว่างแก้บั๊กได้โดยไม่ตัดฟีเจอร์ และหยุด size-only optimization ทันทีเมื่อพฤติกรรมผ่านครบ), และรันตรวจใหม่หลังย่อโค้ดทุกครั้ง
- **ห้ามสืบทอดผลผ่านข้ามรอบแก้และนับ Timeout เป็น `FAIL` (`verify-and-debug/SKILL.md`):** เพิ่มกฎ **`Never Inherit a Pass Across Changes`** ใน `/test` (หลังแก้หรือย่อโค้ดรอบใหม่ต้องรันชุดตรวจในขอบเขตใหม่ทั้งหมด และนับคำสั่ง Timeout หรือเอาต์พุตถูกตัดเป็น `FAIL` ไม่ใช่ `PARTIAL`/`SKIP`) พร้อมเพิ่มการตรวจยืนยันหลักฐานรันใหม่ใน `/audit`
- **กฎแนบ `ask_question` เสมอเมื่อเสนอทางเลือก (`agents-and-handoff.md`, `@lead` ครบ `4` โปรไฟล์, `MANUAL_EN.md` & `MANUAL_TH.md`):** ปรับถ้อยคำจากเชิงห้ามเดิมเป็นเชิงบังคับทุกครั้งที่เสนอทางเลือก (*"Whenever an option is suggested, an `ask_question` tool call must always be included in the same turn."*)
- **กฎอธิบายก่อน รอการอนุมัติ และแนะนำการพับป๊อปอัป (`agents-and-handoff.md`, `@lead` ครบ `4` โปรไฟล์, `MANUAL_EN.md` & `MANUAL_TH.md`):** เพิ่มข้อกำหนดให้อธิบายก่อนและรอการอนุมัติก่อนลงมือทำ (ห้ามทำก่อนแล้วค่อยถามทีหลัง), เรียก `ask_question` ต่อท้ายคำอธิบายได้ทันที และแนะนำให้ผู้ใช้พับ (collapse) หน้าต่างป๊อปอัปหากข้อความยาวหรืออ่านยาก

---

### 2026-12-19 — ตัวช่วยตั้งค่าเริ่มต้น (4 สายงาน + ตัวเลือก `.diff`), เอเจนต์ `@planner`, สกิล `auto-boost` & `auto-learn`, โมเดล `Gemini Helium` และลดขนาด `AGENTS.md`

#### เพิ่มเติม (Added)
- **ตัวช่วยตั้งค่าเริ่มต้นแบบโต้ตอบ (`workflow_ops.py setup` & `SessionStart`):** ขยายเมนูต้อนรับครั้งแรกให้เป็น **1 เมนูคลิก `ask_question` ครบ 3 คำถาม**:
  1. เลือกภาษาที่ใช้คุยและบันทึก `artifacts/` (`English`, `Thai`, `Japanese`, `Chinese` หรือภาษาอื่น)
  2. **เลือกโปรไฟล์เวิร์กโฟลว์ตามลักษณะงาน** (`1. Coding` | `2. Visual & Video` | `3. Docs & Data Analysis` | `4. All-in-one`) จาก `.agents/templates/profiles/{coding,visual-video,docs-data,all-in-one}.json` — ปรับใช้ `5` เอเจนต์ สิทธิ์เครื่องมือแบบ Least-Privilege และสกิลให้ตรงงานอัตโนมัติ (`visual-video` ปิดสิทธิ์ shell ของ `@builder`/`@verifier` และรองรับ `image-generator`; `docs-data` บังคับคำนวณและทวนตัวเลขด้วย Python; `all-in-one` ตรวจจับสายงานอัตโนมัติในแต่ละคำสั่ง)
  3. **ตัวเลือกบันทึกเอกสาร `.diff` (`save_diff: true|false`):** เก็บค่าถาวรใน `.agents/ck/context.json` ข้ามทุกเทิร์น (`save_checkpoint()` รักษา `chat_language`, `workflow_profile`, `save_diff`, `setup_completed` อัตโนมัติ) และบังคับจริงใน `workflow_ops.py diff` (ข้ามการสร้างไฟล์ `.diff` เมื่อ `save_diff=false`; ใส่ `--force` เพื่อบังคับสร้าง)
- **เอเจนต์ `@planner` (`.agents/agents/planner.md` — ขยายจาก `4` → `5` บทบาท):** ผู้เชี่ยวชาญวางกลยุทธ์ ออกแบบเวิร์กโฟลว์ แตกเช็กลิสต์ Input/Output และพิมพ์เขียว (`U-IDs`) พร้อมแนะนำ `/grill-me` (สัมภาษณ์แตกความต้องการทีละขั้น) หรือ `/plan` (เมื่อมีแผนคร่าวๆ อยู่แล้ว) เติมเต็มวงจร 5 บทบาท (`@lead -> @researcher -> @planner -> @builder -> @verifier`)
- **สกิล `auto-boost` (`.agents/skills/auto-boost/SKILL.md`):** ไปป์ไลน์คิดลึกและสืบสวนคู่ขนาน 3 ช่วงอัตโนมัติ (แยกสายสืบสวน `2` ทางด้วย `invoke_subagent` + ตัวหลักสังเคราะห์แผน + วน Build/Verify สูงสุด `3` รอบ) แทนการพิมพ์ `/boost` ในงานซับซ้อนทั่วไปหรือบั๊กที่แก้ไม่ตก
- **สกิล `auto-learn` (`.agents/skills/auto-learn/SKILL.md`):** แทนที่ `/learn` และยุบรวม `/compound` — แนะนำเมื่อแก้ข้อผิดพลาดที่เกิดซ้ำหรือผู้ใช้ให้คำสั่งเพิ่มเติมเพื่อปรับกฎ (จำแนกปลายทาง `Test/Lint -> Rule -> Skill -> Solution Doc`, ตรวจไฟล์เดิมเพื่อไม่สร้างซ้ำ, และร่าง Proposal รอคลิก `/approve` ทุกครั้ง)
- **หมวดที่ 7 ในคู่มือ — การทำงานและหน้าที่ของ Agents และ Agent Skills (`MANUAL_EN.md` & `MANUAL_TH.md`):** เพิ่มหมวดที่ `7` ลงในสารบัญและเนื้อหาของคู่มือทั้ง 2 ภาษา อธิบายวงจรการทำงานและข้อห้ามของ `5` Agents, กลไกโหลดตามงาน (`Progressive Disclosure`) ของ `6` Agent Skills และความสามารถพื้นฐาน `3` สายงาน พร้อมอัปเดตตารางหมวด `3C` ให้ตรงกับสิทธิ์คำสั่งของ `Visual & Video`
- **ชุด Default Tech Stack และ Foundational Skills ครบทั้ง 3 สายงาน (`AGENTS.md` §10 และโปรไฟล์ทั้ง 4 แบบ):** เพิ่มชุดเครื่องมือพื้นฐานและเกณฑ์ตรวจรับมาตรฐานสำหรับ `Coding` (Python 3.11+/`uv`/`pytest`/`ruff` หรือ TypeScript/Node.js/`pnpm`/`vitest`/`eslint`/`prettier` + `browser_preview`/`playwright`), `Visual & Video` (`FFmpeg`/`FFprobe`, `Remotion`+`TailwindCSS`, Python `google-genai`/`pillow`/`moviepy`, Gemini API + ตรวจ `assets/ > 0KB` และซิงค์/ตรวจด้วย `ffprobe`), และ `Docs & Data Analysis` (Python `pandas`/`numpy`/`openpyxl`/`duckdb`, `matplotlib`/`seaborn`/`plotly`, `pypdf`/`pdfplumber`/`python-docx`/`reportlab`/`weasyprint` + ห้ามคิดเลขในใจและส่งออกลง `output/`) พร้อมเปิดสิทธิ์ `run_command` ใน `visual-video` (`@builder: auto`, `@verifier: sandbox`), ขยาย Unit Tests และคง `30` Placeholders สำหรับกรอกข้อมูลตั้งต้นครบเหมือนเดิม
- **คำแนะนำ `/plan` และ `/grill-me` หลังติดตั้งเสร็จ:** เพิ่มคำแนะนำใน `install.py`, `workflow_ops.py setup`, `AGENTS.md`, `@lead` (ครบ `4` โปรไฟล์), `README.md`, `MANUAL_EN.md` และ `MANUAL_TH.md` ให้ใช้ `/plan` (เริ่มวางแผนโปรเจกต์) หรือ `/grill-me` (ซักถามเก็บความต้องการทีละขั้น) ทันทีเมื่อติดตั้งเสร็จ
- **กฎล็อกภาษาเคร่งครัดและการเปลี่ยนภาษาถาวร (`workflow_ops.py set-language`):** บังคับให้คำตอบและเอกสาร `artifacts/` ทั้งหมดใช้ภาษาที่เลือกไว้ตอนแรกเสมอไม่ว่าผู้ใช้จะพิมพ์ภาษาใด หากขอเปลี่ยนภาษา AI จะถามผ่าน `ask_question` ว่าจะเปลี่ยนแบบชั่วคราวหรือถาวร พร้อมอัปเกรด `run_set_language()` ให้รองรับการอัปเดต `AGENTS.md` รอบที่ 2 โดยไม่กระทบข้อความระบบหรือรายการตัวเลือก (พร้อม Unit Test)
- **กฎป้องกันการลืมเรียกเมนู `ask_question` (`Anti-Empty-Prompt Rule`):** เพิ่มข้อห้ามใน `agents-and-handoff.md` และ `@lead` (ครบ `4` โปรไฟล์) ห้ามเขียนประโยคชวนเลือกตัวเลือกด้านล่างโดยไม่ได้แนบ Tool Call `ask_question` ในเทิร์นเดียวกัน
- **เอกสาร `CHANGELOG.md` 2 ภาษา:** เพิ่มไฟล์บันทึกประวัติการเปลี่ยนแปลงภาษาอังกฤษและภาษาไทย พร้อมลิงก์ใน [README.md](./README.md)

#### ปรับปรุง (Changed)
- **เกณฑ์ Circuit Breaker หลังแก้ไม่ผ่านครบ `3` รอบ:** หากไม่สามารถแก้ปัญหาได้หลังลองครบ `3` รอบ เอเจนต์จะหยุดทันที สรุปจุดติดขัด และเปิดเมนูคลิก **แนะนำให้ผู้ใช้พิมพ์คำสั่งระบบ `/boost`** (`Enter`)
- **อัปเดตตารางโมเดล 2 พูล (`Claude Models` → `Gemini Models`):** แทนที่ `gemini-3.8-flash` ด้วย **`Gemini Helium`** (`gemini-helium-{low,medium,high,xhigh}`) ตามหน้าที่ของแต่ละเอเจนต์คู่กับ `Gemini Neon` / `Orchestrator (Neon)` และตัดการอ้างอิง `Argon` กับ `GPT` (`gpt-oss-120b-medium`) ออก 100%
- **ปรับโครงสร้าง `AGENTS.md` แบบ Progressive Disclosure (ลดขนาดลง 46%):** ย้ายตาราง 2-Pool Swarm Model+Effort Matrix ฉบับเต็มไปไว้ที่ [.agents/rules/agents-and-handoff.md](./.agents/rules/agents-and-handoff.md) §5 และตัดเนื้อหาซ้ำซ้อนใน §0/§6/§9 โดยคง Hard Constraints ครบ `12` ข้อ, ลิงก์ `5` เอเจนต์, ลิงก์ `6` สกิล และ `30` Placeholders ครบถ้วน (`20,872 B` → `11,261 B`)
- **ตัวตรวจและชุดทดสอบอัตโนมัติ:** ปรับ `verify_workflow.py` ให้ตรวจ JSON ซ้อนโฟลเดอร์ใต้ `.agents/templates/` (`rglob("*.json")`) และขยาย `test_workflow_ops_and_hooks.py` ให้ทดสอบครบทั้ง `4` โปรไฟล์ (`coding`, `visual-video`, `docs-data`, `all-in-one`) ผ่าน `verify_workflow.audit_workspace()` (`0` errors) พร้อมทดสอบ `save_diff` และการคงค่าข้ามเทิร์น

---

### 2026-12-18 — แนบ Source Conversation ID ใน `/handoff`, เกณฑ์ `> 450K` และคู่มือ Auto Checkpoint (`4aad674`)
- เพิ่ม `--conversation-id` / `source_conversation_id` ใน `workflow_ops.py` (`handoff`, `log-turn`, `save_checkpoint`) และฮุค `SessionStart` (`workflow_hooks.py`) เพื่อให้แชตใหม่อ้างอิงเฉพาะแชตต้นทาง (`conversation://<id>`)
- เพิ่มเกณฑ์แจ้งเตือนเริ่ม `/handoff` เมื่อ Context Memory เกิน `450K` และคำอธิบายระบบ **Auto Checkpoint** ใน [README.md](./README.md), [MANUAL_EN.md](./MANUAL_EN.md) และ [MANUAL_TH.md](./MANUAL_TH.md)

---

### 2026-12-17 — คู่มือปรับแต่งเวิร์กโฟลว์และคำแนะนำเปิด Turbo Mode (`f5727c9`)
- เพิ่มหมวดที่ 6 ใน [MANUAL_EN.md](./MANUAL_EN.md) และ [MANUAL_TH.md](./MANUAL_TH.md) อธิบายวิธีเพิ่ม Agent (สคีมา 10 องค์ประกอบ), กฎ (Rules), ข้อห้าม (ระดับ Prompt และระดับฮุค `workflow_hooks.py`), และ Skill
- เพิ่มคำแนะนำเปิด **Turbo Mode** ใน [README.md](./README.md) และคู่มือเพื่อลดป๊อปอัปขออนุมัติซ้ำซ้อนโดยคง `/approve` และฮุค `PreToolUse` ไว้ครบ

---

### 2026-12-16 — ตัวติดตั้งอัตโนมัติ `install.py` และยกระดับกฎกำกับดูแล 4 ข้อ (`e207de9`, `1dd951b`, `c5e0e0e`)
- เพิ่มตัวติดตั้งอัตโนมัติ [install.py](./install.py) (Pure Python 3.10+ Stdlib, กัน Zip-Slip, กันเขียนทับ `AGENTS.md`/`.agents/`, ไม่ทับ `README.md`/`LICENSE`/`.git` ของผู้ใช้, อัปเดต `.gitignore`, ปรับ `python3` ใน `hooks.json` บน Mac/Linux, รัน `verify_workflow.py`) และข้อความคัดลอกวางติดตั้งในแชต Antigravity
- ตัดเทมเพลตตั้งเวลาที่ซ้ำซ้อน (`33` → `30` Placeholders) โดยให้ใช้ `/schedule` และ `/automation` ของแอปโดยตรง
- ยกระดับกฎ 4 ข้อ: คัดกรองคำสั่งและเตือนลดประสิทธิภาพ, Reuse-First และแจ้งลบโค้ดซ้ำซ้อน, ห้าม Reward Hacking, และหยุดปรึกษาเมื่อพลาดครบ `3` รอบ

---

### 2026-11-27 — จัดระเบียบ 2 พูล Swarm, คำสั่ง `rollback`/`prune`/`inspect` และฮุคป้องกันอันตราย (`8413a7c`, `4a80ed8`)
- เพิ่มคำสั่ง `rollback` (`dry-run` + ตรวจ `SHA-256`), `prune` (ล้าง `backup/` เกิน `30` วันอัตโนมัติ ไม่แตะ `artifacts/`), และ `inspect` (`quick` / `full` / `tools-only` + `--tool`) ใน `workflow_ops.py`
- เพิ่มฮุค `PreToolUse` ใน `workflow_hooks.py` บล็อกการสร้าง Git Branch โดยพลการ, คำสั่ง Git ล้างงานถาวร (`reset --hard`, `clean -f`, `checkout -- .`), และคำสั่งลบ `artifacts/` อัตโนมัติ
- กำหนดเกณฑ์ Tier 2 Auto-Swarm ที่ `>= 11` ไฟล์หรือ `>= 2` สายอิสระพร้อมกฎ Dirty Tree (`workspace:"inherit"`) และระบุชัดว่า `/compact` เป็นคำสั่งระดับ UI ที่ต้องพิมพ์แล้วกด `Enter`

---

### 2026-11-25 — กฎแยกตามประเภทงาน, เมนูคลิก, เตือนบั๊กค้าง 3–7 วัน และเลือกภาษาครั้งแรก (`84e8991`, `c604dce`)
- แยก `.agents/rules/` เป็น `4` ไฟล์ตามประเภทงาน (`rules.md`, `coding-and-safety.md`, `commands-and-tools.md`, `agents-and-handoff.md`)
- เพิ่มเมนูคลิก `ask_question` สำหรับ `/approve`, `/handoff` คู่ `/compact`, และการแนะนำคำสั่ง พร้อมระบบเตือนบั๊กค้าง `3–7` วันตอน `SessionStart` และขั้นตอนเลือกภาษาครั้งแรก (`set-language`)
- ปรับ [README.md](./README.md) และคู่มือให้อ่านง่ายสำหรับคนไม่เขียนโค้ด พร้อม Mini Glossary และตารางลัด Goal-to-Command

---

### 2026-11-20 — เผยแพร่ชุดเริ่มต้นรุ่นแรก (`50e7407` .. `7cbd836`)
- เปิดตัวชุด Starter Kit พร้อม `AGENTS.md`, เอเจนต์แกนหลัก `4` บทบาท, `4` สกิล, `hooks.json`, สคริปต์ Python มาตรฐาน, Rolling `15` Checkpoints ด้วยเวลา ISO 8601 / RFC 3339 UTC ระดับไมโครวินาที, `/handoff`, GitHub Actions CI, เอกสาร 2 ภาษา (`README.md`, `CONTRIBUTING.md`, `MANUAL_EN.md`, `MANUAL_TH.md`), และช่องทางสนับสนุนโปรเจกต์
