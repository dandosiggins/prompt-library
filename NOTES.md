# NOTES.md — My AI Agent Knowledge Base

*Everything I've learned about GitHub Copilot, agents, and the workflow around them — in my own working order. Started July 2026.*

---

## 1. The Big Picture

GitHub Copilot is a chat box inside the code editor that — unlike a normal
chat box — can open files, change them, and run commands, while I watch
and approve. Everything else ("agents," "modes," "custom agents") is just
variations on how much I let it do on its own.

The cockpit at the bottom of the chat box:
- **Mode picker** ("Agent") — how autonomous: Ask (answers only),
  Edit (scoped file edits), Agent (multi-step work: reads, edits,
  runs commands).
- **Model picker** ("Auto") — which AI brain. Auto picks per task.
- **Local** — works on my machine in the open folder (vs. cloud agents
  on GitHub's servers).
- **Approvals** — the safety leash: what it can do without asking me.

Key mechanic: **reading is free, doing needs approval.** Agents read
files silently, but running commands or editing shows me an
Allow/Skip or Keep/Undo checkpoint first. I am always the checkpoint.

---

## 2. How Custom Agents Work

### The file IS the agent
A custom agent is just a Markdown file ending in `.agent.md`, saved in
a folder Copilot watches. No hidden registration. The picker list is
built by scanning those folders — one file = one agent.
- Create the file → agent exists
- Edit the file → behavior changes
- Delete the file → agent gone

### What's inside
1. **Frontmatter** (between `---` lines at top): the agent's `name`,
   a "Use when..." description (drives automatic routing), and a
   tools whitelist (read, search, edit, execute). Restricting tools
   is the safety mechanism — no edit tool = cannot change files, period.
2. **Body**: plain-Markdown instructions — role, how it works, rules,
   output format.

### /create-agent
A guided authoring flow, not magic: I describe the agent in plain
English → the AI drafts the .agent.md → saves it into the agents
folder → it appears as a Keep/Undo proposal like any edit. I could
write the same file by hand; the generator is just faster.

### Where the file lives = who gets it
- `.github/agents/` inside a repo → travels with the project; everyone
  who clones gets the agent. (How teams share agents.)
- User profile location → available to ME in every project, shared
  with no one.
- Same name in both → the repo version wins.

### Naming and display
`Inspector.agent.md` shows in the picker as just "Inspector." The
extension is plumbing; the display name really comes from the
`name:` line in the frontmatter (filename is the fallback/convention).

Same pattern across the whole `.github` drawer:
- `something.agent.md`  → agent named "something" in the picker
- `something.prompt.md` → slash command `/something` in chat
- `copilot-instructions.md` → no name; applies invisibly to every
  Copilot interaction in the repo

### Troubleshooting a missing agent
1. The dropdown that says "Agent" IS the picker — check it.
2. Reload the window: Ctrl+Shift+P → "Developer: Reload Window"
   (forces a rescan of the agents folder).
3. Or skip the picker: start the message with "Use the [name] agent
   for this:" — description-based routing finds it.

---

## 3. The Safety System (checkpoints and judgment)

### Allow/Skip — command checkpoint
When an agent wants to run a terminal command, it pauses and shows the
exact command. My job: read it and judge. Read-only commands (git
status, Select-String searches, file listings, Test-Path) only LOOK —
always safe to Allow. I'm not approving blindly; I'm approving because
I read it.

### Keep/Undo and the diff — edit checkpoint
Proposed edits appear as a diff: green = added lines, red = removed.
Two beginner-proof checks before Keep:
1. **Size and location** — a footer request should be a small green
   patch near the bottom, not green/red scattered everywhere.
2. **Does it look like it belongs** — new lines should resemble the
   style of the lines around them.
Confined + consistent = Keep. Sprawling or alien = Undo, then tell it
what was wrong in plain English.

### Process control by sentence
I can control the agent's workflow, not just its output:
- "Show me the exact code and line number first — in chat, changing
  nothing. Wait for my approval."
- "Just report — don't change anything yet."
- "It's ok, don't move anything."
These always work. Cautious mode is available on demand, any day.

### The two-strike rule
If an agent goes sideways twice on the same task, a human takes over.
The third retry is the expensive one — in tokens and morale.

---

## 4. Writing Good Instructions

### Vague in, wreckage out; precise in, footer out
The same task can fail or succeed purely on prompt quality. The recipe
that works, especially on fragile files:

**GOAL + KNOWN DANGERS + EXACT SAFE SPOT + SHOW-FIRST**

Template:
"I want to [GOAL]. Important context: this file contains
[KNOWN DANGER ZONES] — do NOT insert anything there. The change must
go [EXACT SAFE LOCATION]. First, show me the exact code you would add
and the exact line number — in chat only, changing nothing. Wait for
my approval."

Proven: the footer that broke the app with a vague prompt landed
perfectly with this one. (This is also a mini AGENTS.md — project
gotchas handed to the agent before it works.)

### Good issues (hackathon skill)
WHAT + WHERE + CONSTRAINTS, with verifiable acceptance criteria
("returns 200 with JSON body," not "works well").

---

## 5. Debugging Lessons (earned the hard way)

### The three layers
The file on disk, the source the server delivered, and the rendered
page are THREE different things. When they disagree, check each layer:
1. **The file** — open it in the editor; Ctrl+End to inspect the end.
   The file is the truth.
2. **The served source** — Ctrl+U in the browser shows exactly what
   was delivered. Tools can modify what they serve!
3. **The rendered page** — just an interpretation of #2.

### Ctrl+F5, always
A normal refresh isn't always a real refresh. Browsers cache; a tab
can haunt me with its memory of an old broken version. Ctrl+F5 =
"forget everything, re-fetch."

### The Live Server incident
Live Server injects its own reload script into pages it serves, by
splicing at what it thinks is `</body>`. My single-file app contains
literal `</body></html>` text INSIDE JavaScript strings (the Word
export template) — Live Server spliced into the middle of my code and
"broke" an app whose file was perfectly healthy. Fix: don't use Live
Server on this app. Use `py -m http.server 8000` (serves files exactly
as-is) or plain file:// double-click.

### Single-file app fragility
Everything in one index.html = easy to run, fragile to edit. Giant
embedded strings containing HTML are boobytraps for insertion-point
mistakes. "Don't change anything else" earns its keep here.

### When lost: return to solid ground
Close the noise, then ask the agent for a status report:
"Check the file right now and tell me its current state — just
report, don't change anything." Then act on the answer. Never push
more buttons while confused.

### Browsers end scripts at the first literal </script>
...even inside a JavaScript string (must be escaped as `<\/script>`).
This theory turned out NOT to be my bug — but testing and discarding
a plausible theory with evidence is the method working, not failing.

### Windows: python vs py
If `python` says "not found / Microsoft Store," try `py` — the Windows
Python launcher. `py -m http.server 8000` → browse to
`127.0.0.1:8000/index.html`. Ctrl+C stops the server.

---

## 6. Git Essentials (my working set)

### The three stages
1. **My folder** — where edits land. Nothing leaves on its own.
2. **A commit** — sealed snapshot with my message (Commit button).
3. **GitHub** — only when I push (Sync Changes).
Nothing moves between stages without my click. There is no race to
"check before it uploads."

### Staging
Git's two-step save: stage (put changes in the box) then commit (seal
it with a message). With one file it's ceremony — the "stage all and
commit directly?" prompt is a safe Yes/Always.

