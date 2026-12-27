![ARTEX RED TEAM](1798377470133.jpg)

<div align="center">

# ARTEX // RED TEAM

**AUTHORIZED SECURITY ASSESSMENT · AGENT ORCHESTRATION · EVIDENCE**

![OpenClaw](https://img.shields.io/badge/OpenClaw-SKILL-B91C1C?style=for-the-badge)
![ARTEX](https://img.shields.io/badge/ARTEX-v2.2-171717?style=for-the-badge)
![GitHub](https://img.shields.io/github/last-commit/levomm/artex-red-team?style=for-the-badge&color=B91C1C)

[SKILL](SKILL.md) · [REVIEW CHECKLIST](references/review.md) · [REPORT TEMPLATE](references/report.md)

</div>

---

## Mission

Independent OpenClaw skill for authorized red team assessments, controlled adversary simulation, threat modeling, evidence triage and ARTEX agent coordination.

## Capabilities

| Module | Purpose |
| --- | --- |
| SCOPE | Authorization, asset inventory and exclusions |
| MODEL | Threat modeling and assessment objectives |
| VALIDATE | Controlled, non-destructive lab validation |
| ORCHESTRATE | Bounded worker tasks and resource budgets |
| REVIEW | Isolation, approvals and provider configuration |
| REPORT | Evidence, remediation and retest criteria |

## Arsenal Kit review

[Six-control worksheet and coverage limits](references/arsenal.md) · Read-only · No additional credentials

Supply redacted records or a dashboard screenshot. Try “Compare the approval log with the execution log and show which decisions lack evidence.” For costs, provide task counters, caps and provider rates.

The review checks six policy categories, correlates decisions with execution records, separates task usage from dashboard totals and tracks remediation. It never installs upstream tools or changes ARTEX settings. The worksheet lists excluded components.

## Workflow

```mermaid
flowchart TD
 A[Authorized scope] --> B[Asset inventory]
 B --> C[Threat model]
 C --> D{Approval and isolation}
 D -->|Verified| E[Controlled validation]
 D -->|Unverified| F[Stop and review]
 E --> G[Evidence correlation]
 G --> H[Remediation report]
```

## ClawHub import

Repository URL:

```text
https://github.com/levomm/artex-red-team
```

Select the root [SKILL.md](SKILL.md) in the GitHub import interface.

## Repository layout

- [SKILL.md](SKILL.md) — operating workflow
- [references/review.md](references/review.md) — deployment checklist
- [references/report.md](references/report.md) — assessment report

## Security

Authorized environments only. No private manual, credentials or customer evidence are distributed.

---

<div align="center"><b>ARTEX RED TEAM</b> · Independent community skill · <a href="https://github.com/levomm">levomm</a></div>
