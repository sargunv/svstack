---
name: file-pr
description: File a concise pull request. Use when the user asks to file, open, or create a PR.
---

# File PR

Before filing, check whether a PR for this branch already exists. Review the
diff locally against the base branch (usually `origin/main`) to make sure its
contents match the goal.

PR titles usually become commit messages, so use Conventional Commits unless
the repository has its own style. Look at recently merged PRs and Git history
for examples. Prefer a concise, human-readable title that explains why the
change matters:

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

Follow this shape:

- Open with the problem and what users can now do, or what maintainers gain.
- Show one small example of new API, or a bug's trigger with before and after.
- Add these only when they say something: API changes callers must make,
  measurements that back a claim or that the project asks for (with a one-line
  method), and checks CI doesn't run, such as another platform, output diffed
  against the base, or manual testing. Leave out reruns of CI's suites, checks
  you couldn't run, and unrequested numbers that show no change.
- Rewrite both title and description when review changes the scope.

Append this AI disclosure at the end of the description (put any review summary
from `sol-loop` or `council` right before it):

`*AI-assisted — Tool: <tool>; model: <provider>/<model>*`

Treat models reported by the harness as public by default; do not omit or
replace a known model name because it is newer than your training cutoff or
unfamiliar, and never substitute another model's name.

Before submission, check the title, description, quotes, and attachments for
secrets and private details.

When attaching screenshots or videos with `gh pr create --attach <path>` or
`gh pr edit --attach <path>`, any inline reference in the body (`![alt](<path>)`)
must use the exact same path passed to `--attach` (never a bare basename when
`--attach` takes a directory or absolute path), so `gh` rewrites it in place
instead of leaving a broken link and appending a duplicate at the end. After
creating or editing, verify the live body has rewritten `user-attachments` URLs
with no leftover local paths or duplicates.

Open a real PR rather than a draft so review bots run. If `gh pr create` fails
because the GraphQL rate limit is used up, open it through REST with
`gh api repos/<owner>/<repo>/pulls -f title=... -f head=... -f base=... -F body=@<file>`. If the user also asked
to babysit it, continue with the `babysit-pr` skill.

Do not post a follow-up PR comment unless it serves the user's request. When a
comment is needed, use the `leaving-pr-comments` skill.
