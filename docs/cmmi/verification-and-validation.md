# Verification and validation

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Verification and Validation (VV), Technical Solution (TS), Product Integration (PI).

## Verification (built right)

tests/run.php (PHP assertions) and Node QA scripts ui-qa.cjs, lang-qa.cjs and site-tools-qa.cjs (Playwright), run by hand.

Measured at commit 0e4a077: 0 automated test files, about 0 test cases (counted by pattern, see measurement-and-analysis.md). Locations (folder, files): none.

## Release check list

- tests/run.php passes
- the three QA scripts pass
- install, first sign-in with two-step, add a site, issue SSL on a clean server
- version number, changelog and tag agree
- no secret or customer file in the commit list

## Validation (right thing built)

The Product owner uses the new version on a real device or server before it is announced. User feedback from the previous version is read first and each point is either fixed in the next version or written down as not done.

## Technical solution and integration

- Design notes: Plain PHP back end (src/, bin/zp), React web app (web/), installer (install/), tests in tests/ (run.php and Playwright QA scripts).
- Integration: the parts of the product (see configuration-management.md) are built together by the release path, so a version is always one consistent set.

## Peer review

See peer-review.md.

## Gaps

- Automated coverage is small or absent for some parts; the manual checks above stand in and new tests are added with each fix (causal-analysis.md).
