---
name: "figma-designing"
description: "Use whenever a feature should be added, updated, moved, renamed, reviewed, synced from code, animated, prototyped or removed in the Flutter app's Figma \"Full app\" page, or needs a Jira issue for a design, or when a message looks like folder.add, folder.prototype or .help."
---

# Figma designing for the Flutter app

This skill is the working agreement for UI/UX work in the Figma copy of the TinyLineMarker Flutter app. The Figma file is meant to be a true, clickable copy of the app that developers and others can read to see how a feature works. So every change has to land in the right place, look like the app, be linked into the rest of the prototype, be traceable to a Jira issue when it changes the product, and be honest about what is real (in the code) and what is a proposal.

## The setup

- **Figma file:** "Flutter App design", fileKey `xVXVCxIz31Ok6jMLgMvITx`.
  - Page **Full app**: every screen, grouped in sections (the user calls them folders), linked as one prototype. Everything lives on this one page because prototype links only work inside a page.
  - Page **Components**: shared components (buttons, top bar, bottom bars, menus, icons, the animated `Loader` and `ThreeDotLoading`).
  - Page **Home page**: holds the user's own frame "User profile main page". Leave it alone.
- **Concept designs** usually come from "Flutter App design prototype", fileKey `ryQXOOP79dIqNQ17b6E2LI`. Layers and images cannot be copied between files, so a design from there is rebuilt natively in the Full app page, and images are redrawn as shapes and text.
- **Code:** GitHub `tinymobilerobots/FlutterRobotApp`. `staging` is the default branch to read; use `main` when the user says so. Read only: never commit, push or open a pull request there.
- **Prototypes:** GitHub `tinymobilerobots/FlutterRobotApp-Prototypes`. This is the only place the skill writes code, and only on a prototype branch (Step 15).
- **Jira:** project `FA` is the Flutter app (`CO` is the old Cordova app, `TEM` is template issues). Ideas live in the idea banks `IBTC` (general) and `IBT` (sports templates). Confluence space `FRA`. Use the Atlassian connector. This skill writes to Jira in two cases only, each after the user has said yes: creating an issue for a design (Step 3) and the "Figma design" line in a description (Step 14). It never changes status, assignee or anything else on an issue.
- **Tools:** the Figma connector. Start one session for the file, load the figma-use guidance before writing, and reuse the session for every call.

The file changes over time. Before relying on any section name or frame id, list the sections of the Full app page and look. If a frame called "Feature index" exists on the page, read it first and keep it up to date.

## How it is called

The user can write a short command: the folder name, a dot, the action, then the part in quotes.

```
measuretool.add "collapsed menu with only point A placed"
totalstation.update "Track card: new warning text"
quicktrack.delete "End dialog"
runjob.sync staging
quicktrack.rename "Temporary track"
totalstation.move "quick track screens" to quicktrack
quicktrack.review
measuretool.issue
measuretool.prototype
.help
```

- **Folder:** matched against the section names on the Full app page, ignoring case, spaces and marks like "(proposal)", a Jira key, or "Settings ·". Nested folders count too (`quicktrack` lives inside Total Station). If two folders could match, ask which. If none matches and the action is `add`, it is a completely new feature: find or create its Jira issue (Step 3) and name its folder (Step 4) first.
- **Action:** `add`, `update`, `delete`, `move`, `rename`, `sync`, `review`, `issue`, `link`, `prototype` or `help`.
- **Part:** the screen, state, control or flow meant. Match it against frame codes, frame names and layer names inside the folder. It can be left out when the whole folder is meant.
- Plain sentences still work; read them as the same actions.

**Answer with a triage line first**, before doing the work, so the user can see at once whether this is simple or needs a closer look:

- which folder was found and how many screens it holds
- which frames the part matched (by code)
- the verdict: "simple, doing it now" or "needs a closer look" with the reason (other features link into it, the part is used on many screens, the code disagrees with the request, several ways to do it, nothing matched).

Then carry on with the simple ones, and ask about the others.

### Help

`.help` (also `help`, or a question like "what can I type?") is for when the user has forgotten the commands. It changes nothing in Figma. Answer with this table, word for word, so the help looks the same every time:

