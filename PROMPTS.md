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