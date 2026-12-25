# CMMI process documentation - ZARS Panel Community

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

This folder describes how ZARS Panel Community is built, checked and released, mapped to the practice areas of the CMMI model (CMMI-DEV v2.0, carried into CMMI v3.0), including the level 4 and 5 areas (managing performance and measurement, causal analysis and resolution, organizational performance, governance, implementation infrastructure). It records what the project really does; where a practice is not done yet the gap is written down, not hidden. Nothing here is a claim of an appraised maturity level: no CMMI appraisal has taken place. The aim is to have the process evidence ready for one.

The documents are internal and live only in git (docs/cmmi).

## Project facts (from git, 2026-12-09)

| Fact | Value | How to check |
|---|---|---|
| Product | Free Community edition of ZARS Panel: a control panel for one server with websites (PHP, free SSL), file manager, databases, scheduled jobs, backups, firewall and SSH, server status and two-step sign- | README.md |
| Stack | Plain PHP back end (src/, bin/zp), React web app (web/), installer (install/), tests in tests/ (run.php and Playwright QA scripts) | repository layout |
| Project start (first commit) | 2026-11-15, `a1aca6b` | `git log --reverse --format='%ad %h %s' --date=short` |
| Commits | 5 | `git rev-list --count HEAD` |
| Release tags | 3, latest v2.3.1 (2026-12-09) | `git tag` |
| Automated tests | 0 files, about 0 cases | see measurement-and-analysis.md |

## Roles

| Role | Name | Responsibility |
|---|---|---|
| Product owner | Name: | Gives requirements, sets price / policy / scope, approves each release |
| Developer | Name: | Builds, writes tests, keeps the changelog and notes |
| QA | Name: | Runs the checks in verification-and-validation.md, reviews the evidence |
| Release manager | Name: | Builds, signs, tags and publishes; checks the published result |

## Documents and practice areas

| Document | CMMI practice areas |
|---|---|
| [organizational-process-policy.md](organizational-process-policy.md) | Governance (GOV), Implementation Infrastructure (II), Process Management (PCM) |
| [governance.md](governance.md) | Governance (GOV) |
| [implementation-infrastructure.md](implementation-infrastructure.md) | Implementation Infrastructure (II) |
| [process-asset-library.md](process-asset-library.md) | Process Asset Development (PAD), Implementation Infrastructure (II) |
| [project-plan.md](project-plan.md) | Planning (PLAN), Estimating (EST), Monitor and Control (MC) |
| [requirements-management.md](requirements-management.md) | Requirements Development and Management (RDM) |
| [configuration-management.md](configuration-management.md) | Configuration Management (CM) |
| [verification-and-validation.md](verification-and-validation.md) | Verification and Validation (VV), Technical Solution (TS), Product Integration (PI) |
| [peer-review.md](peer-review.md) | Peer Reviews (PR) |
| [quality-assurance.md](quality-assurance.md) | Process Quality Assurance (PQA) |
| [measurement-and-analysis.md](measurement-and-analysis.md) | Managing Performance and Measurement (MPM): measures, baselines, statistical process control (levels 4 and 5) |
| [risk-management.md](risk-management.md) | Risk and Opportunity Management (RSK) |
| [decision-analysis.md](decision-analysis.md) | Decision Analysis and Resolution (DAR) |
| [causal-analysis.md](causal-analysis.md) | Causal Analysis and Resolution (CAR, level 5) |
| [organizational-performance.md](organizational-performance.md) | MPM quantitative objectives, process improvement deployment (levels 4 and 5), Process Management (PCM) |
| [supplier-agreements.md](supplier-agreements.md) | Supplier Agreement Management (SAM) |
| [training.md](training.md) | Organizational Training (OT) |

## Honest status

Levels 4 and 5 ask for statistical process control and quantitative improvement objectives. This product has real measurements from git (5 commits over 4 working days, 3 tags) and control limits calculated from them, but a short history, so the limits are indicative. [organizational-performance.md](organizational-performance.md) sets the objectives and lists what data is still missing. Treat levels 4 and 5 as targets, not as achieved.
