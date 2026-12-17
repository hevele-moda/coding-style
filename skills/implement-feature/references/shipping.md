# Shipping: commit, PR, review, merge

Shared by `implement-feature` and `fix-bug`. Each step that says "ask" waits for the user's explicit approval.

## Commit and push

- **Branch:** the bare ticket key, like `ABC-123`, with no suffix. Branch off the repo's default branch. With no ticket, ask what to call it.
- **Message:** one short line in Conventional Commits style (`feat: …`, `fix: …`, `test: …`, `chore: …`).
  - No ticket number, no scope, no body.
  - End with your co-author trailer, for example `Co-Authored-By: Claude <noreply@anthropic.com>`.
  - These rules win over the repo's own commit conventions.
- **Before a PR exists:** fold follow-up fixes into the same commit (`git commit --amend`) and push with `git push --force-with-lease`.
- **Once a PR is open:** never amend or force-push. Add new commits.
- Check these rules before every commit, including amends and squashes, and whenever you suggest a message for the user to commit.

## Open the PR

Ask the user to review the pushed commit first. Open the PR only after they approve.

- Target the repo's default branch, and use its PR template if it has one.
- **Description:** short, simple and plain. People skip long text and sentences they have to reread.
  - Two or three short sentences: what was wrong or missing, and what the PR does.
  - Bullets are welcome when the change has several parts, because they are easy to scan. Skip them when one or two sentences say it all.
  - Everyday words, one idea per sentence. No headings, no jargon, no implementation detail the diff already shows.
  - A reader should get it in ten seconds. If it runs longer, cut.
  - Link the ticket and any related PRs. Don't copy the length of old merged PRs.
- Changes across several repos get one PR each, linked to each other.

### Screenshots (UI changes)

Put the screenshots on a throwaway branch, so they stay out of the real one:

```bash
git worktree add --detach /tmp/shots-ABC-123
cd /tmp/shots-ABC-123
git switch --orphan screenshots/ABC-123
cp /path/to/*.png .
git add *.png
git commit -m "chore: add screenshots"
git push -u origin screenshots/ABC-123
cd - && git worktree remove /tmp/shots-ABC-123
```

Embed each image in the description as `![Label](https://github.com/OWNER/REPO/blob/screenshots/ABC-123/name.png?raw=true)`. That URL also works in private repos. Leave the branch in place while anyone still needs the images.

## Watch the review

Bots like Copilot and Bugbot review on their own, usually within a few minutes of each push. Don't request a review after a push.

List the review threads:

```bash
gh api graphql -F o=OWNER -F r=REPO -F n=NUMBER -f query='
query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){
  reviewThreads(first:100){nodes{id isResolved comments(first:20){nodes{databaseId author{login} path line body}}}}}}}'
```

For each unresolved thread:

1. **Check it.** Read the code it points at. Decide whether the problem is real and reachable.
2. **Real:** fix it, following the coding-style guide. Commit and push.
3. **Not real** (unreachable case, wrong assumption, out of scope): don't change the code.
4. **Reply** on the thread in one or two sentences: what you fixed, or why no change is needed.

   ```bash
   gh api repos/OWNER/REPO/pulls/NUMBER/comments/COMMENT_ID/replies -f body='…'
   ```

5. **Resolve** the thread:

   ```bash
   gh api graphql -F id=THREAD_ID -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'
   ```

When a comment needs a decision from the user, ask before changing anything. If a CI check fails, fix that too.

**No push, no automatic review.** If you resolved threads with replies only and pushed no code, the bots won't look again. Request a new review yourself:

- Copilot: `gh pr edit NUMBER --add-reviewer "@copilot"`
- Bugbot: comment `bugbot run` on the PR.

Check every few minutes. Use a background monitor or a scheduled wake-up if you have one, so the session is not blocked. You are done when no thread is unresolved, the bots have reviewed the latest commit or the review you requested, and CI passes.

## Merge and verify

- Never merge or deploy yourself. Ask the user to merge and deploy.
- Then ask whether any final verification is needed, and do it if so. In production, only read: logs, queries, pages. Never change anything there.
