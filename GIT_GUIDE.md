# OIROV Git Guide

This file explains the basic Git workflow for the `OIROV` team.

## Why We Use Git

Git helps the team:

- keep a full history of changes
- work without overwriting each other
- return to older versions when something breaks
- review work before using it in training or competition

## Basic Words

- `repository`: the project folder tracked by Git
- `commit`: a saved checkpoint with a message
- `branch`: an isolated line of work
- `main`: the stable branch
- `origin`: the GitHub remote repository
- `pull`: get updates from GitHub
- `push`: send your local commits to GitHub

## First Setup

Run these commands once on each machine:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## Daily Workflow

1. Open the project folder.
2. Pull the latest updates.
3. Create a new branch for your task.
4. Make small focused changes.
5. Check what changed.
6. Commit with a clear message.
7. Push the branch.
8. Merge only after review or lead approval.

## Core Commands

Get the latest changes:

```bash
git pull origin main
```

Create and switch to a branch:

```bash
git checkout -b feature/session-content
```

See changed files:

```bash
git status
```

See exact changes:

```bash
git diff
```

Stage files:

```bash
git add .
```

Create a commit:

```bash
git commit -m "Add software level 1 problem-solving sessions"
```

Push a new branch:

```bash
git push -u origin feature/session-content
```

## Branch Naming Rules

Use short clear names:

- `feature/software-level-2`
- `fix/readme-links`
- `docs/git-guide`
- `workshop/pool-debug-summary`

## Commit Message Rules

Good commit messages describe the real change.

Good examples:

- `Add OIROV git guide`
- `Create hardware level 3 reliability content`
- `Fix broken links in root README`

Bad examples:

- `update`
- `fix`
- `new changes`

## Team Rules

- Do not work directly on `main` unless the team lead says so.
- Pull before starting new work.
- Keep commits small and readable.
- Do not mix unrelated changes in one commit.
- Write commit messages in clear English.
- If you break something, say it early and fix it openly.

## Before You Push

Check these points:

- the right files were changed
- file names are clear
- links still work
- content is organized
- no random personal files were added

## If You Need To Undo Something

Unstage a file:

```bash
git restore --staged path/to/file
```

Discard local changes in one file:

```bash
git restore path/to/file
```

See previous commits:

```bash
git log --oneline
```

## Recommended OIROV Workflow

For content work:

- one branch per track or task
- one commit per logical unit
- merge only when the structure is clear

For competition season:

- protect `main`
- freeze major changes before the event
- allow only bug fixes and document updates near the deadline

## Final Note

Git is not only a tool for saving files.
It is part of engineering discipline.
If the team uses Git well, the project becomes easier to grow, review, and trust.
