# Configuration management

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Configuration Management (CM).

## Configuration items

- src/, bin/zp, web/, install/
- VERSION, EDITION, README.md, LICENSE
- tests/
- docs/ (API, FEATURE_MAP, REBUILD_PLAN)

## Version control

- All items are in git, remote ZarscoLTD/zpanel (private). Branch rule: master only. Basics are carried from the paid ZARS Panel repository; the paid features stay out.
- Commits: 5 (0 merge commits). Branch now: master.
- Releases: 3 tags, latest v2.3.1 (2026-12-09). A tag is never moved after publishing.

## Baselines

A release tag is the baseline for that version. The tag, the version number inside the product (version file / build.gradle.kts / package file) and the changelog must agree before the tag is pushed.

## Change control

1. A change is made on the working branch.
2. Checks are run (verification-and-validation.md).
3. The commit message states the change.
4. Release goes through the release path: Update VERSION and README, run tests/run.php and the QA scripts, tag vX.Y.Z on master.

## Secrets and signing

Keys, keystores, passwords, client credential files and customer data are kept out of git and listed in .gitignore. The release manager checks the file list before tagging.

## Status accounting

`git status`, `git log`, `git tag` give the status of every item at any time.

## Gaps

- Configuration audits (comparing the built package with the tag) are done by hand when releasing; a checksum file in each release is the aim.
