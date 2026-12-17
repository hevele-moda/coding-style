---
name: fix-bug
description: Fix a bug end to end. Gather evidence, find the cause, reproduce it, fix and verify it, then commit, open the PR and handle review comments until it is ready to merge. Use when asked to fix, investigate or debug a bug or ticket.
argument-hint: <ticket key, link or bug description>
---

# Fix a bug

Bug: $ARGUMENTS

Work through the steps in order. Step 6 is a gate: wait for the user's explicit approval before going on.

## 1. Analyze

Gather every piece of evidence you can before deciding anything.

- **The report:** read the ticket with its comments, linked tickets, screenshots and threads.
- **What happened:** logs, error trackers, traces, and the affected records in the database, around the time of the report.
- **What changed:** recent commits and deploys that touch the area (`git log`), and config or data changes.
- **The code:** read the whole path the failing request takes, not just the line that throws.

Then form a hypothesis: what causes the bug, and the exact sequence of events that triggers it. Note the evidence for and against it. With several candidates, test the cheapest to rule out first. When the evidence runs out, tell the user what you know and ask rather than guess.

## 2. Reproduce

Prove the hypothesis by making the bug happen.

- Prefer a failing automated test. It becomes the regression test.
- Otherwise reproduce it locally, then on staging.
- If only production shows it, only read there: logs, queries, pages. Never write data, change config, or place test orders in production.
- Write down exactly how you reproduced it, so you can repeat it in step 4.

If you can't reproduce it, tell the user what you tried and ask how to go on. Don't fix it blind.

## 3. Fix

- Load the `coding-style` skill and read the guides that apply, before writing any code.
- Fix the cause, not the symptom, with the smallest change that does it.
- Keep the reproducing test, or add one if you reproduced the bug by hand.

## 4. Verify

- Repeat the reproduction from step 2, and confirm the bug is gone.
- Run the related tests, linters and type checks.
- Check that nearby behavior still works.

## 5. Commit and push

Steps 5 to 8 follow [shipping.md](../implement-feature/references/shipping.md).

Review the diff against the coding-style guides, then commit and push.

## 6. Open the PR (gate)

Ask the user to review the commit. Once they approve, open the PR. The description says in plain words what caused the bug and how the PR fixes it.

## 7. Handle review comments

Watch the PR and handle each review comment as it comes in, until none is unresolved.

## 8. Merge and verify

Ask the user to merge and deploy, then ask whether any final verification is needed.
