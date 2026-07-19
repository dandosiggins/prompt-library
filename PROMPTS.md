# Prompt Library

## Explain an unfamiliar project
**Prompt:** Look at this project and explain to me, in simple terms, what it
does and how the files are organized. Assume I didn't write it.
**Produces:** Plain-language overview, file map, honest architecture assessment.
**Notes:** Agent mode with the folder open — it reads the files itself.
Read-only, so it's always safe to run.

## Small scoped edit
**Prompt:** Add a small footer at the bottom of the page that says
'[TEXT]' with the current year. Match the existing visual style of the app.
Don't change anything else.
**Produces:** A single proposed edit shown before it's applied.
**Notes:** The structure is the point — WHAT + WHERE + CONSTRAINTS
("match existing style", "don't change anything else") prevents scope creep.
Swap in any small change.

## Safe edit on a fragile file (show-first pattern)
**Prompt:** I want to [GOAL — e.g., add a small footer at the bottom of the
page that says 'X' with the current year, matching the app's existing visual
style]. Important context: this file contains [KNOWN DANGER ZONES — e.g.,
JavaScript template strings around lines 700+ that include literal </body>
and </html> text] — do NOT insert anything there. The change must go
[EXACT SAFE LOCATION — e.g., immediately before the REAL closing </body>
tag at the end of the file]. First, show me the exact code you would add
and the exact line number where you'd insert it — in chat only, changing
nothing. Wait for my approval.
**Produces:** A precise proposal in chat (code + insertion line), file
untouched, then a clean targeted edit after you reply "approved, apply it."
**Notes:** The same footer task that broke the app with a vague prompt
landed perfectly with this one. The recipe: GOAL + KNOWN DANGERS +
EXACT SAFE SPOT + SHOW-FIRST. Works on any fragile or unfamiliar file.