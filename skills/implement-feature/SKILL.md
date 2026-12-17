---
name: implement-feature
description: Implement a feature end to end. Analyze it, plan it with the user, build and verify it, then commit, open the PR and handle review comments until it is ready to merge. Use when asked to implement, build or add a feature or ticket.
argument-hint: <ticket key, link or feature description>
---

# Implement a feature

Feature: $ARGUMENTS

Work through the steps in order. Steps 3, 6 and 8 are gates: wait for the user's explicit approval before going on. When a step shows you were wrong about an earlier one, say so and go back.

## 1. Analyze

Get the full picture before you decide anything.

- **The request:** read the ticket with its comments, linked tickets, designs, docs and threads. Use whatever tools you have, such as Jira, GitHub, Figma or Slack.
- **The code:** find every place the feature touches, and read the whole surrounding code, not just matching lines. Find a similar feature already built and copy its approach. Read the repo's `AGENTS.md` or `CLAUDE.md`.
- **The data:** check how the real data looks where it matters, in a local or staging database, logs, or an API response.
- **The gaps:** when something stays unclear, ask the user rather than guess.

Then work out the solution: the smallest change that fully meets the request. No options, flags or fallbacks for needs nobody has yet. Note the risks and open questions.

## 2. Write the plan

Write the plan to a Markdown file the user can open and comment on, such as a gitignored `tmp/<ticket>-plan.md` in the repo. Ask where if there is no obvious place.

People don't read long documents. Keep the plan as short as you can, and make it clear enough for a junior engineer:

- Short sections, with headings.
- Bullets of one or two lines, no paragraph over three lines.
- Plain words. Explain any term a newcomer would not know.
- Link files rather than pasting code. Add a snippet only where it shows an interface faster than words.
- Link the ticket, the files, and any docs or PRs you mention, so the user can click through.

Use this outline, and drop any section that would be empty:

```markdown
# [<TICKET>](ticket link): <title>

## Goal
One or two sentences: what changes for whom.

## Changes
- `path/to/file`: what changes and why.

## Not doing
- What is out of scope, and why.

## How we'll verify
- Tests, and how the user can see it working.

## Risks
- One line each.

## Open questions
- Decisions the user needs to make.
```

## 3. Review the plan (gate)

Give the user the file path and ask them to review it. They may comment in chat or inside the file.

- Address every comment: update the plan, answer the question, or ask back.
- Remove comments from the file once they are resolved.
- Summarize what changed in a few lines.

Repeat until the user approves. Write no code before that.

## 4. Implement

- Load the `coding-style` skill and read the guides that apply, before writing any code.
- Follow the approved plan. If it turns out to be wrong, stop and tell the user rather than quietly doing something else.
- Add or update tests for the new behavior.

## 5. Verify and hand over

- Run the relevant tests, linters and type checks, and fix what fails.
- Check the feature in the running app, not only in tests:
  - **UI:** run the app and drive it with Playwright. Compare it with the design, try the edge cases, and check the console for errors. Leave the browser open on the feature so the user can look at it.
  - **Everything else:** work out the quickest way for the user to see it, such as a command to run, a request to send, a page on staging, or sample output. Run it yourself first.
- Hand over in a few lines: what changed, how you verified it, and how they can review it.

## 6. Resolve feedback (gate)

Fix what the user raises, verify again, and report back. Repeat until they approve.

## 7. Final review, commit and push

- Re-read the coding-style guides, and review the whole diff against them. Fix anything that breaks a rule.
- Delete leftovers: debug output, unused code, stray files.
- Commit and push following [shipping.md](references/shipping.md).

Steps 8 to 10 also follow [shipping.md](references/shipping.md).

## 8. Open the PR (gate)

Ask the user to review the commit. Once they approve, open the PR, or one per repo, with screenshots for UI changes.

## 9. Handle review comments

Watch the PR and handle each review comment as it comes in, until none is unresolved.

## 10. Merge and verify

Ask the user to merge and deploy, then ask whether any final verification is needed.
