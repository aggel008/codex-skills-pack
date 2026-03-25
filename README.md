# Codex Skills Pack

Reusable workflow skills for Codex.

This repository is a portable skills pack for people who build software with Codex and want more structure, clearer outputs, and fewer low-quality iterations.

## Quick Start

Copy any skill folder from this repository into your local Codex skills directory:

- `~/.codex/skills/`

Then use the skill by name in your prompt, for example:

- `$project-knowledge`
- `$project-status`
- `$user-spec-planning`
- `$code-reviewing`

You do not need to use every skill. Start with one that solves the problem you have right now.

These skills are:

- project-agnostic
- stack-agnostic
- useful across many repos
- written in plain language first

They are not tied to one project, one framework, or one programming language.

## How To Think About These Skills

A skill is not extra documentation.

A skill is a reusable work pattern:

- when to use it
- what problem it solves
- what output it should produce
- what quality checks it should apply

Good skills reduce vague work.

They help Codex turn:

- messy repos into clear project docs
- vague ideas into clear specs
- coding into reviewable execution
- plausible plans into reality-checked plans

## What You Get

With this pack, Codex gets reusable workflows for:

- documenting a codebase
- writing project status snapshots
- clarifying feature requirements
- planning implementation
- reviewing code changes
- checking plans against the real repo
- splitting large tasks into parallel work

This is useful when you do not want to reinvent your prompting style on every task.

## Why This Exists

Most people using coding agents fall into one of two traps:

- they prompt from scratch every time
- they invent process that is too vague to repeat

This pack exists to give Codex reusable patterns that stay understandable to a human.

The focus is practical:

- clearer planning
- clearer documentation
- better reviews
- fewer fake assumptions

## Who This Is For

This pack is useful if you are:

- a beginner coder who wants more structure
- an indie builder working across many different repos
- a solo developer using Codex as a serious work assistant
- someone who wants repeatable quality, not one-off prompting

It is especially useful for beginners because each skill explains:

- what problem it solves
- when to use it
- what output to expect
- why it is worth using

## Current Skills

### `project-knowledge`

Use this to create a small knowledge base for any project.

It helps answer:

- what is this project
- how is it built
- how does it run
- where are the important moving parts

Typical result:

- `docs/project_knowledge/project.md`
- `docs/project_knowledge/architecture.md`
- `docs/project_knowledge/patterns.md`
- `docs/project_knowledge/deployment.md`

### `project-status`

Use this to generate a current-state snapshot of a project.

It helps answer:

- what already works
- what is still broken or unfinished
- what changed recently
- what should happen next

Typical result:

- `docs/project_status_YYYY-MM-DD.md`

### `compound-delivery`

Use this when work is large and should be split into parallel parts.

It helps answer:

- what should be done locally
- what can be delegated
- how to avoid one long confused execution path

Typical result:

- a short execution plan
- parallel work split into bounded parts
- clearer ownership and verification

### `user-spec-planning`

Use this before coding when the request is still vague.

It helps answer:

- what exactly should be built
- what is in scope
- what counts as done

Typical result:

- `work/<feature>/user-spec.md`

### `tech-spec-planning`

Use this after the feature idea is clear but before coding starts.

It helps answer:

- how the feature should be built
- what files and systems are involved
- what risks and tests matter

Typical result:

- `work/<feature>/tech-spec.md`

### `code-reviewing`

Use this after code changes are made.

It helps answer:

- what can break
- what is weak
- what tests are missing
- what assumptions are wrong

Typical result:

- structured review findings with severity, impact, and suggested fixes

### `skeptic`

Use this to check if a plan or review really matches the repo.

It helps answer:

- does this file exist
- is that function real
- is this dependency actually present
- is this plan grounded in the codebase

Typical result:

- a reality-check report that catches invented files, APIs, or assumptions

## Suggested First Use

If you cloned this pack and want one quick win, start with:

1. `project-knowledge` on a repo with weak docs
2. `project-status` to get a current-state snapshot
3. `code-reviewing` on a real diff

That gives the fastest proof that the pack is useful.

## Suggested Order For Beginners

If you are just starting, use them in this order:

1. `project-knowledge`
2. `project-status`
3. `user-spec-planning`
4. `tech-spec-planning`
5. `code-reviewing`
6. `skeptic`
7. `compound-delivery`

Reason:

- first understand the project
- then understand its current state
- then plan work
- then review work
- then scale up to larger delegated workflows

## Repository Layout

Each skill lives in its own folder:

- `SKILL.md` contains the main instructions
- `references/` contains optional deeper guidance
- `agents/openai.yaml` contains UI metadata for Codex

## License

MIT

## Philosophy

This pack is based on a simple idea:

Codex works better when reusable quality patterns live outside one-off prompts.

The goal is not more process for its own sake.

The goal is:

- less confusion
- less rework
- better planning
- stronger review
- more reliable execution