| Command | What it does |
|---|---|
| `.help` | Shows this list and the folders you can use |
| `folder.help` | Lists the screens in that folder, with their codes |
| `folder.add "part"` | Adds a new part to the folder. If the folder does not exist, it starts a new feature: finds or creates the Jira issue and suggests a name first |
| `folder.update "part"` | Changes a part that is already drawn |
| `folder.delete "part"` | Removes a part. Simple ones go straight away; it asks first if other things depend on it |
| `folder.move "part" to otherfolder` | Moves a part into another folder and keeps its links |
| `folder.rename "new name"` | Renames the folder |
| `folder.sync` | Rebuilds the folder from the app's code (staging, or name a branch: `folder.sync main`) |
| `folder.review` | Checks the folder against the Jira acceptance criteria and ticks off what is fulfilled. Changes nothing |
| `folder.issue` | Searches Jira for a related issue, and creates one for the design if you want it |
| `folder.link` | Adds the line "Figma design : link" at the bottom of the Jira issue's description |
| `folder.prototype` | Builds the folder's design as a working prototype on its own branch. If the branch already exists, it updates that one |

Under the table, list the folders currently on the Full app page by their command names (read them from the page; nested ones indented under their parent), and add one line: the part can also be a frame code, such as `measuretool.update "MT.02"`.

`folder.help` gives the same table in short form, then the folder's frames as code and name, marked "(proposal)" where they are, so the user can pick the part to name.

If a command has an action that is not in the list, or cannot be read, do not guess: show the help table and say which part was not understood.

## Step 1: Decide what kind of job it is

| Action | Meaning | What happens |
|---|---|---|
| `add` to a folder that does not exist | Completely new feature | Jira issue (Step 3), folder name (Step 4), then build it |
| `add` to an existing folder | New part of a feature | New frames inside that folder, linked into its flow |
| `update` | Change to something already drawn | Find the part, change it in place (Step 9) |
| `sync` | The code is the truth | Read the branch, rebuild or correct the screens to match (Step 10) |
| `delete` | Remove a part or a whole folder | Check what depends on it, remove, repair links (Step 11) |
| `move` | The part belongs in another folder | Move it and keep it working (Step 12) |
| `rename` | New folder name | Rename the folder and everything that carries its name (Step 4) |
| `review` | Is it done? | Tick off the acceptance criteria; change nothing (Step 13) |
| `issue` | The design needs a Jira issue | Search, ask, create (Step 3) |
| `link` | Jira should point to the design | Add the Figma design line to the issue (Step 14) |
| `prototype` | The design should be tried as a running prototype | Build or update its prototype branch (Step 15) |
| `help` | The user wants the command list | Show the help table; change nothing |

## Step 2: Find out what can be found out, then ask the rest

**Check the sources before asking the user.**

- **The code.** Search the branch for the feature (folder names under `lib/features/`, routes, strings). If it is in the app, the code answers the questions: read it and work out the flow from there (Step 10) instead of asking the user to describe their own app. If it is not in the app, it is a proposal.
- **Jira.** If the user gave a Jira key, or one turns up in the request, the design link, the folder name or the feature's note frame, read the issue. Its description and acceptance criteria often answer what the feature is, who it is for and what it depends on. The acceptance criteria are also the list the design has to cover, so keep them at hand while building. If there is no key, Step 3 searches for one.

What has to be known before building, from those sources or from the user:

1. **What the feature is:** the goal in a sentence, who uses it, and which screen it starts from.
2. **New or an update:** for an update, which folder and which part (the command usually says).
3. **Dependencies on other features:** where it is opened from, where it returns to, and which other features' screens change because of it (a banner on the map, a new button in a menu, a control that becomes disabled elsewhere).
4. **How it animates:** what opens, closes, slides or loads, and whether any state change should be shown as motion.

Ask in one round of short questions (tappable choices where available), and only for what is still open. Each extra round costs the user a wait, but a wrong guess costs a rebuild.

**Ask for clearance when in doubt.** If it is unclear what should be added, or the code can be read in more than one way, say what was found, what is uncertain, and what the options are, and wait for the answer on that part. Do not invent screens, states or behaviour to fill a gap. Everything that is clear can be built in the meantime.

