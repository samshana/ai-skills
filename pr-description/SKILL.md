---
name: pr-description
description: Generate a Pull Request (PR) or Merge Request (MR) description from the current branch and git changes. Use this skill when the user asks to write a PR description, MR description, merge request summary, or review summary. Derive the Jira task key from the current branch name when present.
user-invocable: true
---

# PR / MR Description Generator

Your job is to inspect the current branch and git changes, then generate a clear, reviewer-friendly PR or MR description.

---

## Step 1: Inspect branch and changes

Run the following commands:

```bash
git branch --show-current
git status
```

Determine the base branch for comparison.

Use the following logic:

1. If `origin/main` exists, use it as the base branch.
2. Otherwise if `origin/master` exists, use that.
3. If neither exists, fall back to inspecting staged or working tree changes.

Preferred commands:

```bash
git diff origin/main...HEAD
```

or

```bash
git diff origin/master...HEAD
```

If base branch comparison cannot be determined:

```bash
git diff --cached
git diff
```

Focus on understanding:

* what the main change is
* why the change was made
* what modules or components were affected
* any behavioral changes
* validation, retry, parsing, or error-handling changes

---

## Step 2: Derive the Jira task

Extract a Jira-style task key from the current branch name.

Common format:

```
IB-12345
```

Examples:

| Branch Name                    | Derived Task |
| ------------------------------ | ------------ |
| `IB-55149-json-validation-fix` | `IB-55149`   |
| `feature/IB-55149-client-fix`  | `IB-55149`   |
| `bugfix/ib-55149-retry-loop`   | `IB-55149`   |

If a task key is detected, generate the Jira link:

```
[IB-55149](https://intelligencebank.atlassian.net/browse/IB-55149)
```

If no Jira key exists, omit this section.

---

## Step 3: Generate the PR / MR description

Use the following structure:

```markdown
[JIRA_LINK_IF_PRESENT]

### Summary

Short explanation of what this PR does and why it matters.

---

## What’s Included

### Main Change

Describe the primary implementation change clearly.

Include short code or payload snippets if helpful.

Explain:
- what changed
- why it changed
- where the change occurs


---

## Why This Is Needed

Explain the underlying issue, inconsistency, or failure mode that motivated this change.

Examples may include:

- inconsistent provider responses
- validation failures
- retry loops
- schema mismatches
- error-handling improvements

---

## Impact

Describe the impact of the change:

- reliability improvements
- validation behavior changes
- retry behavior adjustments
- performance effects
- operational risk

If there are no breaking changes, explicitly state:

No breaking changes expected.
```

---

## Writing Rules

When writing the PR description:
* Make it concise
* Explain **why**, not just what changed.
* Group related changes logically.
* Prefer reviewer-friendly explanations.
* Mention exact function, module, or class names when useful.
* Do not invent behavior not supported by the diff.
* If the diff contains unrelated changes, mention that the branch contains multiple concerns.
* If validation, retry logic, or structured output handling changed, highlight the behavior change clearly.

---

## Output Requirements

The final output **must be in Markdown format**.

Always return the PR/MR description as a Markdown document that can be directly pasted into GitHub, GitLab, or Bitbucket.

Ensure:

* proper Markdown headings
* code blocks where appropriate
* clean formatting
* concise but clear explanations

Do not include additional commentary outside the PR description.
