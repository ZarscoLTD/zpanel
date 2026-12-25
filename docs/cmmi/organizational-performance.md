# Organizational performance management

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Managing Performance and Measurement (MPM, maturity levels 4 and 5), Process Management (PCM), Causal Analysis and Resolution (CAR).

## Business objectives (from the owner's rules)

1. Release one complete, checked version at a time.
2. No known security or data-loss defect left open in a release.
3. Customer feedback answered in the next version.
4. Products stay private source, simple to use, honest in what they claim.

## Quantitative objectives (set 2026-12-26)

| Objective | Measure | Value now | Target |
|---|---|---|---|
| Stable release rhythm | days between releases (see measurement-and-analysis.md) | mean 12.0 days | stay within the control limits |
| Few defects per change | fix-type commits / all commits | 0/5 = 0 % | no rise from one minor version to the next |
| Tests exist for what we ship | automated test cases | about 0 | grows with each fix |
| Every release is checked | releases with the check list recorded / all releases | not recorded per release yet | 100 %, line in the release notes |

## Process performance baseline

The baseline (mean and control limits of weekly commits and release intervals) is in measurement-and-analysis.md. Process performance models are not built yet: they need many more data points than the 4 weeks of history available.

## Process improvement deployment

1. Improvement ideas come from causal-analysis.md, QA findings, user feedback and this review.
2. Each idea is written as an improvement proposal (below) with the expected effect and the measure that shows it.
3. The Product owner approves; the Developer builds it in the process or the tooling; the change is committed.
4. After one minor version the measure is checked and the result is written next to the proposal.

| Proposal | Expected effect | Measure | Status |
|---|---|---|---|
| Record the check-list result in every release note | every release shown as checked | releases with the line / all releases | proposed 2026-12-26 |
| Add a CI job that runs the automated checks | fewer manual steps, earlier failures | failed checks found before release | proposed 2026-12-26 |
| Record the root cause in every high-impact fix | repeat defects fall | repeat defect classes per version | proposed 2026-12-26 |

## What is missing for maturity levels 4 and 5

- Statistical baselines need more history and per-task data (effort, lead time, defects per task).
- Improvement proposals need their measured effect recorded after deployment; the first ones are proposed above.

This is a plan to reach high maturity, not a claim that it is reached.
