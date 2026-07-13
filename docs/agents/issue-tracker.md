# Issue tracker: GitHub

Issues and PRDs for
[`bedugan/markdown-to-knowledge`](https://github.com/bedugan/markdown-to-knowledge)
live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a
  heredoc for multiline bodies.
- **Read an issue**: `gh issue view <number> --comments`, filtering comments
  with `jq` and also fetching labels.
- **List issues**:
  `gh issue list --state open --json number,title,body,labels,comments`
  with appropriate `--label` and `--state` filters.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply or remove labels**: `gh issue edit <number> --add-label "..."` or
  `gh issue edit <number> --remove-label "..."`
- **Close an issue**: `gh issue close <number> --comment "..."`

When run inside the repository, infer it from `git remote -v`; `gh` does this
automatically. Otherwise, pass `--repo bedugan/markdown-to-knowledge`.

## Pull requests as a triage surface

**PRs as a request surface: no.**

External pull requests do not enter the issue-triage workflow.

GitHub shares one number space across issues and pull requests, so a bare
`#42` may be either. Resolve it with `gh pr view 42`, falling back to
`gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Run `gh issue view <number> --comments`.
