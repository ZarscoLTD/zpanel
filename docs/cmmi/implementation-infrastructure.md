# Implementation infrastructure

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Implementation Infrastructure (II), Process Asset Development (PAD).

Implementation infrastructure is what lets the team follow the process every day: tools, environments, templates and places to keep records.

## Environment and tools

| Need | What ZARS Panel Community uses |
|---|---|
| Stack | Plain PHP back end (src/, bin/zp), React web app (web/), installer (install/), tests in tests/ (run.php and Playwright QA scripts) |
| Source control | git, remote repository ZarscoLTD/zpanel on GitHub (private) |
| Build and release | Update VERSION and README, run tests/run.php and the QA scripts, tag vX.Y.Z on master. |
| Verification | tests/run.php (PHP assertions) and Node QA scripts ui-qa.cjs, lang-qa.cjs and site-tools-qa.cjs (Playwright), run by hand. |
| Backups | the Git remote plus the owner's machine; signing keys backed up by the owner outside git |

## Items under control (see configuration-management.md)

- src/, bin/zp, web/, install/
- VERSION, EDITION, README.md, LICENSE
- tests/
- docs/ (API, FEATURE_MAP, REBUILD_PLAN)

## Templates and records

- Commit message: one line saying what changed and why.
- Changelog entry: version, date, what changed for the user.
- Risk, decision and cause records: tables in risk-management.md, decision-analysis.md and causal-analysis.md.
- Review record: peer-review.md checklist.

## Maintenance of the infrastructure

The Developer keeps tool versions pinned (lock files, Gradle wrapper, version file) and changes them only through a normal commit with the checks run afterwards. A tool that is unsafe or unmaintained is replaced and the change is written in decision-analysis.md.

## Gaps

- No continuous integration server runs the checks automatically; the release manager runs them before a release. Adding a CI job is an improvement proposal for organizational-performance.md.
