# Stage: build — walk the built feature as a user

Read this together with `SKILL.md`. `§n` is a section of SKILL.md; `step n` is a step of this file.

The feature runs locally. All of SKILL.md applies; this file adds what to do during and after the walk of §4. If the topic has a design report, its findings are carried (§9, between stages).

Which steps each lens runs (default: all three lenses, so every step):

| Lens | Runs |
|---|---|
| `flow` | steps 1 and 4.1 (desktop) |
| `ux` | steps 1, 2, 4 (all passes), 5, 7, 8 |
| `ui` | steps 1, 2, 3, 4.1 and 4.3 (phone width), 6 |

In a whole-project check, steps 2–8 run on the core journeys (§8); skimmed journeys get only obvious problems noted.

## Step 1. Proof that you used it

A verdict comes only from steps you performed: typed, clicked, submitted, waited for the result. Before writing the report, check your own walk:

- every step that lands on a new page or state has its screenshot, or (screenshots not archived) the on-screen text quoted after the action;
- each journey reached its end point (§3), or the report and the summary line say "stopped at step n: <reason>", and no verdict covers the steps not walked;
- every finding carries its evidence (§7).

If the walk did not get past looking at pages (nothing typed, nothing submitted), the report's first line is `Incomplete: <what stopped the walk>`, and it gives no verdict and no scorecard.

## Step 2. First impression (before you analyse anything)

Screenshot the page each journey starts from. From the image alone, before reading its text closely or its DOM, write in the first person:

- "This page is for …"
- "The first three things my eye lands on are: 1 … 2 … 3 …" (name each element and where it is)
- "In one word: …"

If those three things are not what the user came for, that is a hierarchy finding.

## Step 3. Landed cold (every page of the journey)

Suppose you arrived on this page from a link, with no context. Can you tell at once:

1. which product this is,
2. which page this is,
3. what the main parts of the page are,
4. what you can do here,
5. where this page sits in the product, and how to get back?

Record one line per page: pass, or the numbers you could not answer. A page that fails 2 or 4 is a finding.

## Step 4. Three passes

1. **Desktop**: every goal, the walk of §4 with the lenses below.
2. **Keyboard only**: every goal's journey. Reach and operate every control with Tab, Shift+Tab, Enter, Space, arrows and Escape; never press Enter or Space on a control the safety boundary (§4) stops at. Focus is always visible, its order follows the reading order, Escape closes what opened, nothing traps focus, the form can be submitted.
3. **Phone width (about 390 px)**: the journey being checked (whole project: the first-run journeys; release: every core journey). Nothing scrolls sideways, nothing overlaps or is cut off, every control can be tapped with a thumb, the main action is reachable without hunting. Skip it only for a product used solely on desktop, and say so.

A pass you could not make is written as "not walked: <reason>".

## Step 5. How the product answers (UX lens, in addition to §6)

- Under about 1 s the result just appears; over 1 s something shows it is working; over 10 s it shows progress, what is happening, and whether the user may leave and come back.
- After every submit the page says plainly whether it worked; nobody should have to check a list to find out.
- A form reports a mistake next to the field, in words that say how to fix it, and never wipes what was typed.

## Step 6. UI lens — what the eye meets

Judge each screen of the journey by looking at it (and its screenshot), not by reading its styles. Measure only to back up what you see (§4, instruments). One finding per cause, listing the screens.

**What matters most is most visible**
- One main action per screen, and it is the most prominent control. Two controls competing for "the button" is a finding.
- The page's purpose is clear in the first screenful, without scrolling.
- Squint (or shrink the screenshot): the order in which things stand out is the order in which the user needs them.
- Nothing decorative is louder than the content.

**Layout says what belongs together**
- Related things are close, unrelated things are apart; a label sits nearer to its own field than to the next one.
- Edges line up; spacing repeats a few sizes, not a different gap every time.
- Nothing overlaps, is cut off, or leaves a hole where content failed to load.
- Lines of text are a comfortable length (about 45–75 characters); body text does not span the whole width of a wide screen.

