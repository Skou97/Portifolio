---
name: "figma-task-start"
description: "Use when a developer starts or picks up a Jira task for the Flutter app (\"start FA-1234\", \"what's the design for FA-1234\"): finds the task's Figma design, briefs what to build, asks about gaps, and checks the UI/UX idea backlog."
---

# Starting a task from its Figma design

This is the developer's side of the design workflow. The `figma-designing` skill puts a feature into the Figma copy of the app and leaves a link on the Jira task. This skill picks that up when a developer starts the task: it finds the design, works out which part of it the task covers, says what has to be built, asks about anything that does not add up, and checks whether an agreed idea from the UI/UX backlog is worth doing in the same go.

It reads Jira, Confluence, Figma and the code. It does not change any of them. When something should change (the design, the task), it says so and offers the way to do it.

## Where things are

- **Jira:** project `FA` (Flutter app). The task's description ends with a line `Figma design : <link>` when the design was linked by `figma-designing`.
- **Figma:** "Flutter App design", fileKey `xVXVCxIz31Ok6jMLgMvITx`. Page **Full app** holds every screen in sections, which the team calls folders. Each feature has one folder, frames named with a code such as `MT.01`, and usually a note frame for developers. Anything marked "(proposal)" is not in the app yet.
- **Idea sources**, read fresh every time because they change:
  - Idea `IBTC-441` "UI UX After release" in the idea bank `IBTC`, and the other ideas in that bank.
  - Confluence page "After release UI UX Ideas", page id `572096518`, space `FRA`. It is a table (the team calls it the sheet) with the columns Ideas, Info, task and Mock Image Idea, followed by a second table for ideas that overlap with Tiny Manager.
- **Code:** the repository the developer is working in. Its own instruction files (`CLAUDE.md`, the DNA folder) govern how code is written, planned and committed. This skill does not replace them; it supplies the design brief they need.

## Step 1: Get the task

Use the Jira key the developer gave. If none was given, look at the current git branch name for an `FA-` key and confirm it; otherwise ask for the key.

Read the issue: summary, type, description, acceptance criteria, parent or epic, linked issues and linked ideas, and the comments.

## Step 2: Find the design

1. **The link.** Look for `Figma design : <link>` at the bottom of the description. If it is not there, accept any figma.com link in the description, the comments or the issue's remote links.
2. **Read the link.** The file key is the path part after `/design/`; the `node-id` names the folder or frame, with the dash read as a colon. Open that node. If it is a single frame, step up to the folder it sits in.
3. **No link.** Search the Full app page for the folder: by the Jira key in a folder name or note frame, then by the feature's name from the summary. Show what was found (folder name, number of screens) and ask whether it is the right one. Do not proceed on a guess.
4. **Nothing found.** Say so and ask: is there a design somewhere else (ask for the link), or is this task meant to be built without one? If the task has no design and should have, the designer can add one with `figma-designing` (`folder.add`, `folder.link`).

## Step 3: Work out which part of the folder the task covers

A folder often holds more than one task's worth of screens. Narrow it down from the task itself:

- Read the folder's note frame first: purpose, states, entry and exit points, animation, decisions, open questions.
- List the folder's frames by code and name. Match them to the task's description and acceptance criteria. Frames marked "(proposal)" are the ones still to be built.
- Look at the frames, do not only read their names: take screenshots of the ones that matter.
- Read the prototype links to get the flow: what opens the feature, the order of states, dialogs, errors, exits, and anything timed.
- Note the building blocks: components, colour variables (their names match `app_colors.dart`), text styles, sizes, and the transitions with their durations.
- Take the strings from the frames, and check each against `assets/translations/en-US.json` so existing keys are reused.

Then look at the code the task touches, enough to say what already exists and what is new or changed. Before pulling detailed design context from Figma for implementation, load the Figma connector's design-to-code guidance.

## Step 4: Ask when it does not add up

Ask the developer, in one round where possible, whenever:

