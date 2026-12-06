---
name: epicycles
description: >-
  Audit a diff, review loop, or existing code for piled-on patches and
  overcomplicated state, and replace them with a simpler root design. Use when
  findings keep piling up in one area, after a rough review loop, or when
  sweeping a codebase for accumulated complexity.
---

# Epicycles

Look for code where fixes piled onto the wrong model instead of fixing the
root cause.

Optimize for two things: behaving well in all real cases (unsurprising,
useful, performant) and simple, idiomatic code. Do not preserve accidental,
legacy, or hypothetical contracts that fight the design. If a simplification
changes a real caller-visible contract, call it out explicitly.

## What to look for

Read the code as a whole before judging individual lines. Watch for:

- Patches on patches: a workaround that needed a guard, which needed a
  rollback, which needed an extra query or lock.
- Two sources of truth kept in sync by hand (desired vs. applied, cached
  vs. live) where checks read the wrong one.
- Speculative mutations and rollback paths bolted onto something that is
  not otherwise transactional.
- Branches, flags, or helpers that only exist for a contrived sequence
  nobody relies on.
- The same invariant checked in several layers because no single layer
  owns it.

Keep small, self-contained bug fixes as they are. Focus on the knots where
complexity keeps generating more complexity.

## How to work

1. Trace each knot back to the tension or contract that forced it.
2. Ask what single source of truth or simpler contract lets you delete the
   workaround outright. Prefer deleting state and plumbing over tidying it.
3. For an in-progress change or review loop, apply the cleaner design
   directly. For a broad sweep of existing code, report the knots and
   proposed replacements first unless the user asked you to rewrite them
   right away.
4. Run the covering checks. Replace tests that only pinned the old
   workaround with tests for the real behavior.

## Report

For each knot, state in a few lines: what was piling up, the root cause,
what the simpler model is (and what gets deleted), and any behavior or
contract change callers would notice.
