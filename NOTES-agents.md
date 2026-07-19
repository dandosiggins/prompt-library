# How Custom Agents Work in VS Code / GitHub Copilot

## The core idea: the file IS the agent
A custom agent is just a Markdown file with the extension `.agent.md`,
saved in a folder Copilot watches. There is no hidden registration or
database. VS Code builds the agent picker list by scanning those folders —
one file = one agent in the list.
- Create the file → the agent exists
- Edit the file → the agent's behavior changes
- Delete the file → the agent is gone

## What's inside the file
Two parts:
1. **Frontmatter** (the block between --- lines at the top): the agent's
   name, a description of when it should be used ("Use when..."), and a
   whitelist of tools it's allowed to use (read, search, edit, execute).
   Restricting tools is the safety mechanism — an agent without the edit
   tool cannot change files, period.
2. **Body** (everything below): the agent's instructions, written in plain
   Markdown — its role, how it works, its rules, and what its output
   should look like.

## What /create-agent does
It's a guided authoring flow, not magic. You describe the agent you want
in plain English; the AI drafts the .agent.md file (frontmatter + rules);
it saves the file into the agents folder, named after the agent. The new
file appears as a proposed change (Keep/Undo) like any other edit.
You could create the exact same file by hand — the generator is just
faster and well-structured.

## Where the file lives = who gets the agent
- **`.github/agents/` inside a repo** → the agent travels with the project.
  Commit and push it, and everyone who clones the repo gets the agent
  in their picker automatically. (This is how a team shares agents.)
- **User profile location** → the agent is available to YOU in every
  project you open, but isn't shared with anyone.
If the same agent name exists in both, the repo version wins.

## Why this design is good news
Agents are just versioned text files: they can be reviewed in pull
requests, improved over time, copied between projects, and rebuilt from
scratch in minutes with a good description. Nothing about them is locked
in or mysterious.

# Agent Files: Naming and Display

## The pattern
The file `Inspector.agent.md` shows up in the agent picker as just
"Inspector." The `.agent.md` extension is plumbing — it's how VS Code
recognizes "this file is an agent" and includes it in the picker. Once
recognized, only the name is displayed. (Same idea as a browser showing
a page title instead of "index.html".)

## Where the display name really comes from
The `name:` line in the file's frontmatter is the true display name —
by convention it matches the filename, but if you edit `name: Inspector`
to `name: The Inspector`, the picker updates to show "The Inspector"
regardless of the filename.

## The same pattern across the .github folder
- `something.agent.md`  → an agent named "something" in the picker
- `something.prompt.md` → a slash command `/something` in chat
- `copilot-instructions.md` → no name shown; applies invisibly to
  every Copilot interaction in the repo

## Practical upshot
A team's agent roster is literally a folder of files: create
`planner.agent.md`, `builder.agent.md`, `security-reviewer.agent.md`
in `.github/agents/`, and the picker reads Planner / Builder /
Security Reviewer for everyone who clones the repo.

## Troubleshooting
If a newly created agent doesn't appear in the picker:
1. Check the dropdown that says "Agent" — that IS the picker.
2. Reload the window (Ctrl+Shift+P → "Developer: Reload Window")
   to force a rescan.
3. Or skip the picker: start the message with "Use the [name] agent
   for this:" — the description-based routing will find it.