**It can be read**
- Text is easy to read at its size: body text 16 px on reading pages, 14 px at least on dense app screens; anything under 12 px is a finding.
- Text against its background reaches 4.5:1 (3:1 for large text and for the outlines of controls).
- Headings step down in size in order; you can tell a heading from a label from body text without reading them.
- Meaning is never carried by colour alone (a red border also has a message).
- Long values (names, titles, numbers, a longer language) wrap or shorten cleanly, and the full value is still reachable.

**Controls look like what they do, and show their state**
- Clickable things look clickable; things that are not, do not.
- Every control shows keyboard focus; the main action and every destructive control also show hover, pressed, disabled and busy.
- Tap targets are at least 44 px on phone width.
- Every list and panel has a designed empty state (what this is, what to do first), a loading state shaped like the content, and an error state with a way out.
- Anything with no way back (delete, send, publish, pay) says exactly what will happen and offers a confirmation or an undo.

**The same thing looks the same**
- One kind of action has one look and one position across screens (the main button, cancel, delete, back).
- The same thing has the same name, icon and colour everywhere.
- The screen follows the project's own UI rules (§0) and uses its existing components; a look-alike made for this one screen is a finding.

**It looks finished, and like this product**
- No placeholder text, no raw keys or IDs, no untranslated strings, no broken images.
- Copy says something specific. "Welcome to …", "Get started", "Unlock the power of …" and a paragraph that only greets are filler: quote them.
- A screen that needs a paragraph of instructions is a flow finding, not a copy finding: fix what the instructions make up for.
- Count the secondary text on each screen (subtitles, captions, helper lines, descriptions under controls). Each one that fails the §5 rule (it carries nothing the user needs to decide or act) is listed in one finding per screen, with what the layout or flow should do instead. A screen that reads like a manual is at least P2.
- The template look is a P3 unless it hides the main action: every section centred, three identical cards in a row, an icon in a coloured circle on everything, purple-to-blue gradients, emoji used as bullets.

## Step 7. Goodwill along the journey

A user arrives with some patience; each step spends or earns it. Note, per journey, the steps where it moves, heaviest first:

- **Drains**: something the user wants is hidden (price, limits, contact); a pop-up, tour or sign-up wall before they have got anything that the task does not need yet; a correct entry refused for its format (spaces in a card number, a dash in a phone number); asked for information the task does not need; a careless-looking screen; a choice they cannot make without guessing.
- **Gains**: the main task is obvious on arrival; a mistake is caught and the fix is offered; costs and limits said up front; a step saved for them (a sensible default, a remembered choice, a direct link).

One line per step where it moved, no score. The heavy drains become findings; the gains go under "Keep".

## Step 8. Scorecard

Go through the ten usability heuristics (Nielsen) and mark each **holds**, **partly** or **fails**, citing the finding IDs behind a "partly" or "fails", or the step that shows it holds:

1. The system always shows what is going on
2. It speaks the user's language and matches how they think of the task
3. The user can undo, cancel and leave
4. The same words and actions mean the same thing everywhere
5. Mistakes are prevented before they happen
6. Options are visible; nothing has to be remembered from an earlier screen
7. Frequent users have a faster way
8. Nothing on the screen that the task does not need
9. Errors say what went wrong and how to recover
10. Help is there when needed, and short

No numbers and no total: one reviewer's scores drift from run to run and would read as progress that is not there. A "partly" or "fails" with no finding behind it is not allowed; one with a finding never replaces it. A heuristic that does not apply is marked n/a with the reason.

## Step 9. The report (build)

Folder `flow-check-<YYYY-MM-DD>-<topic>` (§7). The sections, in this order; a section whose step did not run is left out, and every report has the ones marked *always*:

1. User goals, Conditions (*always*)
2. Comparison table: carried or rechecked findings (§9), when there are any
3. First impression (step 2)
4. Landed cold (step 3)
5. Current flow (*always*)
6. Passes (step 4: one line per pass, walked or "not walked: <reason>")
7. Goodwill (step 7)
8. Findings (*always*)
9. People (§6)
10. Scorecard (step 8)
11. Proposed flow (*always*; with `ui` only, the current flow with the UI fixes applied, often unchanged)
12. Keep, One-sentence verdict (*always*)
