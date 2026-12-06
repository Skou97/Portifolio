# Claude Skills — Figma Design & Task Handoff

Two Claude skills built around a connected design-to-development workflow, linking Figma UI/UX work, issue tracking, codebase checks, and prototype branches so designs stay aligned with the actual product[cite: 1, 2].

---

## How the Two Skills Work Together

1. **`figma-designing`** handles the **design and prototyping workflow** in Figma, issue tracking, and prototype branches[cite: 1].
2. **`figma-task-start`** handles the **task kick-off workflow** when starting a ticket—locating the linked Figma design, surfacing gaps or discrepancies, checking agreed backlog ideas, and producing a concise build brief before coding begins[cite: 2].

---

## 1. `figma-designing`

Used when adding, updating, moving, renaming, reviewing, syncing from code, or prototyping UI/UX screens, managing design traceability in issue tracking, or working via short commands[cite: 1].

### Commands & Actions
* **Command syntax:** `folder.action "part"` (for example, `folder.add "part"`, `folder.update "part"`, `folder.delete "part"`, `folder.move "part" to otherfolder`, `folder.rename "new name"`, `folder.sync`, `folder.review`, `folder.issue`, `folder.link`, `folder.prototype`)[cite: 1].
* **Inspection & help:** `.help` (or `help`) lists available commands and current folders; `folder.help` lists screens and codes within a folder[cite: 1].
* **Design & workflow steps:** Covers structuring screens and folders, marking proposals vs. implemented features, adding developer notes, syncing screens against code, checking acceptance criteria, linking designs to tickets, and generating or updating prototype branches[cite: 1].

### Guardrails & Conventions
* Starts with a quick **triage line** (folder and screen count, matched frames by code, and whether it is simple or needs a closer look) and checks existing code and ticket context before asking clarifying questions[cite: 1].
* Enforces consistent screen sizing, design tokens/variables, reusable components, text styles, matching motion/transitions, and visual screenshot checks on new or changed frames[cite: 1].
* Restricts writes so issue updates and prototype branches only happen under their defined rules and confirmations[cite: 1].

---

## 2. `figma-task-start`

Used when starting or inspecting a task to provide a **read-only** briefing and alignment check before implementation[cite: 2].

### Workflow
1. **Locate the task & design:** Reads the ticket details and finds the linked Figma folder or frames via design links, references, or folder/note lookup[cite: 2].
2. **Scope the frames & flow:** Reviews the folder note, frame codes/names, prototype links, transitions, UI building blocks, and translation strings alongside the relevant code[cite: 2].
3. **Flag mismatches & questions:** Identifies gaps between the task, acceptance criteria, Figma frames, and existing code (such as missing states, ambiguities, or deviations) so questions can be resolved upfront[cite: 2].
4. **Check agreed backlog ideas only:** Reviews linked backlog items and shared idea notes, raising only agreed items tied to a task that overlap with the touched screens—never introducing unagreed scope[cite: 2].
5. **Deliver a concise build brief:** Summarizes the task, relevant frames, new or changed items, flow, acceptance criteria mapping, UI details, spec additions, open questions, and deviations or agreed additions before handing over to normal development[cite: 2].
