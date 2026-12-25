# Supplier agreement management

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Supplier Agreement Management (SAM).

## Suppliers and tools used

| Supplier | Used for | How it is controlled |
|---|---|---|
| PHP, nginx, MariaDB, Let's Encrypt (on the customer server) | what the panel manages | requirements listed in README.md |
| npm packages (React, Vite) | web app build | lock file pins versions |
| ZARS Panel (paid repository) | source of the basics | internal supplier |
| Community contributors | pull requests | reviewed by the owner |

## Rules

1. A supplier is chosen with the criteria in decision-analysis.md (cost, risk, licence, maintenance).
2. Versions are pinned (lock files, Gradle wrapper, version numbers) so a build is repeatable.
3. A new or upgraded supplier component is tested before release.
4. Licences are checked: no component is used whose licence forbids our use.
5. A supplier problem (security fix, end of life) is handled as a risk (risk-management.md).

## Gaps

- No written service-level agreements exist with external suppliers; their public terms apply.
