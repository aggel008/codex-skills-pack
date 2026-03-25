# Contributing

Thanks for contributing to `codex-skills-pack`.

## What This Repository Accepts

This repository is for reusable Codex skills that are:

- project-agnostic
- understandable to humans
- useful across many repos
- focused on real workflow improvement

Good additions include:

- new universal skills
- improvements to existing skill clarity
- better beginner-facing explanations
- stronger examples
- tighter references

## What Does Not Belong Here

Please do not add:

- project-specific knowledge
- company-specific instructions
- stack-specific assumptions presented as universal truth
- giant prompt dumps with no clear workflow
- vague “productivity” text that does not create a real output

## Skill Quality Bar

A good skill should make these things obvious:

- when to use it
- what problem it solves
- what output it creates
- what quality it adds

If a beginner cannot understand why a skill exists after reading the top of `SKILL.md`, it needs work.

## Suggested Skill Structure

Each skill folder should usually contain:

- `SKILL.md`
- `references/` for optional deeper material
- `agents/openai.yaml` for Codex UI metadata

## Writing Style

Prefer:

- short sentences
- plain language
- concrete examples
- practical outputs

Avoid:

- jargon-heavy explanations
- framework worship
- process for process's sake
- long abstract philosophy sections

## Before Opening A PR

Check:

1. Is this skill reusable across many projects?
2. Is the top of the skill understandable to a beginner?
3. Does the skill explain output, not just intent?
4. Are references only used for details, not for hiding the whole workflow?
5. Does the repository README still describe the pack accurately?

## Pull Request Guidance

Good PRs usually include:

- what changed
- why it improves the skill pack
- who it helps
- before/after examples when relevant