- the task asks for something the design does not show
- the design shows something the task does not mention
- an acceptance criterion and the design disagree
- a state is missing that the code will need (loading, error, disabled, empty, connection lost)
- the folder could not be narrowed to the frames for this task
- the code already does it differently from the design.

For each, say what the task says, what the design shows, and ask **what** should be built and **how**. Do not fill a gap with a guess, and do not quietly follow one source over the other.

The same applies when the developer asks for something different from the design: ask what and how, build to their answer, and record it as a deviation in the brief. A deviation means the Figma copy is no longer true, so offer the fix: the design can be updated with `figma-designing` (`folder.update "part"`).

## Step 5: Check the idea backlog, but only ideas that are agreed

Most of the backlog is loose ideas nobody has decided on. Raising those at the start of a task would invite scope that was never agreed, so they are left alone however well they seem to fit. An idea is only worth raising when a task has been made from it or it has been agreed to make one.

**An idea counts as agreed when either of these is true:**

- **It has tasks linked to it.** The idea in the idea bank has `FA` issues linked.
- **Its row in the sheet has something in the "task" column.** A Jira key or link there means it has been put in motion. If the entry points to another idea in the idea bank, follow it and read the tasks linked to that idea.

Words in an idea's name such as "planed" or "needs refinement" are not enough without one of the two. An empty "task" column and no linked tasks means: do not raise it.

**From the agreed ideas, pick the ones that matter here:**

- Read `IBTC-441`, the sheet, and any ideas linked to the task itself.
- Keep the ideas that touch **the same screens or parts** this task touches, where doing them now would be cheaper than opening those screens again later.
- Read the linked task of each one. If it is already done, there is nothing to add: skip it. If it is the task being started, it is background for this task, not a suggestion: read it and use it.
- Raise three at most. If nothing qualifies, say in one line that no agreed idea touches this task, and move on.

**Only ask. Never start on an idea.** Raise each one in a line or two: its name, what it is, the task it is tied to with that task's status, and why it fits here. Then ask whether any of them should be considered as part of this task, with each idea and "None" as the choices.

- **No / None:** drop it. Do not bring the ideas up again during this task. Carry on with the design as it is made in Figma.
- **Yes:** ask for each chosen idea whether it is **the whole idea or specific parts**, and if parts, which. Then:
  - Treat it as an addition to the task, not as part of the design. Ask what and how where the idea does not say (the sheet gives a sentence or two, not a design).
  - List it in the brief under "Agreed additions", marked as not in the Figma design and not in this task's acceptance criteria, with the key of the task it comes from.
  - Point out the overlap with that other task, so the same work is not done twice. Do not change that task.
  - Offer to have the addition drawn in Figma with `figma-designing` (`folder.add`), and do it only on a yes.

## Step 6: Give the brief

Keep it short enough to read in a minute. Use this shape:

```
**Task:** FA-… summary (type, epic)
**Design:** folder name, link, and the frames that belong to this task by code

**What to build**
- one line per screen, state or control, with its frame code, marked new or changed

**Flow**
entry → states in order → exits, with dialogs, errors and timed steps

**Acceptance criteria**
each criterion with the frame that shows it, or "not shown in the design"

**Details**
components, colours, text styles, strings (existing key or new), animation and durations

**New to the UI spec**
what the design adds that the app's UI spec does not describe yet

**Open questions**
what was asked and is still unanswered

**Deviations and agreed additions**
anything the developer chose to do differently, and ideas taken in
```

Leave a section out when it is empty.

## Step 7: Hand over to the normal workflow

The brief is the starting point, not the plan. From here the repository's own instructions apply: its issue and planning steps, its UI spec rules, its checks, and its rules about commits and branches. Point out the "New to the UI spec" items, since the repository requires the spec to be updated before code that depends on it.

During the task, when a question comes up about how something should look or behave, go back to the frames before answering from memory.

## What this skill does not do

- It does not edit Figma, Jira or Confluence. It offers, and the change happens only on a yes, through the tool or skill made for it.
- It does not add scope. Only agreed ideas are raised, once, as a question.
- It does not treat a "(proposal)" frame as how the app works today; the code is.