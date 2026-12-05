![AgentLogistics by PMGate: reusable workflows for logistics teams](assets/agentlogistics-banner.jpg)

# AgentLogistics

When a stock count disagrees with the system, the useful first step is to find
where the records diverged. AgentLogistics gives AI agents bounded procedures
for that kind of work across warehousing, inventory, fulfillment, transportation,
and distribution. It helps teams organize evidence, check calculations, and
prepare decisions for human review.

[Get started](#quick-start) · [Read the Wiki](https://github.com/jeremylongworth-source/AgentLogistics/wiki)
· [Public preview](https://github.com/jeremylongworth-source/AgentLogistics/releases/tag/v0.1.0-public-preview)
· [Sponsor AgentLogistics](#sponsor-agentlogistics)

## Who It Is For

Warehouse and inventory teams, logistics analysts, and AI agent builders who
need repeatable investigation or planning procedures. Start with one task and
add a role bundle only when several skills belong in the same workflow.

## What It Can Do

| Job | Start here |
| --- | --- |
| Investigate a stock variance | [Trace inventory discrepancy evidence](skills/inventory-control/investigate-inventory-discrepancy/SKILL.md) |
| Review an inventory planning calculation | [Calculate a reorder point](skills/inventory-control/calculate-reorder-point/SKILL.md) |
| Choose a warehouse, inventory, or transportation role | [Skillsets](skillsets/README.md) |
| Work with jurisdiction- or industry-specific requirements | [Specialization packages](#specializations) |

The public preview includes **143 core skills, 14 role skillsets, and 42
specialization packages**. It also includes shared units, formulas, output
templates, and deterministic test fixtures. These are package and test counts,
not proof of improvement in a live operation.

## Quick Start

Try the [inventory discrepancy skill](skills/inventory-control/investigate-inventory-discrepancy/SKILL.md)
with synthetic records. For example, give it a physical count, a system
balance, and a receipt with a timestamp. Ask it to separate facts, assumptions,
and missing records before suggesting a cause. A useful result identifies the
evidence needed for review; it does not post an adjustment.

[**Watch: Your Inventory Doesn’t Match. Here’s How to Find Out Why**](https://www.youtube.com/watch?v=XV6PapJffKc)
is a PMGate companion video on the same investigation problem.

## GitHub Skill Install

Preview a single skill, then pin the public preview when installing for a
supported host. This example uses GitHub Copilot project scope:

```powershell
gh skill preview jeremylongworth-source/AgentLogistics inventory-control/calculate-reorder-point
gh skill install jeremylongworth-source/AgentLogistics inventory-control/calculate-reorder-point --agent github-copilot --scope project --pin v0.1.0-public-preview
```

See the [GitHub Copilot and gh skill setup guide](docs/setup/github-copilot.md)
and [public preview release notes](docs/release-notes/v0.1.0-public-preview.md).
Reload the intended host and check whether it recognizes the skill on a
low-risk example before relying on it.

## How To Use The Skills

Read the selected `SKILL.md` first. Load only relevant references, label source
dates and units, and distinguish supported conclusions from unresolved conflicts.
For multi-step work, choose a professional role from the skillset index.
For specialist work, confirm jurisdiction and applicability before using a source.

## Repository Layout

| Path | Purpose |
| --- | --- |
| [skills/](skills/) | One bounded task per skill |
| [skillsets/](skillsets/) | Professional role compositions |
| [specializations/](specializations/) | Jurisdiction-, mode-, or industry-specific procedures |
| [shared/](shared/) | Shared units, formulas, schemas, and templates |
| [tests/](tests/) | Routing scenarios, fixtures, and validation |
| [docs/](docs/) | Setup, scope, source standards, release and roadmap evidence |

## Skillsets

The [role index](skillsets/README.md) covers warehouse operations, receiving,
inventory control, transportation, distribution, systems analysis, continuous
improvement, fulfillment, and material handling. Each composition has its own
scope and approval boundary.

## Specializations

- [Canada](specializations/canada/) and [United States](specializations/united-states/)
- [Food and cold-chain logistics](specializations/food-cold-chain/)
- [Dangerous goods](specializations/dangerous-goods/)
- [International logistics](specializations/international-logistics/)

Use these for source-aware research, planning, and escalation. Review current
requirements with the applicable authority before acting.

## Limitations

AgentLogistics is decision-support content. Regulatory and safety-sensitive material is jurisdiction-specific.
The skills do not operate live WMS, TMS, ERP, carrier, or government systems
and cannot approve an inventory change, financial posting, customs entry,
food release, dangerous-goods classification, staffing commitment, or
equipment change. Outputs are not legal advice, engineering certification,
or compliance signoff.

## Release and validation

The published tag is **v0.1.0-public-preview**. The AL-25 audit verdict is
`V1_PARTIALLY_READY`; stable v1 has not been released. The remaining gates are
live model evaluation, source-freshness review, broader numerical fixtures,
and final release decisions. See [ROADMAP.md](ROADMAP.md) and the
[AL-25 release-candidate audit](docs/development/AL-25-v1-release-candidate-audit.md).

To reproduce the deterministic repository checks after cloning, run from the
repository root with PowerShell and Python available:

```powershell
.\scripts\validate-all.ps1
```

Read the [testing standard](docs/standards/testing-standard.md) and
[evaluation standard](docs/standards/evaluation-standard.md) for the difference
between fixture validation and live performance.

Historical completion records: `AGENTLOGISTICS_AL_24_PUBLIC_READINESS_READY`
and `AGENTLOGISTICS_AL_25_V1_RC_AUDIT_COMPLETE`.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
Keep procedures focused, cite authoritative sources, and add worked cases or
routing tests when behavior changes. See the [changelog](CHANGELOG.md).

## Security And Safety

Follow [SECURITY.md](SECURITY.md) for vulnerability and safety-sensitive
reporting. Keep customer data, shipment records, credentials, facility layouts,
and worker information out of public issues.

## License

AgentLogistics is available under the [MIT License](LICENSE).

## Sponsor AgentLogistics

If AgentLogistics helps your team investigate discrepancies or review logistics
plans more consistently, sponsorship supports the work behind the repository:
maintaining source links, broadening calculation and routing fixtures, and
adding practical examples that make the skills easier to evaluate.

[**Sponsor AgentLogistics on GitHub**](https://github.com/sponsors/jeremylongworth-source)
· [Explore the PMGate ecosystem](https://pmgate.ai/)