If the user is away or says to just go ahead, take the most reasonable reading, say at the top of the report which reading was taken, and list the open questions at the end. Nothing is created in Jira while the user is away.

## Step 3: Jira issue for a design: search first, then ask, then create

A design that changes the product (a new feature, or a new look or behaviour for an existing one) should be traceable to a Jira issue, so the team can plan it. This step runs for a completely new feature, for an `update` that is a new design, and for `folder.issue`. It does not run when the Figma copy is only being corrected to match what the app already does; that is housekeeping, not product work.

**1. Search first.** Before asking anything, look for what already exists:

- in `FA`, for the feature's name, its key words, and any key found in the folder name or note frame
- in the idea banks `IBTC` and `IBT`, for the idea behind it
- the epics those results sit under.

**2. Show what was found and ask.** List the closest matches, a handful at most, each with key, type, status, summary and epic. Then ask which applies:

- **This is the issue** (the user picks one): use it. Nothing is created.
- **Related, but this needs its own issue:** create a new one and link it to the related one. This is the usual case when a finished feature gets a new design.
- **Nothing related:** create a new one.
- **No issue for now:** carry on without. Do not ask again in the same job.

If the search finds nothing, say so and ask whether to create one.

**3. Ask what kind of issue and what it hangs on.** One round of questions:

