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