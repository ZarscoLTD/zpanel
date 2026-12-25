# Process asset library

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Process Asset Development (PAD), Implementation Infrastructure (II).

The library is the set of real files used to plan, build, check and release ZARS Panel Community. All live in the repository unless noted.

| Asset | Where | Used for |
|---|---|---|
| README | README.md (where present) | What the product is and how to build it |
| Changelog | CHANGELOG.md (0 sections) or the commit log | What changed in each version |
| Release path | Update VERSION and README, run tests/run.php and the QA scripts, tag vX.Y.Z on master. | Producing and publishing a version |
| Tests | tests/run.php (PHP assertions) and Node QA scripts ui-qa.cjs, lang-qa.cjs and site-tools-qa.cjs (Playwright), run by hand. | Automated and manual verification |
| CMMI set | docs/cmmi/*.md | This process description |
| src/, bin/zp, web/, install/ | in the repository | part of the product |
| VERSION, EDITION, README.md, LICENSE | in the repository | part of the product |
| tests/ | in the repository | part of the product |
| docs/ (API, FEATURE_MAP, REBUILD_PLAN) | in the repository | part of the product |

Cross-product notes outside the repository (owner's machine): `~/zarsco/MEMORY.md` and `~/zarsco/memory/`.

## Maintenance

An asset is changed in a normal commit; the message says what changed. Out-of-date rules are deleted, not left to confuse.
