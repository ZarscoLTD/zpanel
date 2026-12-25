# Peer review

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Peer Reviews (PR).

## How reviews happen

ZARSCO is a very small team. A change is reviewed in one of these ways, in this order of preference:

1. Another person reads the diff (`git diff`, or a pull request on GitHub) before it is merged to the release branch.
2. Where only one developer is available, a self-review with the checklist below is done after a break, and the checks in verification-and-validation.md are run.
3. For release builds, the release manager checks the build result as a second pair of eyes.

## Checklist

- Does the change do what the request says, and nothing else?
- Any secret, key or customer file in the diff?
- Error cases handled (no network, no permission, empty data)?
- Texts in simple English, brand written "Zarsx", no long dashes?
- Tests added or the manual check written for this change?
- Changelog line written?

## Records

Review evidence is the commit history and, for pull requests, the GitHub review thread. No merge commits exist, so no pull-request merges are recorded yet.

## Gaps

- Reviews by a second person are not guaranteed for every commit; the self-review checklist is used when none is available.
