---
name: file-pr
description: File a concise pull request. Use when the user asks to file, open, or create a PR.
---

# File PR

Before filing, check whether a PR for this branch already exists. Review the
diff locally against the base branch (usually `origin/main`) to make sure its
contents match the goal.

PR titles usually become commit messages, so follow the repository's title
conventions. Look at recently merged PRs and Git history for examples. Prefer a
concise, human-readable title that explains why the change matters:

BAD

> ❌ perf(server): negotiate permessage-deflate on the websocket

GOOD

> ✅ perf(server): cut websocket frame size by 70%+ with gzipping

Open the description with a simple explanation of the problem based on the
user's original prompt, then briefly explain the solution. Do not lead with an
implementation inventory:

BAD

> ❌ Removed implicit workspace carry-over from every "new thread" entry point (cmd+n / cmd+shift+o, sidebar v1/v2 buttons, command palette). New threads inherit only the project from context; branch, worktree, and env mode always come from the configured defaults. Deleted buildContextualThreadOptions, startNewThreadInProjectFromContext, and the v1 sidebar's seed-context machinery.

GOOD

> ✅ My "new worktree" default was ignored when starting new threads on existing worktrees. Super unintuitive. Now your preferences always apply.

## Screenshots for UI changes

Any PR that changes what someone sees (layout, styles, copy, animation, a new page
or component) must include relevant screenshots in the description. This is not
optional, even for small visual tweaks. Show the states a reviewer needs to judge
the change: after, and before when the difference matters; key viewport widths
(desktop and phone) when layout changes; and the scrolled or interactive state
when that's what changed. Take them yourself from the running page (headless
Chrome or the app), never mocked, and look at each one before attaching it. Put
them under a short `## Screenshots` heading with a one-line caption each.

GitHub has no API for attaching images to a PR body, so host them on an orphan
`pr-screenshots` branch in the same repo, one folder per PR, so they never touch
the base branch. They render for anyone with repo access, private repos included:

```bash
# in a scratch clone or worktree, not the PR branch
git fetch origin pr-screenshots && git switch pr-screenshots \
  || git switch --orphan pr-screenshots
mkdir -p <pr-number> && cp <files>.png <pr-number>/
git add <pr-number> && git commit -m "screenshots for #<pr-number>"
git push origin pr-screenshots
```

Reference each image as
`![caption](https://github.com/<owner>/<repo>/blob/pr-screenshots/<pr-number>/<file>.png?raw=true)`.
Open the PR first to get its number, then edit the body with
`gh pr edit <n> --body-file <file>`. Keep screenshots small (crop to the
relevant area; 2x only when detail matters) and free of private data.

End the description with the public model name and harness that made the
changes, for example `Created with <model> in <harness>.` Include subagent
models that wrote part of the change. Use the model name the harness reports.
If model identity is unavailable, name the harness without guessing a model.

Before submission, check the title, description, quotes, and attachments for
secrets and private details.

Open a real PR rather than a draft so review bots run. If `gh pr create` fails
because the GraphQL rate limit is used up, open it through REST with
`gh api repos/<owner>/<repo>/pulls -f title=... -f head=... -f base=... -F body=@<file>`. If the user also asked
to babysit it, continue with the `babysit-pr` skill.

Do not post a follow-up PR comment unless it serves the user's request. When a
comment is needed, use the `leaving-pr-comments` skill.
