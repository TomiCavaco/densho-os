# DENSHO OS

DENSHO OS is an operating system for project work with AI agents.

It defines how to capture context, make decisions, execute technical work, review risk, commit safely, deploy intentionally, and update the project memory so the next session can start from truth instead of guesswork.

## Current Version

v3.0.0

## Core Idea

If a project is not documented in the second brain, the project does not exist.

DENSHO OS treats documentation as operational infrastructure. The goal is not to create more notes. The goal is to make work restartable, auditable, and safe.

## The 95% Rule

95% of questions asked to an AI coding agent should be answerable by reading the second brain first.

If the agent has to ask something that should already be known, the system is missing a note, a decision record, or an updated project state.

## Base Stack

- Obsidian: documentation, decisions, project memory.
- GitHub: source code and version history.
- Vercel: frontends and landing pages.
- Supabase, Neon, Railway, or Render: data and backend services.
- Codex: technical execution.
- ChatGPT: strategy, architecture, review, and direction.

## Official Modes

- Project Mode: code only.
- Second Brain Mode: documentation only.
- Hybrid Mode: read the second brain, work on the project, update the second brain.
- Audit Mode: analyze only, change nothing.

## Repository Structure

- `docs/system`: principles, modes, and source-of-truth rules.
- `docs/architecture`: architecture notes and reference patterns.
- `docs/workflows`: repeatable operating workflows.
- `docs/decisions`: public decision records.
- `prompts`: reusable agent prompts.
- `checklists`: operational checklists.
- `templates`: reusable note templates.
- `examples`: sanitized examples.
- `ai`: guidance for AI collaborators.

## Start Here

1. Read `docs/system/core-principles.md`.
2. Pick an official mode from `docs/system/official-modes.md`.
3. Use the matching prompt from `prompts/`.
4. Run the relevant checklist from `checklists/`.
5. Close the session with updated documentation.

## License

MIT.
