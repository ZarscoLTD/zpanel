# Governance

> Product: ZARS Panel Community (repository ZarscoLTD/zpanel). Status: first issue of the full set, written 2026-12-26 from the real
> project records. Owner: Product owner (Name: ____________). Reviewed by: QA (Name: ____________).
> Figures were taken from the repository at commit 0e4a077 (master, 2026-12-09). Re-run the commands to refresh them.

**Practice areas:** Governance (GOV).

Governance means that the people who run the organization set the direction, see how the process is doing, and take action.
For ZARS Panel Community the Product owner is the governing body (ZARSCO is a very small company), and the QA role reports to the owner.

## Direction

- Business objectives of this product are in organizational-performance.md.
- Process policy is in organizational-process-policy.md.
- Product scope: Free Community edition of ZARS Panel: a control panel for one server with websites (PHP, free SSL), file manager, databases, scheduled jobs, backups, firewall and SSH, server status and two-step sign-in. Plain PHP back end and a React web app. Not updated on a fixed schedule; pull requests welcome.

## Oversight

| What the owner looks at | How often | Evidence |
|---|---|---|
| Open work and blockers | each working session | backlog / task notes, commit log |
| Release readiness | before each release | verification-and-validation.md checks, changelog |
| Process health (objectives, risks, gaps) | at each minor version | measurement-and-analysis.md, risk-management.md |
| Process document review | at each minor version | commit history of docs/cmmi |

## Decisions and escalation

1. The Developer decides how to build; the Product owner decides what and when.
2. Anything touching price, policy, privacy or a promise to customers goes to the Product owner.
3. A risk with high impact is escalated in the same session it is found (risk-management.md).
4. The owner can stop any release; the release manager does not publish without the owner's request.

## Governance records

- Decisions: decision-analysis.md
- Risks: risk-management.md
- Reviews and audits: peer-review.md, quality-assurance.md
- Improvement actions: organizational-performance.md, causal-analysis.md

## Gaps

- No separate governance board exists and none is needed at this size; the owner role covers it. If the team grows, add an owner / QA review meeting with minutes.