- **Type:** offer the issue types the `FA` project actually has (read them from the project; the user thinks in Bug, Task and Modification). Suggest the one that fits: a new feature or new part is usually a Task, a changed look or behaviour of something existing is a Modification, something that works wrongly is a Bug.
- **Epic:** suggest the epics seen in the search (the related issues' epics first), plus "none".
- **Ideas:** suggest the ideas found in the idea banks, plus "none". More than one can be chosen.

**4. Write it like the others.** Read two or three recent issues of the same type in `FA`, from the same epic when there is one, and follow their shape: how the summary is worded, which headings the description uses, how acceptance criteria are written, which labels and components are set. Then draft:

- **Summary:** short, in the wording the team uses.
- **Description:** the goal in one or two sentences, what the design changes, and acceptance criteria drafted from the design, one per thing the user must be able to see or do. Mark the criteria as a draft for the user to correct; they are the user's to decide.
- Sections the design cannot fill (implementation steps, technical impact) are left as "To be detailed" instead of being invented.
- The last line of the description is `Figma design : <link>` (Step 14).

**5. Show the draft and ask before creating.** Show project, type, summary, epic, linked ideas and issues, and the full description. Create only on a clear yes; apply any corrections first.

**6. Create and connect.**

- Create the issue in `FA` with the chosen type, under the chosen epic.
- Link it to the chosen ideas and related issues, using the same link type the project's existing issues use for that kind of connection (look at an existing linked pair instead of guessing).
- Leave status, assignee and sprint alone.
- Report the new key with its link.
- Put the key in the folder name while the feature is a proposal, and write key, epic and ideas into the feature's note frame.

If Jira cannot be reached, say so, carry on with the design, and offer `folder.issue` for later.

## Step 4: Name the folder of a completely new feature

The folder name is what everyone will call the feature from then on, in commands and in conversation, so it should be the name the team already uses. Jira usually knows that name.

1. **Use the Jira issue from Step 3.** From the issue, read the summary, labels, components, the parent or epic, and the linked issues. Follow the links to the idea it came from in the idea banks and read that idea's title too. If only an idea key was given, look for the `FA` issues linked to it.
2. **Suggest one name.** Take the shortest wording the issue, its epic and its idea have in common, as a noun, without verbs like "Implement" or "Add" and without ticket jargon. Give both forms: the folder name as shown in Figma and the command name (the same words, lower case, no spaces). Check that no existing folder already uses it.
3. **Show where the name came from**, in one line: the issue key and summary, and the idea or epic it is connected to. This lets the user see at a glance that the right ticket was found.
4. **Ask a plain yes or no:** "Use the name '…'?" with Yes and No as the only choices.
   - **Yes:** create the folder with that name.
   - **No:** ask the user to type the name they want, and use exactly that.
5. **It can always be changed.** Say so once, and mention that `folder.rename "new name"` does it later.

If there is no Jira issue, suggest a name from the user's own description and ask the same yes or no question. Do not hold up the work for a missing ticket.

**Renaming** changes the folder name, the feature name inside its frame names (the codes stay), the flow starting point, the note, and the Feature index if there is one. Report the old and new command names.

## Step 5: New feature checklist

Work through these before drawing, and mention anything that is unresolved.

- **Looks:** does it read as part of this app? Compare against the nearest existing screen.
- **Placement of parts:** where each part sits on a 960×600 tablet screen, what it covers, and whether it collides with fixed elements (top bar, map controls, joystick and STOP button bottom right, bottom bar).
- **Buttons, input fields, popups:** every control, its states (default, selected, disabled, loading, error), and every dialog or snackbar it can trigger.
- **Flow:** entry, each step, every exit (save, cancel, close, error, connection lost), and what the user sees afterwards.
- **Theme:** follow the app's current theme (Step 7).
- **Acceptance criteria:** if the Jira issue has them, every criterion should be visible somewhere in the design.
- **More than one way to do it:** if there are several reasonable ways to reach the goal, say so before building. Give two or three options with the trade-off of each (what is simpler now, what gets harder later, what matches existing patterns) and let the user choose. If the user is away, build the option closest to how the app already works and describe the alternative in the feature's note.

The app's users range from 18 to 90 years old, so favour large touch targets, plain words and few steps.

## Step 6: Where things go

- **One folder per feature.** A new feature gets its own top-level section on the Full app page, named as agreed in Step 4. A feature that only exists inside another feature's screen (a new settings card, a Home sub-mode) goes inside that feature's folder as its own nested section. When unsure which, ask.
- **Folder names are the handles.** Keep them short and stable, because the user calls them by name in commands. Do not rename a folder unless asked.
- **Large features** get nested sections per part (for example entry, main flow, dialogs, errors) so developers can find a state quickly.
- **One frame per state.** Every state, dialog, loading step and error is its own 960×600 frame. Dialog frames are the screen behind, a barrier, and the dialog.
- **Frame names:** a short prefix code, a number, and a plain description, for example `MT.01 Measure tool – menu open, placing point B`. Codes let the user say `measuretool.update "MT.02"`. Pick a prefix that is not used yet.
- **Mark what is not real.** A feature that is not in the code gets "(proposal)" in its folder and frame names, with the Jira key when there is one. Remove the mark when it is synced from code.
- **Feature note.** Add one note frame per feature for developers: purpose, Jira issue, idea and epic, list of states, entry and exit points, how it animates, decisions taken, open questions, and where it differs from the code or the source design.
- **Making room.** Place the folder where it belongs in the left-to-right order and shift later sections; when a nested section grows, grow its parent and move the siblings below it. Say which sections were moved.
- Do not restyle, move or delete other features' frames while doing this. If a change elsewhere is needed, say so and do only that.

## Step 7: Theme

New screens are built from what the file already has, so the copy stays consistent and a later theme change is one edit.

- **Colours:** bind every fill and stroke to a variable in the `AppColors` collection (names match `app_colors.dart`; there are also `material/…`, `overlay/…` and `tint/…` groups). No loose hex values.
- **A proposal with its own colours:** keep them in a variable group named after the feature, and tell the user where they differ from the app's colours.
- **Text:** use the text styles (`heading1`–`heading8` in Bold, SemiBold, Regular, and the body styles). Figtree stands in for the app font; Roboto only for raw Material text.
- **Parts:** use the components (Button with its styles, Checkbox, TopBar, the bottom bars, menus, map controls, icons). If a part repeats and has no component, consider making one.
- **Sizes:** 960×600 frame with a 24 px status bar. Home: top bar under the status bar, map from y 65, bottom bar at y 496 and 104 high. Settings: 250 px sidebar, 72 px header, content area 709×503. Buttons are 35 high and 100, 130, 160 or 200 wide.
- **Dialogs:** light grey card, radius 12, padding 40, 400–700 wide, centred in the app area over a barrier; bold title, description, then buttons.
- **Button colour and side follow the consequence:** dismiss with nothing lost is dark and left; create, save or proceed is green and right; delete or discard is red and right; aborting work in progress is red and left; a plain OK is dark and right.
- When a source design conflicts with these rules, follow the app's rules and report the difference instead of silently choosing.

## Step 8: Flow and animation

- **Link it in.** Add the links inside the feature, the entry link from wherever it is opened, and the exits back out. Give the feature a flow starting point named after it. A feature nobody can reach from the rest of the prototype is only half added, so if the entry point is unknown, ask or report it.
- **Standard links:** settings Close returns to Home, sidebar items open each menu's first screen, the Home settings icon opens Settings.
- **Timed steps:** loading states move on by themselves after about 1.5 s, snackbars after about 4 s.
- **Motion should match the app.** Page changes are instant (the routes use no transition). Dialogs fade in about 150 ms. Bottom-bar menus use Smart Animate, 220 ms, ease in-out; lists and panels that grow use 200–250 ms. For a feature that is in the code, read the real durations and curves there instead of assuming.
- **Loaders:** use instances of `Loader` or `ThreeDotLoading`; they play by themselves in a prototype.
- **New motion:** build it as an interactive component (variants chained with After delay and Smart Animate), or as two frames with matching layer names and Smart Animate. Keep layer names identical between the two states so Figma can match them.
- **State flow:** when a feature has many states, lay the frames out in the order they happen, left to right, one row per branch.

## Step 9: Updating an existing part

1. Find the folder and the part; if two could match, ask.
2. If the update is a new design and not a correction, settle the Jira issue first (Step 3).
3. List the frames that will change and how, and check which other features link into or out of them.
4. Change in place. Keep frame names, codes and links stable so references and prototype links survive.
5. If the change affects other features, update those screens too and say which.
6. If the user has left comments in Figma, read them with the comments tool and treat each as a requested change.

A shared part that is wrong everywhere (a slider, a divider, a button style) is fixed everywhere it appears, not only on the screen that was pointed at.

## Step 10: Features that are in the app: read the flow from the code

When the feature exists in the code, the code is the source, for `sync` and for any `add` or `update` that touches it. Read enough to be able to describe the flow before drawing anything:

- `lib/features/<feature>/presentation/`: screens, widgets and dialogs give the layouts; view models and their state classes or enums give the list of states and what moves between them.
- `lib/core/routing/`: how the feature is entered and left, and which page transition is used.
- `AGENTS/DNA/UI_SPEC.md`: the intended behaviour, including rules that are not obvious from the widgets (what is disabled when, what a dialog does on dismiss).
- `assets/translations/en-US.json`: the real strings. Never write button or dialog text from memory.
- `lib/core/widgets/` and `lib/core/theme/`: the shared widgets, sizes and colours the feature uses.
- Search for where the feature's routes, providers and keys are used elsewhere; those are its dependencies on other features.
- Animation widgets and durations in the feature's own files give the motion.

Then:

1. Write the flow down in a few lines for the user: entry points, the states in order, the dialogs and errors, the exits, and the other features it touches.
2. Compare with what is in the Figma folder: screens, strings, states, sizes, colours.
3. Build or correct the frames to match the code, and remove the "(proposal)" mark.
4. Ask for clearance on anything the code leaves open: a state that seems unreachable, a widget that is defined but unused, code and spec that disagree, behaviour that depends on data the robot reports. Say what was found and what the options are; build the rest meanwhile.
5. Report every difference found between the code, the spec and the earlier design, including typos in strings. Draw what the code does, and mention what the spec says.

## Step 11: Deleting

A `folder.delete "part"` command is the user's decision to delete, so do not ask again when the case is simple: exactly one part matches and no other feature links into it. Say in the triage line what is being removed, then remove it.

Stop and ask first when the part matches more than one thing, when other features link into the frames, when the whole folder would go, or when the part is still in the app's code (deleting it would make the copy untrue).

After deleting, repoint or remove links that pointed into the removed frames, remove the flow starting point if the folder is gone, and close the gap in the layout. Offer to move a whole folder to an "Archive" page instead when the user might want it back.

## Step 12: Moving

`folder.move "part" to otherfolder` is for a part that ended up in the wrong folder, or a feature that has grown big enough for a folder of its own.

- Move the frames themselves (do not rebuild them), so their prototype links keep working.
- If the target folder does not exist, treat it as a new folder: suggest a name and ask yes or no (Step 4) before moving.
- A part that moves into another feature's folder takes that folder's code prefix, with the next free numbers. Report the old and new code for each frame, since people may have the old ones written down. A whole folder moved inside another keeps its codes.
- Update what carries the location: flow starting point names, both folders' note frames, and the Feature index if there is one.
- Close the gap in the old folder and make room in the new one.
- Ask first when the part matches more than one thing, or when moving it would split a flow across two folders.

## Step 13: Review against the acceptance criteria

`folder.review` answers "is this done?". It changes nothing in Figma or Jira.

1. **Get the criteria.** Find the feature's Jira issue (folder name, note frame, or ask for the key) and read its acceptance criteria. Number them as they stand; do not reword them. If the issue has none, say so and ask whether to review against the Step 5 checklist instead.
2. **Check each criterion** against the Figma folder: is there a frame, state or link that shows it? If the feature is in the app, check each one against the code as well.
3. **Report a checklist**, one row per criterion:

   | # | Acceptance criterion | Figma | Code | Where |
   |---|---|---|---|---|
   | 1 | (as written in Jira) | ✅ fulfilled | ✅ fulfilled | `QT.03`, file path |
   | 2 | … | ⚠️ partly | ❌ differs | what is missing or different |

   Use "cannot tell" when a criterion cannot be judged from screens or code (performance, robot behaviour), instead of guessing. Leave the Code column out for a feature that is not in the app. Finish with the count: how many fulfilled out of how many.
4. **When the code differs from a criterion, ask.** For each such criterion, say what the criterion asks, what the code does, and ask: "Is it a decision not to follow this acceptance criterion?" with Yes and No as the choices. Put all of them in one round.
   - **Yes, a decision:** note it as a decision. The design follows the code, and the feature's note frame gets a line under "Decisions" with the criterion, what was decided and the date.
   - **No, not a decision:** it is a gap in the code. List it as open. This skill does not change code or the issue; say so, and offer to note the gap in the feature's note frame.
5. **When only the design differs from a criterion**, list it as not fulfilled and offer the `folder.update` that would fix it.
6. Offer to save the checklist in the feature's note frame, so the next reader sees the state without running the review again.

Never tick a criterion as fulfilled because it probably is. A review that is generous is worse than no review.

## Step 14: Figma link on the Jira issue

A Jira issue that points to its design saves everyone a search. An issue created in Step 3 gets the line from the start. For an issue that already existed, ask once after adding the feature, and after a `move` that changes where it lives: "Add the Figma link to FA-…?" with Yes and No. `folder.link` does the same on request.

On yes:

- Add one line at the very bottom of the issue's description, in exactly this form:

  `Figma design : <link>`

- The link points to the feature's folder on the Full app page: `https://www.figma.com/design/xVXVCxIz31Ok6jMLgMvITx/Flutter-App-design?node-id=` followed by the folder's node id with the colon written as a dash.
- Leave the rest of the description exactly as it is. Read the description first and write it back unchanged with the line added, in the same format it was read in.
- If a "Figma design :" line is already there, replace its link instead of adding a second line.
- Say what was added and to which issue.

If there is no Jira issue for the feature, do not ask.

## Step 15: Prototype branch

`folder.prototype` turns the folder's design into a working prototype in the app, so an idea can be tried on a tablet before anyone commits to building it properly. It can be run at any point and as often as needed: the first run creates the branch, later runs update it.

**Where it lives.** Prototypes are built in `tinymobilerobots/FlutterRobotApp-Prototypes`, never in the app repository. That repository's `CLAUDE.md` has a "Prototype mode" section. Read it at the start and follow it throughout: it is the authority on branches, commits, the `dev` flavor, data and what must not be touched, and it may have changed since this skill was written. If the working copy is not that repository (check `git remote get-url origin`), or nothing here can push to it, say so and stop. Do not build the prototype anywhere else.

**The branch.** One branch per folder, named `prototype/po-<name>`. `<name>` is the folder's name without marks like "(proposal)" or a Jira key, in lower case, with every run of characters other than a-z and 0-9 turned into one `-`. The folder "Measure tool" gives `prototype/po-measure-tool`.

1. Run `git fetch origin`, then look for the branch with `git ls-remote --heads origin prototype/po-<name>`.
2. **No branch yet:** start one the repository's way, by following its `/new_prototype` steps: the setup checks, the branch from `origin/staging`, and `PROTOTYPE.md`. Give `po` as the department, the folder's name as the prototype name, and the purpose from the folder's note frame as the goal, so the user is not asked what the design already says. Show the branch name before creating it.
3. **Branch exists:** switch to it and pull. Update it; never recreate or reset it, since other people's commits may be on it. If it has fallen behind staging, say so and ask before bringing staging in.

Never branch from anything but `origin/staging`, and never commit to, push to or merge into `main` or `staging`.

**What gets built.** Read the design before writing code, the same way Step 10 reads code before drawing:

- the folder's note frame, its frames by code, the prototype links that give the flow, the animation, the strings and the components
- build what the frames show: the screens, states and flow in the design, and nothing more. A gap in the design is a question to the user, not something to fill in.
- **On an update,** compare the design with what the branch already has and change only what differs: frames added, changed or removed since the last run. Say what changed.
- Keep a list in `PROTOTYPE.md` of the frame codes the prototype covers and the date of the run, so the next run can tell what is new.

**Rules that come from prototype mode.** The repository's file decides; these are the ones that matter most here:

- Commit in small steps with clear messages and push to the prototype branch only. Open no pull request and create no Jira issue for the prototype.
- Always use the `dev` flavor. Never build `prod`.
- The `dev` flavor talks to the live server, so save nothing new to the backend. Data the design needs that the app does not save today stays on the tablet or is faked in the UI, and is described in `PROTOTYPE.md`.
- Leave `AGENTS/`, `.github/`, the signing files and the version line alone.
- Follow the architecture, tech decisions and code quality files, so a prototype the app team adopts is close to mergeable. Where the design departs from the UI spec, record it in `PROTOTYPE.md`.
- Run the repository's checks before pushing.
- If a guard hook blocks a command, tell the user why and stop. Do not look for a way around it.

**When it is done,** report the branch name and whether it was created or updated, which frames are built, what is faked or left out and why, and the open questions. Write the branch name into the folder's note frame, so the design and its prototype point at each other. Offer the next steps without doing them: an APK through the repository's `/publish_prototype`, and the handover through `/handoff_prototype`.

## Step 16: Check and report

- Take a screenshot of every new or changed frame and look at it. A script that ran is not proof the frame looks right.
- Check that every prototype link on the page still points to an existing frame.
- Report with the outcome first, then:
  - what was added, changed, moved or removed, by folder and frame code
  - the prototype branch created or updated, when there is one
  - the Jira issue used or created, with its key
  - where it deviates from the source design or the code, and why
  - mismatches noticed in the source (numbers that disagree, missing states)
  - what is not linked or not built, and the open questions
  - how many frames were checked by screenshot, and that motion cannot be played back from here, so the user should press play once.

## Figma technique notes

These are the things that have cost time before.

- A write script is all-or-nothing: one thrown error undoes the whole script. Do a read-only look first, then keep each write script focused.
- Load fonts before changing any text.
- Build a variable-bound paint with the variable's own colour as its base colour. Re-binding a layer to the same variable with a different base colour leaves the old colour on screen.
- Paint opacity is ignored on variable-bound paints; use a variable that carries the alpha, or layer opacity.
- A cloned frame copies its prototype links and its flow-starting status. Clear the links on the clone and rewrite the page's flow starting points without duplicates.
- Nothing can be added inside a component instance, but text, properties and links on its layers can be overridden.
- Frames can be created anywhere and then moved into a section; set x and y again after moving.
- When rows get taller on a scrolled settings screen, restore the scroll position and the scrollbar afterwards.
- Images cannot be brought in from another file or uploaded; redraw them or leave a labelled placeholder and say so.