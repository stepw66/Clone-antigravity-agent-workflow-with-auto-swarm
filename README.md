# Antigravity Agent Workflow with Auto-Swarm

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F6V72AZBUH)

> **Language / เลือกภาษา:** [English](#english) | [ภาษาไทย](#ภาษาไทย) | [Sponsor / สนับสนุนโปรเจกต์](#support-this-project)  
> **Complete Manuals / คู่มือฉบับสมบูรณ์:** [MANUAL_EN.md](./MANUAL_EN.md) (English) | [MANUAL_TH.md](./MANUAL_TH.md) (ภาษาไทย)

---

## English

### What Is This? (In Plain English)

Think of this kit as an **instruction manual, team structure, and safety net** for your AI assistant in **Antigravity**.  
Even if you are **not a programmer**, you can drop these files into any project folder so your AI assistant works in an organized, safe, and easy-to-follow way instead of making sudden, risky changes.

### What It Does for You

- **Pick Your Language on Day 1 (No Editing Needed):** The first time you open a chat, the assistant automatically shows a clickable menu to choose your preferred language (English, Thai, Japanese, Chinese, or any language). It keeps internal rules in English behind the scenes to save AI memory, while talking to you in plain, everyday words.
- **Click Instead of Typing Commands:** You get clickable menus (`ask_question`) when choosing your language, approving a plan (`/approve`), switching or compacting a long chat (`/handoff` vs. `/compact`), and choosing from recommended next commands.
- **Always Plans, Reviews Commands, Backs Up, Protects & Rolls Back Safely:** On receiving any command, the assistant suggests better approaches if available and alerts you if a request would cause redundancy, conflicts, or lower efficiency. Before touching important files, it explains the plan in simple terms, asks for your click-to-approve, and saves a **Backup copy** first (kept up to **30 days** automatically). Built-in safety hooks also block accidental Git branch creation, destructive Git resets, and automatic deletion of your `artifacts/` reference notes, while `rollback`, `prune`, and `inspect` commands let you preview and recover cleanly.
- **Strict Reuse-First, Anti-Reward Hacking & >3 Failures Escalation:** The assistant will not add new code or functions unless strictly necessary (adapting or consolidating existing code instead, and notifying you to recommend removing any redundant code detected). It is strictly prohibited from bypassing issues or removing failing tests/conditions to fake completion ("reward hacking"), and stops to collaborate with you if a task fails `3` consecutive times.
- **A Small, Organized 4-Role AI Team:**
  - `@lead` — **Project Manager:** listens to you, makes plans, asks for approval, and summarizes results.
  - `@builder` — **Maker:** makes the exact edits you approved after saving a backup.
  - `@verifier` — **Quality Checker (Read-Only):** runs real tests and checks the changes without editing your files.
  - `@researcher` — **Helper (Read-Only):** searches files and documentation quickly at low cost.
- **Smart 3-Tier Scaling, Auto Checkpoint & `> 450K` Handoff with Conversation ID:** Simple fixes happen in one step (`Tier 0`), normal `1–10` file tasks use one helper (`Tier 1`), and big `>= 11` file or multi-stream tasks automatically split across a team (`Tier 2` Auto-Swarm using **2 Pools**: `Claude and GPT Models` to `0%` first → `Gemini Models` fallback) while protecting unsaved local changes. **Auto Checkpoint** saves a Rolling `15` progress snapshot after every turn (`.agents/ck/context.json` + `CONTEXT.md`) for instant $O(1)$ recovery in new chats, and when **Context Memory exceeds `450K`** (or `10–12` turns), a clickable menu prompts **`/handoff`** (including the exact **`Source Conversation ID`** so the next chat reads only the relevant prior chat transcript) or native `/compact` (type `/compact` and press `Enter`).
- **Works With or Without Git, Zero Extra Installs:** Built-in safety checks, backups, change summaries (`.diff`), and reminder checks for `3–7` day unresolved bugs run on standard Python `3.10+` with **zero extra libraries** to install.

### What Do You Want to Do? (Quick Cheat Sheet)

| What you want | Command to type (or click when offered) | What happens |
|---|---|---|
| Build or change something safely | `/vibe <describe your goal>` | Plans first → asks you to click Approve → backs up → builds → tests |
| See a plan only (do not edit files yet) | `/design <topic>` | Creates a clear blueprint and options without changing code |
| Ask for a simple, no-jargon answer | `/concept <question>` | Explains only the key ideas in `3–5` plain bullets (default for Q&A) |
| See full technical details | `/more-detail` | Shows exact files, line numbers, and full command outputs |
| Something broke — find the real cause | `/debug <problem>` | Investigates step-by-step instead of guessing |
| Chat is getting long — start a fresh window | `/handoff` *(clickable menu)* | Creates a handover note + ready-to-paste prompt for a brand-new chat |
| Chat is getting long — stay in this window | `/compact` *(type & press `Enter`)* | Compresses old messages in Antigravity so you can keep going here |
| Undo recent changes or clean backups >30d | `workflow_ops.py rollback` / `prune` | Safe preview first (`dry-run`); add `--apply` to restore (`SHA-256`) or prune old backups |
| Run all health checks in one command | `workflow_ops.py inspect --mode quick` | Runs workflow audit + self-tests (+ optional reusable `--tool` scripts) |

*(Note: Clicking a workflow command like `/handoff` or `/vibe` runs it immediately. Built-in Antigravity commands like `/compact` or `/plan` must be typed directly into the chat box followed by pressing `Enter`.)*

### 1-Minute Auto-Install (No Technical Background Needed!)

> **Easiest Way:** Open **your own project folder** in **Antigravity**, copy the message below, and paste it into the Antigravity chat box — Antigravity will automatically download and install the workflow directly into your project folder (without touching your existing `README.md`, `LICENSE`, or `.git`), update `.gitignore`, run the health check, and guide you step-by-step:

```text
Install Antigravity Agent Workflow into this project folder using the official installer at https://raw.githubusercontent.com/strongerea-ops/Antigravity-Agent-Workflow-with-Auto-Swarm/main/install.py (do not overwrite my existing README.md, LICENSE, or .git). After installation finishes, run the health check and guide me step-by-step to choose my language and fill in my project details.
```

<details>
<summary>Alternative: 1-Line Terminal Auto-Install (Windows / macOS / Linux — No Git Required)</summary>

Open a terminal inside **your project's main folder** and run one line:

- **Windows (PowerShell):**
  ```powershell
  irm https://raw.githubusercontent.com/strongerea-ops/Antigravity-Agent-Workflow-with-Auto-Swarm/main/install.py | python
  ```
- **macOS / Linux:**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/strongerea-ops/Antigravity-Agent-Workflow-with-Auto-Swarm/main/install.py | python3
  ```
- **Next steps after terminal install:**
  1. Choose your language: `python .agents/scripts/workflow_ops.py set-language --lang "English"` *(or click the welcome menu in Antigravity)*
  2. View your `30` guided blanks: `python .agents/scripts/workflow_ops.py check-placeholders`
  3. Verify health (`0` errors): `python .agents/scripts/workflow_ops.py inspect --mode quick`

</details>

> **Recommended Tip — Enable "Turbo Mode":** Because this workflow already guards edits with a clickable `/approve` plan menu and `PreToolUse` safety hooks, turning on **Turbo Mode** in Antigravity reduces repetitive command-approval popups while keeping your safety guardrails active.  
> **Start chatting in Antigravity:** Once installed, just type `/vibe <what you want to build>`. Step-by-step beginner explanations — including how to add custom Agents, Rules, Restrictions, and Skills — are in [MANUAL_EN.md](./MANUAL_EN.md) and [MANUAL_TH.md](./MANUAL_TH.md).

### Documentation Hub

| Document | Language | What's Inside |
|---|---|---|
| [MANUAL_EN.md](./MANUAL_EN.md) | **English** | Beginner-friendly complete guide: plain-English glossary, all features, every command, and step-by-step setup |
| [MANUAL_TH.md](./MANUAL_TH.md) | **Thai** | คู่มือฉบับภาษาไทยอ่านง่าย: คำศัพท์พื้นฐาน, ความสามารถทั้งหมด, คำสั่งทุกตัว, และวิธีเริ่มต้นทีละขั้น |
| [AGENTS.md](./AGENTS.md) | English | Master rulebook loaded automatically by Antigravity |
| [.agents/rules/rules.md](./.agents/rules/rules.md) | English | Task-based rule index (safety, tooling, approvals, onboarding) |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | English & Thai | How to contribute improvements and run verification before a Pull Request |

### Repository Structure

```text
Antigravity-Agent-Workflow-with-Auto-Swarm/
├── README.md                              # Plain-language overview & quick start (English & Thai)
├── MANUAL_EN.md                           # Complete beginner-friendly manual (English)
├── MANUAL_TH.md                           # Complete beginner-friendly manual (Thai)
├── AGENTS.md                              # Master rulebook loaded automatically (<= 24 KB)
├── install.py                             # Zero-dependency auto-installer into any project folder (no Git needed)
├── CONTRIBUTING.md                        # Contribution guidelines (English & Thai)
├── LICENSE                                # GNU General Public License v3.0 (GPL-3.0)
├── .gitignore                             # Keeps local backups, scratch files & secrets out of Git
├── .github/
│   ├── FUNDING.yml                        # GitHub Sponsor button (Ko-fi)
│   ├── assets/                            # Sponsor QR codes (Ko-fi & PromptPay)
│   ├── workflows/ci.yml                   # Automated CI checks (Linux & Windows)
│   ├── ISSUE_TEMPLATE/                    # Bug report & feature request templates
│   └── PULL_REQUEST_TEMPLATE.md           # PR verification checklist
├── .agents/
│   ├── rules/                             # Task-based rules (4 focused files — read only what's needed)
│   │   ├── rules.md                       # Task index & dirty-tree swarm safety rule
│   │   ├── coding-and-safety.md           # Critical files, clean code notes, 30d backup & SHA-256 rollback
│   │   ├── commands-and-tools.md          # Hook guards, rollback/prune/inspect CLI, artifacts retention & tools
│   │   └── agents-and-handoff.md          # First-time language setup, clickable menus, /handoff, 3-7d bug reminders
│   ├── agents/                            # 4-role AI team (10-element schema)
│   │   ├── lead.md                        # Project manager: plans, clickable approvals, summaries
│   │   ├── builder.md                     # Maker: backs up and edits approved files cleanly
│   │   ├── verifier.md                    # Quality checker (Read-Only): runs tests & inspects changes
│   │   └── researcher.md                  # Explorer (Read-Only): searches code & web docs cheaply
│   ├── skills/                            # 4 on-demand playbooks (loaded only when needed)
│   │   ├── project-tasks/SKILL.md         # Your project's goals, tasks & pass criteria
│   │   ├── plan-and-build/SKILL.md        # /vibe, /design, /approve, /code, /simplify, /finalize
│   │   ├── verify-and-debug/SKILL.md      # /test, /debug, /audit, safety breaker, /compound
│   │   └── workflow-ops/SKILL.md          # Fast startup memory, 15 checkpoints, /handoff, rollback/prune/inspect
│   ├── hooks.json                         # Automatic safety hooks (startup, pre-edit/cmd, post-edit, opt-in stop)
│   ├── scripts/                           # Zero-dependency Python 3.10+ helper scripts
│   │   ├── workflow_hooks.py              # Startup checks + PreToolUse guards (backup, Git safety, protect artifacts/)
│   │   ├── workflow_ops.py                # set-language, backup, diff, rollback, prune, inspect, log-turn, handoff, check-placeholders
│   │   ├── verify_workflow.py             # Automated health checker for all workflow files
│   │   └── test_workflow_ops_and_hooks.py # Built-in self-test suite
│   ├── workflows/                         # Optional parallel multi-file analysis script (run_workflow)
│   ├── templates/                         # Optional MCP server example (use native /schedule or /automation for jobs)
│   └── ck/                                # Rolling 15 memory snapshots (context.json, CONTEXT.md, history/)
└── artifacts/                             # User-managed reference records (never auto-deleted: Conversations, blueprints, diffs, reviews, comments, tools)
```

### Contributing

Improvements, ideas, and bug fixes are warmly welcome! Please check [CONTRIBUTING.md](./CONTRIBUTING.md) and confirm both checks pass before opening a Pull Request:

```bash
python .agents/scripts/verify_workflow.py
python -m unittest discover -s .agents/scripts -p "test_*.py" -v
```

### Support This Project

If this workflow saves you time or helps your team ship faster, you can support ongoing development via **Ko-fi** or **PromptPay**:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F6V72AZBUH)

| Ko-fi QR Code | PromptPay QR Code (Thailand) |
| :---: | :---: |
| <img src="./.github/assets/qr-kofi.png" alt="Ko-fi QR Code" width="200" /> | <img src="./.github/assets/qr-promptpay.jpg" alt="PromptPay QR Code" width="200" /> |
| [ko-fi.com/F6V72AZBUH](https://ko-fi.com/F6V72AZBUH) | Scan with any Thai banking app |

### License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](./LICENSE) for full terms.

---

## ภาษาไทย

### ระบบนี้คืออะไร? (อธิบายแบบเข้าใจง่าย)

ลองนึกภาพชุดไฟล์นี้เป็น **“คู่มือการทำงาน + ทีมผู้ช่วย + ระบบกันพลาด”** สำหรับ AI ในแอป **Antigravity**  
แม้คุณจะ **ไม่เคยเขียนโปรแกรมมาก่อน** ก็นำชุดนี้ไปวางในโฟลเดอร์โปรเจกต์ได้ทันที เพื่อให้ AI ทำงานเป็นขั้นเป็นตอน อธิบายเข้าใจง่าย ขอความเห็นชอบก่อนแก้ และสำรองไฟล์ไว้ให้เสมอ ไม่แก้ไฟล์มั่วจนงานพัง

### สิ่งที่ระบบนี้ช่วยคุณได้ทันที

- **เลือกภาษาตั้งแต่เปิดใช้งานครั้งแรก (ไม่ต้องแก้ไฟล์เอง):** เมื่อเปิดแชตครั้งแรก AI จะเด้งเมนูคลิกให้เลือกภาษาที่อยากใช้คุยและบันทึกเอกสาร (เช่น ภาษาไทย, English, ญี่ปุ่น, จีน หรือภาษาอื่น) โดยคงกติกาเบื้องหลังเป็นอังกฤษเพื่อประหยัดความจำ AI แต่คุยกับคุณด้วยภาษาธรรมดาที่อ่านเข้าใจง่าย
- **คลิกเลือกได้ ไม่ต้องนั่งจำหรือพิมพ์คำสั่งเอง:** มีเมนูคลิกให้เลือก (`ask_question`) ครบทั้งตอนเลือกภาษาครั้งแรก, ตอนอนุมัติแผน (`/approve`), ตอนแชตยาวแล้วต้องเลือกระหว่าง `/handoff` กับ `/compact`, และตอนที่ AI แนะนำคำสั่งอื่นๆ ที่เหมาะกับงาน
- **วางแผนก่อน คัดกรองคำสั่ง สำรองไฟล์ ป้องกันคำสั่งอันตราย และย้อนกลับได้จริง:** ตั้งแต่รับคำสั่ง AI จะช่วยเสนอวิธีที่ดีกว่าหากมี และแจ้งเตือนทันทีหากคำสั่งจะก่อความซ้ำซ้อน ขัดแย้ง หรือลดประสิทธิภาพการทำงาน ก่อนแตะไฟล์สำคัญจะอธิบายแผนแบบเข้าใจง่าย ให้คุณคลิกอนุมัติ และเซฟไฟล์สำรอง (`Backup`) อัตโนมัติ (เก็บย้อนหลังสูงสุด **30 วัน**) พร้อมฮุคบล็อกการสร้าง Git Branch โดยพลการ, คำสั่ง Git ล้างงานถาวร และคำสั่งลบไฟล์ใน `artifacts/` อัตโนมัติ รวมถึงมีคำสั่ง `rollback`, `prune`, และ `inspect` ให้ตรวจและกู้คืนงานได้ครบวงจร
- **เน้นใช้ของเดิมก่อน ห้าม Reward Hacking และหยุดปรึกษาเมื่อพลาดครบ 3 รอบ:** AI จะไม่สร้างโค้ดหรือฟังก์ชันใหม่เว้นแต่จำเป็นจริง (ปรับหรือยุบรวมของเดิมมาใช้ซ้ำแทน และแจ้งแนะนำให้ลบทิ้งหากพบโค้ดซ้ำซ้อน/ไม่จำเป็น) ห้ามเลี่ยงปัญหาหรือลบเงื่อนไขเทสต์เพื่อบังคับให้ดูเหมือนเสร็จสมบูรณ์โดยเด็ดขาด และหากงานล้มเหลวครบ `3` รอบจะหยุดทันทีเพื่อร่วมกันหาทางออกกับคุณ
- **แบ่งทีม AI กะทัดรัด `4` ตำแหน่งชัดเจน:**
  - `@lead` — **หัวหน้างาน:** รับโจทย์ วางแผน เสนอเมนูให้อนุมัติ และสรุปผลการทำงาน
  - `@builder` — **ช่างลงมือทำ:** สำรองไฟล์และแก้ไขเฉพาะส่วนที่คุณอนุมัติแล้วเท่านั้น
  - `@verifier` — **ผู้ตรวจงาน (อ่านอย่างเดียว):** รันการทดสอบจริงและตรวจเช็กความเรียบร้อยโดยไม่แอบแก้ไฟล์เอง
  - `@researcher` — **ผู้ช่วยค้นหา (อ่านอย่างเดียว):** ช่วยค้นไฟล์และหาข้อมูลอย่างรวดเร็วและประหยัดโควตา
- **ปรับขนาดทีม 3 ระดับ, Auto Checkpoint และแจ้งเตือน `/handoff` เมื่อเกิน `450K` พร้อม Conversation ID:** งานเล็กแก้จบในแชตเดียว (`Tier 0`), งานทั่วไป `1–10` ไฟล์ใช้ผู้ช่วยเดี่ยว (`Tier 1`), งานใหญ่ `>= 11` ไฟล์หรือแยกหลายสายงานค่อยกระจายให้ทีมทำพร้อมกัน (`Tier 2` Auto-Swarm บน **2 พูล**: `Claude and GPT Models` จนหมด `0%` → `Gemini Models` สำรอง) โดยไม่ทำให้งานที่ยังไม่เซฟในเครื่องหาย ระบบ **Auto Checkpoint** จะเซฟจุดคืบหน้าหมุนเวียน `15` ก้าวล่าสุดให้อัตโนมัติทุกเทิร์น (`.agents/ck/context.json` + `CONTEXT.md`) เพื่อฟื้นความจำทันทีในแชตใหม่ และเมื่อ **Context Memory เกิน `450K`** (หรือ `10–12` รอบ) ระบบจะเปิดเมนูคลิกชวนทำ **`/handoff`** (แนบ **`Source Conversation ID`** ให้แชตใหม่ดึงบริบทเฉพาะแชตต้นทางโดยไม่ต้องไล่ค้นแชตอื่น) หรือพิมพ์ `/compact` แล้วกด `Enter` ในหน้าต่างเดิม
- **ใช้ได้ทั้งแบบมี Git และไม่มี Git โดยไม่ต้องลงโปรแกรมเสริม:** ระบบสำรองไฟล์, สรุปจุดที่เปลี่ยน (`.diff`), ตัวตรวจความสมบูรณ์ และระบบเตือนบั๊กที่ค้างมา `3–7` วัน ทำงานด้วย Python `3.10+` มาตรฐาน ไม่ต้องติดตั้งไลบรารีเพิ่ม

### อยากทำอะไร → ใช้คำสั่งไหนดี? (ตารางลัดสำหรับมือใหม่)

| สิ่งที่คุณอยากทำ | คำสั่งที่ใช้ (พิมพ์ หรือคลิกจากเมนูเมื่อระบบเสนอ) | สิ่งที่ระบบจะทำให้ |
|---|---|---|
| สั่งสร้างหรือปรับแก้ฟีเจอร์อย่างปลอดภัย | `/vibe <บอกเป้าหมายที่ต้องการ>` | วางแผน → ให้คลิกอนุมัติ → สำรองไฟล์ → ลงมือแก้ → ทดสอบจริง |
| อยากเห็นแผนก่อน (ยังไม่ให้แก้ไฟล์) | `/design <หัวข้อ>` | ทำพิมพ์เขียวและเทียบทางเลือกให้ดูก่อน โดยยังไม่แตะไฟล์จริง |
| อยากให้อธิบายแบบสั้นๆ เข้าใจง่าย | `/concept <คำถาม>` | ตอบเฉพาะหลักการ `3–5` ข้อ ภาษาธรรมดา งดโค้ด (เป็นค่าเริ่มต้นของแชต) |
| อยากดูรายละเอียดเชิงลึกครบทุกไฟล์ | `/more-detail` | แสดงชื่อไฟล์ บรรทัด โค้ด และผลคำสั่งแบบละเอียด |
| เจอปัญหา/บั๊ก อยากหาต้นตอจริง | `/debug <อาการที่พบ>` | ไล่สืบหาสาเหตุจริงเป็นขั้นเป็นตอน แทนการเดาสุ่ม |
| แชตเริ่มยาว อยากย้ายไปหน้าต่างใหม่สะอาดๆ | `/handoff` *(คลิกเลือกจากเมนูได้)* | สร้างสรุปส่งมอบงาน + ข้อความพร้อมวางในหน้าต่างแชตใหม่ทันที |
| แชตเริ่มยาว แต่อยากทำต่อในหน้าต่างเดิม | `/compact` *(พิมพ์แล้วกด `Enter`)* | สั่งให้แอป Antigravity บีบอัดประวัติเก่าในหน้าต่างนี้ |
| อยากย้อนไฟล์กลับ หรือล้าง Backup เก่าเกิน 30 วัน | `workflow_ops.py rollback` / `prune` | แสดงตัวอย่างก่อน (`dry-run`) แล้วค่อยใส่ `--apply` เพื่อกู้คืน (`SHA-256`) หรือล้าง Backup เก่า |
| ตรวจสุขภาพเวิร์กโฟลว์และชุดทดสอบในคำสั่งเดียว | `workflow_ops.py inspect --mode quick` | รันตรวจโครงสร้าง + เทสต์ตัวเอง (+ สคริปต์เสริมใน `artifacts/tools/`) |

*(หมายเหตุ: คำสั่งของเวิร์กโฟลว์ เช่น `/handoff` หรือ `/vibe` คลิกจากเมนูแล้ว AI รันต่อให้ทันที ส่วนคำสั่งหลักของแอป Antigravity เช่น `/compact` หรือ `/plan` ผู้ใช้พิมพ์ลงในช่องแชตแล้วกดปุ่ม `Enter` ด้วยตนเองครับ)*

### ติดตั้งอัตโนมัติใน 1 นาที (ไม่ต้องมีพื้นฐานเทคนิค!)

> **วิธีที่ง่ายที่สุด:** เปิด **โฟลเดอร์โปรเจกต์ของคุณ** ในแอป **Antigravity** แล้วคัดลอกข้อความด้านล่างไปวางในช่องแชต — Antigravity จะดาวน์โหลดและติดตั้งไฟล์เวิร์กโฟลว์ลงโฟลเดอร์โปรเจกต์ให้โดยอัตโนมัติ (ไม่เขียนทับ `README.md`, `LICENSE` หรือ `.git` เดิมของคุณ), อัปเดต `.gitignore`, ตรวจสุขภาพระบบ, และพาคุณเลือกภาษากับกรอกข้อมูลโปรเจกต์ทีละขั้น:

```text
ช่วยติดตั้ง Antigravity Agent Workflow ลงในโฟลเดอร์โปรเจกต์นี้โดยรันตัวติดตั้งจาก https://raw.githubusercontent.com/strongerea-ops/Antigravity-Agent-Workflow-with-Auto-Swarm/main/install.py (ห้ามเขียนทับ README.md, LICENSE หรือ .git เดิมของฉัน) เมื่อติดตั้งเสร็จแล้วให้รันตรวจสุขภาพระบบ และช่วยพาฉันเลือกภาษาและกรอกข้อมูลโปรเจกต์ทีละขั้น
```

<details>
<summary>ทางเลือกเสริม: คำสั่ง Terminal บรรทัดเดียว (Windows / macOS / Linux — ไม่ต้องติดตั้ง Git)</summary>

เปิด Terminal ภายใน **โฟลเดอร์หลักของโปรเจกต์คุณ** แล้ววางคำสั่งเดียว:

- **Windows (PowerShell):**
  ```powershell
  irm https://raw.githubusercontent.com/strongerea-ops/Antigravity-Agent-Workflow-with-Auto-Swarm/main/install.py | python
  ```
- **macOS / Linux:**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/strongerea-ops/Antigravity-Agent-Workflow-with-Auto-Swarm/main/install.py | python3
  ```
- **ขั้นตอนถัดไปหลังติดตั้งผ่าน Terminal:**
  1. เลือกภาษา: `python .agents/scripts/workflow_ops.py set-language --lang "Thai"` *(หรือคลิกเมนูต้อนรับใน Antigravity)*
  2. ดูช่องว่าง `30` ช่องที่ต้องเติม: `python .agents/scripts/workflow_ops.py check-placeholders`
  3. ตรวจสุขภาพรวม (`0` ข้อผิดพลาด): `python .agents/scripts/workflow_ops.py inspect --mode quick`

</details>

> **คำแนะนำ — เปิด "Turbo Mode":** เนื่องจากเวิร์กโฟลว์นี้มีเมนูคลิก `/approve` คุมแผนก่อนแก้และฮุค `PreToolUse` กันคำสั่งอันตรายอยู่แล้ว การเปิด **Turbo Mode** ใน Antigravity จะช่วยลดป๊อปอัปขออนุมัติคำสั่งซ้ำซ้อนโดยยังคงเกราะป้องกันเดิมไว้ครบ  
> **เริ่มใช้งานใน Antigravity ได้เลย:** เมื่อติดตั้งเสร็จเพียงพิมพ์ `/vibe <สิ่งที่อยากสร้าง>` — อ่านคู่มือแบบจับมือทำทุกขั้นตอน รวมถึงวิธีเพิ่ม Agent, กฎ, ข้อห้าม และ Skill ได้ที่ [MANUAL_TH.md](./MANUAL_TH.md)

### สนับสนุนโปรเจกต์ (Sponsor)

หากเวิร์กโฟลว์นี้ช่วยให้คุณทำงานได้เร็วและเป็นระบบขึ้น สามารถร่วมสนับสนุนการพัฒนาต่อยอดได้ผ่าน **Ko-fi** หรือ **พร้อมเพย์ (PromptPay)**:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F6V72AZBUH)

| QR Code Ko-fi | QR Code พร้อมเพย์ (PromptPay) |
| :---: | :---: |
| <img src="./.github/assets/qr-kofi.png" alt="Ko-fi QR Code" width="200" /> | <img src="./.github/assets/qr-promptpay.jpg" alt="PromptPay QR Code" width="200" /> |
| [ko-fi.com/F6V72AZBUH](https://ko-fi.com/F6V72AZBUH) | สแกนผ่านแอปธนาคารในประเทศไทย |

### ร่วมพัฒนา (Contributing) และสัญญาอนุญาต (License)

- ยินดีต้อนรับทุกข้อเสนอแนะ การแก้บั๊ก การเพิ่มความสามารถใหม่ และ Pull Request — อ่านกติกาและขั้นตอนได้ที่ [CONTRIBUTING.md](./CONTRIBUTING.md#ภาษาไทย)
- โปรเจกต์นี้เผยแพร่ภายใต้สัญญาอนุญาต **GNU General Public License v3.0 (GPL-3.0)** — ดูรายละเอียดเต็มใน [LICENSE](./LICENSE)
