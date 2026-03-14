---
name: conventional-commit
description: Generate a Conventional Commit message from current git changes. Use this skill whenever the user wants to commit, write a commit message, stage changes, or asks what kind of commit to make — even if they don't say "conventional commit" explicitly. Additionally, trigger when the user says "cc", "commit-msg", or asks for a git commit message.
---

# Conventional Commit Generator

Your job is to inspect the current git changes and produce a well-formed Conventional Commit message.

## Step 1: Inspect the changes

Run:

git status
git diff --cached

Prefer staged changes (`git diff --cached`) since they represent what will be committed.

If no staged changes exist, run:

git diff

Understand what changed and why.

## Step 2: Identify the primary intent

Determine the single most important change. Focus on the main purpose of the diff.

## Step 3: Choose the commit type

Select one:

feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert

If unsure between feat and refactor:
- use feat if a new capability is introduced

If only tests changed, prefer `test`.

## Step 4: Determine the scope (optional)

Use a scope when helpful.

Prefer scopes derived from:
- module
- package
- subsystem

Examples:

api, cli, parser, auth, config, tests

Omit scope if the change affects the whole project.

## Step 5: Write the message

Format:

type(scope): short description

Optional body explaining *why*, not what.

Rules:

- imperative mood: add, fix, update
- under 72 characters
- no trailing period
- lowercase after colon
- avoid vague phrases

Do not restate the diff in the body.

If the change introduces a breaking change:

feat(api)!: change response format

or include:

BREAKING CHANGE: explanation

## Step 6: Output

Always present the commit message in a code block.

Example:

fix(parser): handle empty OCR output

Prevent parser crash when OCR result contains only whitespace.

If the user wants to run the commit, suggest:

git commit -m "type(scope): description"