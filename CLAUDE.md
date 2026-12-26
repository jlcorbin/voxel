# Claude Code Game Studios -- Game Studio Agent Architecture

Indie game development managed through 48 coordinated Claude Code subagents.
Each agent owns a specific domain, enforcing separation of concerns and quality.

## Technology Stack

- **Engine**: Unreal Engine 5.7
- **Language**: C++ (primary), Blueprint (gameplay prototyping)
- **Version Control**: Git with trunk-based development
- **Build System**: Unreal Build Tool (UBT)
- **Asset Pipeline**: Unreal Content Pipeline

> **Note**: Engine-specialist agents exist for Godot, Unity, and Unreal with
> dedicated sub-specialists. Use the set matching your engine.

## Project Structure

@.claude/docs/directory-structure.md

## Engine Version Reference

@docs/engine-reference/unreal/VERSION.md

## Technical Preferences

@.claude/docs/technical-preferences.md

## Coordination Rules

@.claude/docs/coordination-rules.md

## Collaboration Protocol

**Jason decides what gets built. Approved work then runs without stopping at every step.**

These rules (2026-12-25) win over `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md` and over any agent
file, skill or `.claude/docs` page that asks for approval before each write or commit, or that
names other models.

- **Design choices are Jason's.** Question -> Options -> Decision: ask only when the answer changes
  what gets built.
- **Asked-for work and approved plans run on their own.** Write files without asking for each one.
  An approved plan commits task by task, with explicit paths.
- **OK without asking:** making a branch, committing to it, pushing it and opening a pull request.
- **Ask Jason first:** merging, pushing to the main branch, force pushing, deleting, publishing or
  spending money. The blocked commands in `.claude/settings.json` stay blocked.
- **Work that is already uncommitted is Jason's.** Never commit, revert or reset it with yours.
- **Models and reviews** follow the model routing file: `E:\.claude\model-routing.md` on Puter,
  `C:\Users\jlcor\.claude\model-routing.md` on Puter2.

> **First session?** If the project has no engine configured and no game concept,
> run `/start` to begin the guided onboarding flow.

## Coding Standards

@.claude/docs/coding-standards.md

## Context Management

@.claude/docs/context-management.md
