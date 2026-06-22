# Obsidian -> Codex -> GitHub -> Deploy -> Obsidian

## Overview

This workflow defines the operating loop for AI-assisted project delivery.

## 1. Obsidian

The session starts in the second brain.

Read:

- Dashboard.
- Project panel.
- Current status.
- Risks.
- Pending changes.
- Last session log.

## 2. Codex

Codex executes inside the selected mode.

It should:

- Respect scope.
- Avoid unrelated refactors.
- Detect sensitive data.
- Verify changes when possible.

## 3. GitHub

GitHub stores the code and public documentation history.

Before committing:

- Review `git status`.
- Review diffs.
- Exclude secrets and private data.
- Use a focused commit message.

## 4. Deploy

Deploy only when explicitly authorized.

Before deploying:

- Confirm branch and commit.
- Confirm environment variables.
- Confirm domain and target project.
- Confirm rollback path.

## 5. Obsidian

Close the loop by updating project memory.

Update:

- Session history.
- Current status.
- Next action.
- Decisions.
- Errors and solutions.
- Git and deploy state.
