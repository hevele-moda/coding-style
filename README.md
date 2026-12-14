# coding-style

A coding style guide for AI coding agents: general principles for any language, plus TypeScript and React. Your project's own conventions always win, and rules marked *(opinion)* are preferences you can drop.

Start with [the rules in one screen](skills/coding-style/SKILL.md#the-rules-in-one-screen).

## Workflows

Two commands take a change from ticket to merge-ready PR, following the guide and pausing for your approval at each checkpoint:

- `/coding-style:implement-feature <ticket>`: analyze, plan with you, build, verify, commit, open the PR and handle review comments.
- `/coding-style:fix-bug <ticket>`: gather evidence, reproduce, fix, verify, commit, open the PR and handle review comments.

## Install

In Claude Code:

```
/plugin marketplace add hevele-moda/coding-style
/plugin install coding-style@coding-style
```

To share it with everyone working in a repo, run `claude plugin install coding-style@coding-style --scope project` and commit `.claude/settings.json`.

## License

[MIT](LICENSE)