### Commit messages matter
"Footer added" tells a story; thirty "Update index.html"s don't.
Judges (and future me) read the log. Small commits, meaningful
messages.

### Repos and OneDrive don't mix
Keep repos OUT of OneDrive (use C:\Projects\). OneDrive sync can
leave ghost folders / empty shells with broken .git remnants.

### Verify = run the thing
The habit: agent edits → look at the diff → run the app with my own
eyes → only then commit. "Verified means executed."

---

## 7. Prompt Libraries: Three Tiers

### Tier 1 — Personal library (cross-project)
My prompt-library repo. My professional notebook — patterns and
lessons that travel with me. Optimizes for REUSE. Project details in
entries are worked examples; the lesson is the payload.

### Tier 2 — Project log (lives in the project's repo)
A PROMPTS.md inside a specific project recording what was used on
THAT project. This is the hackathon "Echo" deliverable — evidence of
process. Optimizes for EVIDENCE.

### Tier 3 — Executable prompt
A constantly-used prompt gets promoted to
`.github/prompts/name.prompt.md` in that repo — runnable as /name.
Notes → log → executable, as a prompt matures.

### Rule of thumb
- Reusable anywhere        → personal library
- Record of project work   → that project's PROMPTS.md
- Run-it-constantly prompt → promote to .prompt.md

### The constant
The habit is identical everywhere: "it worked → write it down
IMMEDIATELY." Only the address changes.

---

## 8. The Inspector (my first custom agent)

Built via /create-agent: a read-only investigator at
`.github/agents/Inspector.agent.md`. Investigates and reports, never
edits; plain-language findings with line citations; ends with a
verdict + next steps.

### Maiden case: the Supabase key audit
Aimed it at hardcoded credentials in index.html. It classified the
key as anon (public-by-design) from in-file evidence, mapped every
CRUD path, noticed the app has no login flow — and correctly refused
to declare safety from code alone: "safety depends entirely on RLS
and policy configuration."

### Lessons
- The .agent.md constraints HELD — read-only stayed read-only through
  the whole investigation. The file worked as configured.
- Good agents say "verify X" instead of guessing when the answer
  lives outside the code (config, dashboards).
- The full hackathon motion = spawn a specialist → aim at a concern →
  receive structured report → human decides.

### Follow-up owed
Supabase dashboard: verify RLS is enabled on `episodes` and `tracker`,
and audit what the `anon` role may do (SELECT/INSERT/UPDATE/DELETE).
App has no login → anon writes are probably open → my decision to
make with eyes open.

---

## 9. Token Economy

Agent work consumes premium requests/credits (visible counter in
responses). Habits:
- Fewer, larger, well-specified tasks beat many vague ones.
- Don't ask an agent what a doc or teammate answers in 30 seconds.
- Two strikes → human takes it.
- Check the meter after each session to learn what things cost.
(At the hackathon, "methodical AI token management" is a JUDGED
objective — track it and report the number in the debrief.)

---

## 10. The Meta-Lesson

Confidence didn't come from reading — it came from things going
sideways and handling them: an edit that broke the app, caught before
committing; a phantom cache; a serving tool caught red-handed via
Ctrl+U; an agent's report graded against my own knowledge. The safety
nets (diff, checkpoints, git stages, browser verify) exist so that
mistakes are cheap. Trust the nets, verify everything, write it down.