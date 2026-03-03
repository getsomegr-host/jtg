# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working on this repository.

## Project Overview

**Repository:** `jtg`
**Owner:** getsomegr-host
**Status:** Newly initialized — no source code, build system, or tooling is configured yet.

This is a blank project repository created on March 2, 2026. As the project grows, update this file to reflect the actual stack and conventions in use.

## Current Repository State

```
jtg/
├── CLAUDE.md       ← This file
└── README.md       ← Project title only
```

There is currently no source code, configuration, tests, CI/CD, or build tooling.

## Git Workflow

- The primary branch is `master`.
- AI assistant sessions work on branches prefixed with `claude/`, e.g. `claude/<task-id>`.
- Commit messages should be clear and imperative (e.g. "Add user authentication", "Fix config loading bug").
- Push with: `git push -u origin <branch-name>`

## Development Conventions (to be filled in)

Once the project's language and framework are chosen, document here:

- **Language / Runtime:** TBD
- **Package manager:** TBD
- **Build command:** TBD
- **Test command:** TBD
- **Lint / format command:** TBD

## Key Principles for AI Assistants

- **Read before editing.** Always read a file before modifying it.
- **Minimal changes.** Only make changes directly related to the task. Do not refactor surrounding code, add docstrings, or clean up unrelated areas.
- **No speculative abstractions.** Don't create helpers, utilities, or abstractions for one-time operations.
- **No error handling for impossible scenarios.** Only validate at real system boundaries (user input, external APIs).
- **Avoid backwards-compatibility hacks.** If something is unused, delete it rather than keeping it around with comments.
- **Commit and push when done.** After completing an implementation task, commit with a descriptive message and push to the working branch.

## Updating This File

When the project evolves, update this file to reflect:
1. The actual tech stack and versions in use
2. How to install dependencies and set up a local environment
3. How to run tests and what passing looks like
4. Any required environment variables (use `.env.example` for reference)
5. CI/CD pipeline details
6. Code style and linting rules
7. Architecture decisions and key conventions
