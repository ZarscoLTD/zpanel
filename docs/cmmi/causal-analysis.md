# Causal analysis and resolution

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Causal Analysis and Resolution (CAR).

## Method

For a defect worth analysing (high impact, repeated, or found by a user): describe it, find the root cause, fix it, add a test or checklist line so it cannot return, and look for the same cause elsewhere. The root cause and the prevention are written in the commit message body or in the table below.

Selection rule: a defect is analysed when it affected users, lost or exposed data, or happened more than once.

## Recent fix-type commits (real, from git)

No fix-type commit exists yet.
For the root cause and prevention of each, read `git show <hash>`. There are 0 fix-type commits in the full history.

## Analysis record template

| Defect | Root cause | Fix | Prevention | Commit |
|---|---|---|---|---|
| what the user saw | why it happened | what was changed | test or checklist line added | hash |

## Effectiveness check

After a fix the same measure (fix-type commits per month, user reports) is looked at in measurement-and-analysis.md at the next minor version. If the defect class comes back, the cause analysis is reopened.

## Gaps

- Root causes are not yet recorded for every fix; from now on each high-impact fix adds a row to the template above.
