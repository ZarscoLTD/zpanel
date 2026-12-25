# Risk and opportunity management

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Risk and Opportunity Management (RSK).

## Method

Risks are listed with impact and the action already in place. The Product owner reviews the list at each minor version and whenever a new risk is found. A risk that happens becomes a record in causal-analysis.md.

## Risk register

| No | Risk | Impact | Mitigation | Status |
|---|---|---|---|---|
| 1 | A control panel runs with high rights on the server | full server takeover if a hole exists | two-step sign-in, API tokens, least-privilege helper, security review before each tag | open, reviewed each minor version |
| 2 | Community tree behind security fixes of the paid panel | known holes in free installs | carry every security fix over with the next community tag | open, reviewed each minor version |
| 3 | Installer breaks a customer server | outage | installer checks requirements first; tested on a clean server | open, reviewed each minor version |
| 4 | Tests are scripts run by hand | regressions missed | run all four test scripts before every tag; plan a single test command | open, reviewed each minor version |

## Opportunities

- Reuse of the shared ZARSCO shells and scripts across products lowers cost per release.
- Each fixed defect gets a test or a checklist line, which lowers the risk of the same defect returning.

## Gaps

- Risk likelihood is not scored numerically; the owner judges high / medium / low in the review.
