# Claude Skills — Figma Design & Task Handoff

Two Claude skills built around the **TinyLineMarker Flutter app** workflow (`FlutterRobotApp`), connecting Figma UI/UX work, Jira tracking, codebase inspection, and prototype branches so designs stay aligned with the actual app.

---

## How the Two Skills Work Together

1. **`figma-designing`** handles the **design & prototyping side** in Figma (`Flutter App design`), Jira (`FA` / `IBTC` / `IBT`), and prototype branches (`FlutterRobotApp-Prototypes`).
2. **`figma-task-start`** handles the **implementation kick-off side** when a developer picks up an `FA-` Jira task—locating the linked Figma design, surfacing gaps or discrepancies, checking agreed backlog ideas, and producing a concise build brief before coding begins.

---

## 1. `figma-designing`

Used when adding, updating, moving, renaming, reviewing, syncing from code, or prototyping UI/UX in the **Full app** page of the Figma file (`xVXVCxIz31Ok6jMLgMvITx`), managing Jira design traceability, or using shorthand commands.

### Shorthand Commands & Actions
* **Shorthand syntax:** `folder.action "part"` (for example, `measuretool.add "..."`, `totalstation.update "MT.02"`, `quicktrack.delete "End dialog"`, `runjob.sync staging`, `quicktrack.rename "Temporary track"`, `totalstation.move "quick track screens" to quicktrack`).
* **Inspection & help:** `.help` (or `help`) lists all commands and current folders; `folder.help` lists frames and codes in a folder.
* **Design changes:** `add`, `update`, `delete`, `move`, and `rename` (with `(proposal)` markers for features not yet in the app, plus a developer note frame per feature).
* **Code sync & checks:** `sync` (reads `tinymobilerobots/FlutterRobotApp` to align screens with code) and `review` (checks a folder against Jira acceptance criteria without modifying Figma or Jira).
* **Jira & prototyping:** `issue` (searches `FA` / `IBTC` / `IBT` and creates a design issue on confirmation), `link` (appends `Figma design : <link>` to the Jira description), and `prototype` (creates or updates a `prototype/po-<name>` branch in `tinymobilerobots/FlutterRobotApp-Prototypes` from `origin/staging`).

### Guardrails & Conventions
* Starts with a quick **triage line** (folder and screen count, matched frames by code, and whether it is simple or needs a closer look) and checks code/Jira before asking clarifying questions.
* Enforces app conventions: `960×600` frames, `AppColors` variables, existing components and text styles, matching transitions/durations, and screenshot verification of new or changed frames.
* Only writes to Jira when creating a design issue or adding the `Figma design : <link>` line after confirmation, and only writes prototype code on `prototype/po-<name>` branches in `FlutterRobotApp-Prototypes` using the `dev` flavor.

---

## 2. `figma-task-start`

Used when a developer starts or inspects a Jira task for the Flutter app (such as `start FA-1234` or `what's the design for FA-1234`), acting as a **read-only** briefing and alignment step before implementation.

### Workflow
1. **Locate the task & design:** Reads the `FA-` issue (from the prompt or current git branch) and finds its linked Figma folder/frames via the `Figma design : <link>` line, other links/comments, or folder/note search.
2. **Scope the frames & flow:** Reads the folder note frame, frame codes/names, prototype links, transitions, components, colors, text styles, and `en-US.json` translation keys alongside relevant code in the repo.
3. **Flag mismatches & questions:** Highlights gaps between the task, acceptance criteria, Figma frames, and existing code (missing states, ambiguities, or deviations) so questions are resolved upfront.
4. **Check agreed backlog ideas only:** Checks `IBTC-441` (and linked ideas) plus the Confluence "After release UI UX Ideas" sheet (`572096518` in `FRA`), raising **only** ideas that have linked `FA` tasks or a `task` entry and touch the same screens—never pushing unagreed scope.
5. **Deliver a concise build brief:** Summarizes the task, relevant frame codes, what is new or changed, flow, acceptance criteria mapping, UI details, items new to the UI spec, open questions, and any deviations or agreed additions before handing over to the repo's normal development workflow.
```[cite: 1, 2]