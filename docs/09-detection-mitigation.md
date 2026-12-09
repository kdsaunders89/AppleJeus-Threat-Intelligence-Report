# Phase 9 of 10 — Detection & Mitigation

**Status:** Pending

## Objective

Develop defensive recommendations tied to observed techniques and the risk scenarios identified in Phase 8.

## Defensive Mapping Template

| ATT&CK behavior / risk | Detection opportunity | Mitigation / control | Relevant framework reference |
|---|---|---|---|
| T1027 — Obfuscated Files or Information | Review suspicious process behavior, file writes, and endpoint telemetry | Endpoint protection, application control, security monitoring | NIST SP 800-53; NIST CSF |
| T1102.001 — Dead Drop Resolver | Monitor unusual use of public web services and suspicious outbound destinations | Egress controls, DNS/proxy monitoring, threat-informed alerting | NIST SP 800-53; NIST CSF |
| T1657 — Financial Theft | Monitor unusual transaction patterns and high-risk asset movements | Strong custody controls, multi-party approvals, transaction monitoring | NIST SP 800-53; NIST CSF |
| Supply-chain compromise | Review build pipeline integrity, dependency changes, and software provenance | CI/CD hardening, code signing, supplier assurance, least privilege | NIST SP 800-53; NIST CSF |

## Notes

Recommendations are candidate safeguards. Their suitability depends on organizational architecture, business needs, and risk tolerance. Map exact NIST control identifiers only after verifying the control text and applicability.

## Findings

To be completed during Phase 9.
