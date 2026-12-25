# Decision analysis and resolution

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Decision Analysis and Resolution (DAR).

## When a formal decision is made

A formal decision is written when a choice is costly to reverse: changing the technology stack, the signing key or package id, the data format, the release path, a supplier, or a policy that customers see.

## Method

1. State the problem and the criteria (cost, risk, user effect, effort, reversibility).
2. List at least two options, one of them "do nothing".
3. Compare against the criteria.
4. The Product owner decides; the decision is written below with the date and the commit.

## Decision records

| Date | Decision | Alternatives | Reason | Evidence |
|---|---|---|---|---|
| 2026-11-15 | Start the repository and keep one working branch flow: master only. Basics are carried from the paid ZARS Panel repository; the paid features stay out. | other flows | smallest process that still gives tagged baselines | git history |
| 2026-11-15 | Stack: Plain PHP back end (src/, bin/zp), React web app (web/), installer (install/), tests in tests/ (run.php and Playwright QA scripts) | other stacks | fits the team and the owner's existing products | repository layout |

New decisions are added at the bottom as a new row, with the commit hash that carries them.

## Gaps

- Earlier decisions made in chat are only partly written down. Important ones found later are added with their real date.
