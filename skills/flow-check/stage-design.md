# Stage: design — check a plan before any code

Read this together with `SKILL.md`. `§n` is a section of SKILL.md; `step n` is a step of this file.

Nothing is built yet, so there is nothing to walk. You check what is on paper: the plan, spec, step list, wording table, mockups or wireframes. All of SKILL.md applies except two parts: §4 only for step 2's baseline walk (its counting rules always apply), and §8 not at all (`all design` checks each chosen plan in its own report, §1).

A flow problem found on paper costs a paragraph to fix; the same problem found after the build costs the build.

## Step 1. What you were given

List every file and image you read, with its path, and what each one states: the steps, the wording, the layout, the states. Read mockups as images; do not judge a layout from its file name or a description of it.

To learn what the product already has (step 4's reuse check), you may read the feature list, earlier reports, the product's text strings and the names of its screens and components. Use them to know what exists, never to judge how the flow will feel.

If the material states no steps at all (a sentence, an idea, a title), do not invent a flow to review. Give the verdict "Not checkable yet" (step 7) and list what the plan has to state first: where the user starts, each action, each screen, the text on each control, what happens when it fails.

## Step 2. The numbers to beat

Take "now" from the first of these that exists:
1. The flow table of an earlier build report on the same feature (§9, between stages): cite its folder and conditions.
2. A walk of the existing flow, if the plan changes something that already runs: §4, flow lens only. If the app cannot be started, use 3 and say why.
3. The plan's own description of what exists today, marked "not measured".
4. For something new: "new".

## Step 3. Rebuild the flow from the plan

Write the planned flow as the §7 step table, counting by §4's rules, using the plan's own labels.

Where the plan does not say what happens, do not fill the gap silently. Sort each gap:

- **Finding** (evidence `not stated`): the user meets a problem whichever way the builder guesses, or the likely guess is the wrong one. It gets a fix and a "Done when", like any finding.
- **Open question**: a fact only the plan's author can supply (a number, a default, a name, where the entry point is), where several answers would work.

```
OQ-01 | Step #, <screen>: <what the plan does not say>
- Why it matters: what the builder would have to guess, and what the user would meet if they guess wrong
- Changes the flow: yes | no
- Suggested answer: the shortest version that reaches the goal
```

## Step 4. The lenses on paper

Each lens produces findings; none is written up on its own.

- **Flow** (§5): the four questions on every planned step. This is where a design check earns most: say which steps the plan can drop, merge, default or postpone, and write the shorter flow.
- **UX** (§6): read the plan's wording as a first-time user who sees only that text, and answer the four questions per step. Then the two or three people of §6.
- **UI** (only when there is a mockup or a layout description; otherwise write "no layout to check"):
  - Each screen has one main action, and it is the most visible thing on it.
  - What the user needs in order to decide (price, limit, what will be sent or deleted) is on the screen where they decide, not behind a hover, a link or a later step.
  - The layout at phone width is stated, not left as "stacks on mobile".
- **Reuse** (always, layout or not): if the product already has a screen, list, form or panel for the same job or the same data, the plan uses it and adds only what is new. Name the existing one. A second, simpler copy of something that exists is a finding (and usually breaks the project's own rules, §0).

## Step 5. The states the plan must cover

Fill this table for every planned screen or step (in a conversational product, every step) that can end in more than one way. Each cell holds what the plan says, "not stated", or "n/a".

| Screen / step | First use, nothing there yet | While waiting (how long, what is shown) | Each way it can fail, and what the user is told to do | Success: how the user knows | Left half-way (back, refresh, closed tab, session ended, clicked twice) | Limits (very long text, zero items, hundreds of items, a longer language, phone width) |

A "not stated" the user would actually meet is a finding; group the ones with one cause. Plans that describe only the happy path are the commonest design-stage finding: make that one finding listing every screen affected, not one finding per cell.

## Step 6. Wording, cost and no way back

- **Wording**: read every label, button, heading, message, empty-state and error text the plan names. List only the texts with a problem, and above the table write "N texts read, M with a problem".

  `| Where | Planned text | What a first-time user would take it to mean | Better |`

  Check: the user's words, not the system's; a button says what happens when it is pressed; an error says how to fix it; the same thing has the same name on every screen; no sentence that undercuts the product ("this may not work"); no secondary label or description that the layout or the flow could make unnecessary (§5) — for each, "Better" says what the screen does instead, or "remove".
- **Cost**: anything that spends the user's money or credits shows the amount before the action, and says what is charged when it fails.
- **No way back**: delete, send, publish, pay. The plan states the confirmation or the undo, and its exact text.

## Step 7. The report (design)

Folder `…-<topic>-design` (§7). No screenshots folder unless step 2 walked the existing flow.

Use the §7 format with these changes:

- After "User goals": `## What was checked` (step 1's list).
- "Conditions" only for numbers taken from a walk or a report (step 2).
- "Current flow" becomes `## Planned flow` (step 3's table), with step 2's numbers above it.
- A finding's "Where" is the plan's file and section; its evidence is `quoted`, `not stated` or `inferred` (§7).
- "Done when" is checkable in a browser once the feature is built: the build check accepts against it word for word. A finding about the plan contradicting itself is done when the plan reads one way.
- After "Findings": `## People` (§6), `## Open questions`, `## States` (step 5), `## Wording` (step 6).
- "Proposed flow": the planned flow after your fixes, with `now → planned → proposed` counts.
- The verdict is one of:
  - **Ready to build**: no P0 or P1, and no open question with "Changes the flow: yes".
  - **Fix the plan first**: the IDs that must be settled before building.
  - **Not checkable yet**: what the plan has to state first.

The chat summary (§7) leads with the verdict, then `now → planned → proposed`, the P0/P1 lines, and the open questions that change the flow, one line each.

## Step 8. Recheck of a plan

After the plan is revised: read the new version against the earlier design report, mark each finding and open question as in §9 step 3, and give the verdict again. Repeat until it is "Ready to build".
