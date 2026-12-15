---
name: leaving-pr-comments
description: Use whenever leaving comments on GitHub.
---

# Leaving PR Comments

Prefix every agent-authored comment left on the user's behalf with this
disclosure line:

```md
*AI-assisted — Tool: <tool>; model: <provider>/<model>*

Actual comment starts here.
```

Use the tool/harness name and `<provider>/<model>` reported by the harness,
runtime info, or model catalog. Treat models reported by the harness as public
by default; do not omit or replace a known model name because it is newer than
your training cutoff or unfamiliar.

Do not guess or substitute another model's name.

Before posting, check the entire comment, including quoted text and
attachments, for secrets and private details.

Do not add a horizontal rule, Setext underline, heading, signature footer, or a
second attribution.

Apply this format to top-level PR comments, inline review comments, replies to
bots or reviewers, and written explanations used before resolving or
dismissing feedback. Do not add it to PR descriptions, commit messages, or text
the user explicitly asked to post verbatim without attribution.

Write the comment itself in a direct style:

- Lead with the conclusion.
- Cite the relevant code, behavior, check, or reproduction.
- Keep it concise and avoid filler, canned thanks, or status narration.
- Distinguish verified facts from judgment.

Preview the final Markdown before posting so quoting and blank lines render as
shown. When embedding files attached with `gh pr comment --attach <path>`
inline, put the exact same path in `![alt](<path>)` as in `--attach <path>` so
`gh` rewrites the reference in place instead of leaving a broken link and
appending a duplicate at the end. After posting, verify that GitHub returned the
comment or review URL and that any attached image links resolved to
`user-attachments` URLs.
Resolve a review thread only after its response was posted successfully.
