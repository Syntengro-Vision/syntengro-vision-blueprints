# Syntengro Vision Blueprints

![Power Apps](https://img.shields.io/badge/Power%20Apps-742774?style=flat-square&logo=powerapps&logoColor=white) ![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white) ![SharePoint Online](https://img.shields.io/badge/SharePoint%20Online-0078D4?style=flat-square&logo=microsoftsharepoint&logoColor=white) ![Dataverse](https://img.shields.io/badge/Dataverse-088142?style=flat-square) ![PnP PowerShell](https://img.shields.io/badge/PnP%20PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![License: MIT](https://img.shields.io/badge/License:%20MIT-green?style=flat-square)

Reusable, **clean-room reference architectures** for Microsoft Power Platform. Each blueprint defines a generic schema, the design patterns that make it scale, its compliance alignment, and a build roadmap. None of them contain client data or tenant-specific details.

| Blueprint | Domain | Compliance focus |
|---|---|---|
| [**ServiceOps Sentinel™**](./ServiceOpsSentinel) | IT service desk with an isolated, immutable compliance audit stream. Includes a schema deployment script. | AU.L2-3.3.1 |
| [**AssetOrbit™**](./AssetOrbit) | Role-gated CMDB, hardware lifecycle auditing and ticket triage | CM.L2-3.4.1 |
| [**AssetOps™**](./AssetOps) | High-volume hardware provisioning with delegation-safe search across thousands of assets | CM.L2-3.4.1 · MP.L2-3.8.3 |
| [**AegisAccess™**](./AegisAccess) | Physical access control and badge float tracking | PE.L2-3.10.1 · AU.L2-3.3.1 |

## Shared design principles

- **Delegation-safe by default:** server-side queries and indexed columns so data isn't silently truncated past 2,000 rows
- **Decoupled UI state:** containers and state variables instead of hard-coded control references
- **Separated audit trail:** operational data and compliance logs live in isolated tables, which prevents circular triggers
- **Event-driven notifications:** Adaptive Cards go to the right Teams channel when something needs a person

## Quick start (ServiceOps Sentinel)

```powershell
Install-Module PnP.PowerShell -Scope CurrentUser
# Edit $SiteUrl in the script to point at a developer or sandbox site, then:
.\ServiceOpsSentinel\Deploy-ServiceOpsSchema.ps1
```

## License

[MIT](./LICENSE). The ™ product names are Syntengro Vision brand names and aren't covered by the license.

---

<sub>Built by <b>Alejandro (Alex) Cortez</b> · Founder &amp; Chief Solutions Architect, <a href="https://syntengrovision.com">Syntengro Vision</a> · San Diego, CA</sub>
