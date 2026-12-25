# Requirements management

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Requirements Development and Management (RDM).

## Sources of requirements

Community feature scope set by the owner (basics only), docs/FEATURE_MAP.md and docs/API.md, community pull requests.

## How a requirement is handled

1. Requirement arrives (owner message, user feedback, bug report, backlog line).
2. It is written as a task with a clear result the user can see.
3. It is built and checked (verification-and-validation.md).
4. It is listed in the changelog of the version that delivers it, which is the trace from request to release.
5. A change of requirement is a new task; the old line is deleted, not left behind.

## Traceability

| From | To | How to trace |
|---|---|---|
| Request | Commit | commit message names the feature; `git log --grep` |
| Commit | Release | `git tag --contains <hash>` |
| Release | Changelog | tag notes and commit messages (no CHANGELOG.md in this repository) |
| Requirement | Test | tests/run.php (PHP assertions) and Node QA scripts ui-qa.cjs, lang-qa.cjs and site-tools-qa.cjs (Playwright), run by hand. |

## Requirement quality rules

- One request, one visible result.
- Wording is simple; a non-technical person can read it.
- No feature is claimed that does not exist; planned items are marked as planned.

## Gaps

- Requirements are not given numeric ids; the commit and changelog line are the id. A requirement id column is an improvement proposal.
