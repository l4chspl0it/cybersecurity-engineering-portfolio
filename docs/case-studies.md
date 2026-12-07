# Implementation case studies

## 1. Consolidate an operations workspace

**Problem** — Overlapping dashboards, standalone tools and prototype workflows made routine use harder.

**Decision** — Consolidate operational views into 11 destinations. Move retired records behind read-only recovery and keep the original browser profile and application state. Preserve specific navigation shortcuts only where they lead to retained workflows.

**Verification** — Production showed only the intended catalogue and search results. Firefox checks measured sidebar and control geometry at five widths. Recovery remained available for archived records while retired mutation endpoints returned unavailable.

**Retained workflows** — CodeLens opens a local source analysis workbench for single-file snippets. Its security findings are leads for manual review. The earlier portfolio also documented a threat intelligence feed dashboard. The retained Command Centre provides cached briefings, threat feeds and source freshness for analyst review.

## 2. Collect infrastructure health with least privilege

**Problem** — Useful visibility into virtualisation resources did not require management or console access.

**Decision** — Use a dedicated privilege-separated token with audit-only grants, a separately trusted CA, and hostname or IP verification. Keep the application container unprivileged. Distinguish resource health from collector coverage, freshness and expected stopped state.

**Verification** — Checked effective audit rights and certificate validation from the application container. Confirmed fresh node, storage and guest observations. A private baseline covered approved build inputs and a receipt tied to an actual restore established backup verification.

## 3. Build offline assessment and planning tools

**Problem** — Vulnerability scoring and subnet planning needed repeatable outputs and transparent assumptions.

**Decision** — Keep CVSS 3.1 and 4.0 assessment in the browser. Separate vendor vectors from analyst assessments and keep technical severity distinct from remediation priority. For network planning, validate CIDR and VLAN constraints and state the limits of stateless IPv4 ACL review.

**Verification** — Ran scoring fixtures and the practical workspace tests. Compared CVSS 4.0 with the FIRST reference calculator and validation data. Checked invalid vectors, planning outputs and exports.

**Topology simulation** — The toolkit retains access to the NetLab browser simulator and its saved topologies. The simulator lets users explore network paths without changing physical infrastructure.

## 4. Make a scoped database security change

**Problem** — A separate study application's PostgreSQL port was published more broadly than its host-run client needed.

**Decision** — Restrict host publication to loopback. Preserve the existing database volume, credentials, data and disabled optional engine. Prove the rollback procedure and perform same-series patching separately.

**Verification** — A transaction-consistent backup restored in isolation. All 16 table fingerprints matched after cutover, and existing authenticated local access worked. Application-level sign-in and grading remained outside the verified result.

## 5. Document authorised lab and detection work

BREACH//LAB is a self-hosted training range. Historical records document forwarding selected Linux lab telemetry to Splunk, alongside separate Active Directory and Windows telemetry setup. The investigation workflow starts with an expected event, checks ingestion and timestamps, and compares the observation with the proposed detection. These records support telemetry and setup claims. Detection coverage remains unverified.

**Operational lesson** — Use explicit startup and shutdown controls for training workloads. Verify network isolation with boundary checks and confirm telemetry delivery with a fresh event. Each check answers a different operational question.

## 6. Recover a template and provision DRACARYS

**Problem** — A Windows base image needed in-place servicing and template validation. The first boot initially appeared unavailable, and earlier network observations could be mistaken for current guest state.

**Decision** — Keep the existing build, verify graceful shutdown after Sysprep before converting the template, and test a clone before provisioning. Use the guest agent and authenticated management response to distinguish delayed Windows setup from a connectivity issue. Treat directory DNS and read-only inventory as specific acceptance checks.

**Evidence** — The operating guide records Sysprep and shutdown, a successful clone guest-agent and authenticated management check, and a later observation of three running guests with authoritative directory DNS and LDAP and Kerberos discovery records. The owner confirmed provisioning completion. Those observations cover guest availability and directory discovery. Current member trust and authenticated access on the deployed guests were outside the documented checks. Challenge completion is unverified and is outside this case study.
