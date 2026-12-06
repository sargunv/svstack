---
name: leaving-pr-comments
description: Use whenever leaving comments on GitHub.
---

# Leaving PR Comments

Append this AI disclosure to every agent-authored GitHub comment, reply, issue,
or discussion posted on the user's behalf:

```md
Actual comment goes here.

*AI-assisted — Tool: <tool>; model: <provider>/<model>*
```

Treat models reported by the harness as public by default; do not omit or
replace a known model name because it is newer than your training cutoff or
unfamiliar. Do not guess or substitute another model's name.

Before posting, check the entire comment, including quoted text and
attachments, for secrets and private details.

Do not add a note callout, robot emoji prefix, horizontal rule, Setext
underline, or a second attribution. Apply this format to top-level PR comments,
inline review comments, replies to bots, written explanations used before
resolving or dismissing feedback, and new issues or discussions. Skip it only
for commit messages or text the user explicitly asked to post verbatim without
attribution.

Write the comment itself in a direct style:

- Lead with the conclusion.
- Cite the relevant code, behavior, check, or reproduction.
- Keep it concise and avoid filler, canned thanks, or status narration.
- Distinguish verified facts from judgment.

Preview the final Markdown before posting so quoting and blank lines render as
shown. After posting, verify that GitHub returned the comment or review URL.
Resolve a review thread only after its response was posted successfully.
