# Project plan

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Planning (PLAN), Estimating (EST), Monitor and Control (MC).

## Scope

Free Community edition of ZARS Panel: a control panel for one server with websites (PHP, free SSL), file manager, databases, scheduled jobs, backups, firewall and SSH, server status and two-step sign-in. Plain PHP back end and a React web app. Not updated on a fixed schedule; pull requests welcome.

Scope source: Community feature scope set by the owner (basics only), docs/FEATURE_MAP.md and docs/API.md, community pull requests.

## Life cycle

Iterative and release based. Each cycle: request -> change on the working branch -> checks -> release. Release rule: master only. Basics are carried from the paid ZARS Panel repository; the paid features stay out.

## Timeline (real)

| Date | Milestone | Evidence |
|---|---|---|
| 2026-11-15 | First commit: "Version 2.2.0" | `git log --reverse` (commit a1aca6b) |
| 2026-12-09 | Latest release: v2.3.1 | `git tag` |
| 2026-12-09 | Current head 0e4a077 on master | `git log -1` |

Most recent releases:

| Date | Tag |
|---|---|
| 2026-11-15 | v2.2.0 |
| 2026-11-15 | v2.3.0 |
| 2026-12-09 | v2.3.1 |

## Estimating

No effort estimates (hours or points) are recorded. Planning uses measured throughput instead: 5 commits over 4 working days and 3 tags (measurement-and-analysis.md). Estimates of effort per task are an improvement proposal.

## Monitor and control

- Progress is checked from the commit log and the changelog; open work is kept in the owner's task notes.
- Before each release the checks in verification-and-validation.md are run and the result is recorded in the release commit or tag notes.
- Blockers that only the owner can solve are written down and raised in the same session.

## Roles

| Role | Name | Responsibility |
|---|---|---|
| Product owner | Name: | Gives requirements, sets price / policy / scope, approves each release |
| Developer | Name: | Builds, writes tests, keeps the changelog and notes |
| QA | Name: | Runs the checks in verification-and-validation.md, reviews the evidence |
| Release manager | Name: | Builds, signs, tags and publishes; checks the published result |

## Gaps

- Planned versus actual effort cannot be compared yet.
- The history is short (5 commits): plans and numbers here are a start, not a baseline.
