# Architecture

These simplified diagrams describe security boundaries. Labels are generic, and line placement does not represent the physical topology or firewall configuration.

## Local operations

```mermaid
flowchart LR
    Browser["Dedicated browser profile"] -->|"Local application"| HQ["Operations workspace"]
    Inventory["Desktop inventory helper"] -->|"Observation snapshot"| HQ
    HQ -->|"Verified TLS and audit-only API"| Virtual["Virtualisation management plane"]
    HQ --> State["Local application state"]
    State --> Archive["Private backup and isolated restore drill"]
    Browser --> Profile["Private browser backup"]
```

The dashboard has a loopback-only listener. Its container runs without elevated privileges, uses a read-only root filesystem and has no Docker socket mount. A scoped local inventory helper supplies observations. Separate private configuration and CA trust are attached read-only. The virtualisation credential supports resource observation only.

## Authorised lab and detection

```mermaid
flowchart LR
    Admin["Trusted operator"] -->|"Approved session"| Range["Isolated training range"]
    Admin -->|"Separate management access"| Management["Lab management"]
    Range -->|"Lab telemetry"| Collector["Event collection"]
    Collector --> SIEM["Detection and triage"]
    SIEM --> Report["Sanitised evidence and retest notes"]
```

The management plane and training targets serve different roles. Detection work uses authorised lab telemetry or synthetic fixtures. Evidence publication uses generic diagrams and sanitised results, with no target details, credential material or exploitation artefacts.
