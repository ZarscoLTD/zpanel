# Organizational process policy

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Governance (GOV), Implementation Infrastructure (II), Process Management (PCM).

## Policy for ZARS Panel Community

1. Every piece of work starts from a written request (owner message, feedback, backlog line) and ends in a commit with a clear message.
2. Branch and release rule: master only. Basics are carried from the paid ZARS Panel repository; the paid features stay out.
3. Nothing is released with a known failing check. The checks for this product are in verification-and-validation.md.
4. Version numbers follow the owner's rule: each part is 0 to 9 only (x.9.9 is followed by x+1.0.0); a feature is the next minor version, a fix the next patch.
5. Secrets (signing keys, passwords, API keys, customer files) are never committed. Where one is needed it lives outside git and the file name is in .gitignore.
6. The source code is private to ZARSCO. Release packages contain only what a user or a server needs.
7. Every change that affects users is written in the changelog of the product (CHANGELOG.md where the repository has one, otherwise the commit messages and the tag notes).
8. Decisions that are hard to reverse are written down (decision-analysis.md).
9. Writing rules: simple English, no long dashes, the brand is written "Zarsx".
10. Process documents are reviewed at every minor version and corrected the same day a gap is found.

## Responsibility

| Role | Name | Responsibility |
|---|---|---|
| Product owner | Name: | Gives requirements, sets price / policy / scope, approves each release |
| Developer | Name: | Builds, writes tests, keeps the changelog and notes |
| QA | Name: | Runs the checks in verification-and-validation.md, reviews the evidence |
| Release manager | Name: | Builds, signs, tags and publishes; checks the published result |

## Evidence

- Commit history: `git log` (5 commits at commit 0e4a077).
- Release history: `git tag` (3 tags, latest v2.3.1).
- This folder: docs/cmmi/.

## Gaps

- Names of the people in each role are still blank; the owner fills them in.
- The policy is a summary of how the project already works; it is reviewed at each minor version.
