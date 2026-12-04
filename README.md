# Cybersecurity engineering portfolio

I build and operate defensive security systems in a private lab. My focus is making security controls verifiable. I use scoped access, repeatable acceptance checks and tested rollback to turn architecture decisions into systems an operator can maintain.

**Cyber HQ is my flagship project.** It brings infrastructure health, vulnerability assessment and network planning into one local workspace. Its GUARDIAN monitor collects virtualisation health through an expiring, privilege-separated audit credential. It verifies the endpoint against a dedicated CA, separates stale observations from live findings, and links backup status to evidence from an isolated restore.

## Selected work

| Work | What it demonstrates |
| --- | --- |
| Cyber HQ and GUARDIAN | Consolidating operations into 11 workspaces, applying least-privilege monitoring, and separating live health, stale data and recovery evidence. |
| CVSS Explorer and Network Engineering Toolkit | Building reproducible offline assessment and planning workflows with reference fixtures, input validation and clear scope boundaries. |
| DRACARYS provisioning and recovery | Recovering a Windows template in place, validating first boot, and using directory DNS and scoped inventory as deployment evidence. The owner confirmed provisioning completion. |
| Isolated home lab and BREACH//LAB | Keeping authorised training environments separate from the management plane. Documenting telemetry, evidence and retest criteria. |
| Secure software delivery and infrastructure automation | Scoped lifecycle tooling, protected build inputs, tested rollback, dependency maintenance and documented acceptance. |

## Evidence highlights

- Verified the 11 retained Cyber HQ workspaces in a disposable Firefox profile across five viewport widths.
- Matched 4,096 generated vectors per CVSS version against FIRST reference calculations. Additional CVSS 4.0 checks matched all 270 MacroVectors and 41,270 scored vectors in the pinned validation data.
- A verified recovery drill matched 849 files and passed 26 SQLite integrity checks.
- A PostgreSQL security change preserved the data volume, access settings and fingerprints for all 16 application tables.

Read the [case studies](docs/case-studies.md), [architecture diagrams](docs/architecture.md), [skills matrix](docs/skills-matrix.md), and [verification evidence](docs/verification.md). [Attribution and media guidance](docs/attribution-and-media.md) covers third-party technology and proposed screenshots.

## AI-assisted engineering

AI assisted with code and documentation drafting, test preparation, and organising troubleshooting evidence. The results cited here come from recorded checks or are explicitly marked as owner confirmation. The project owner approved operational scope and deployment decisions.

The examples describe lab work. The diagrams use fictional topology labels. The portfolio includes original write-ups and no operational configuration, private records or third-party source.

## Licence

Original prose and architecture diagrams are licensed under [CC BY 4.0](LICENSE). See [attribution](docs/attribution-and-media.md#portfolio-licence) for reuse and third-party terms.
