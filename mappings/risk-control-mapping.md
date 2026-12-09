# Risk & Control Mapping Register

**Status:** Initial template — populate during Phases 7–9.

| Threat behavior | Potential organizational exposure | Potential business impact | Candidate defensive control |
|---|---|---|---|
| Third-party software compromise | Weak supplier assurance or untracked dependencies | Downstream compromise, service disruption, data exposure | Supplier risk assessment, software inventory, software provenance |
| Build pipeline compromise | Excessive build-system privileges or insufficient pipeline monitoring | Malicious software distribution | CI/CD isolation, least privilege, signed builds, integrity verification |
| Abuse of web services for C2 | Inadequate egress monitoring | Undetected command-and-control communications | DNS/proxy monitoring, egress filtering, endpoint detection |
| Cryptocurrency theft | Weak digital asset custody or transaction approvals | Financial loss and operational disruption | Multi-party authorization, secure custody, transaction monitoring |

Candidate controls must be tailored to the organization's environment and validated against authoritative framework text before final reporting.
