<div align="center">

<img width="900" src="https://attack.mitre.org/theme/images/mitre_attack_logo.png" alt="MITRE ATT&CK logo"/>

# AppleJeus Threat Intelligence Report

**Adversary Research · MITRE ATT&CK Mapping · Cyber Risk Analysis**

[![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)](https://attack.mitre.org/)
[![Focus](https://img.shields.io/badge/Focus-Threat%20Intelligence-blue)](#project-overview)
[![Status](https://img.shields.io/badge/Project-In%20Progress-orange)](#investigation-progress)

</div>

---

## Project Overview

This project documents an open-source threat intelligence investigation into **AppleJeus (MITRE G1049)**, a North Korean-associated threat group. The investigation focuses on cryptocurrency-related operations, financial theft, and the group's documented cyber activity, including the 3CX supply-chain campaign (C0057).

Using the **MITRE ATT&CK Enterprise framework**, this project organizes publicly documented adversary behavior into tactics and techniques, reviews a documented attack lifecycle, and translates technical observations into organizational risk and defensive recommendations.

The project is structured as a ten-phase investigation. Each phase produces a supporting document and is added to this repository as research is completed.

## Project Objectives

- Research and profile the AppleJeus threat group and its associated names.
- Review publicly documented campaigns and threat intelligence.
- Map observed adversary behavior to MITRE ATT&CK tactics and techniques.
- Reconstruct a documented campaign from sourced reporting.
- Review indicators of compromise (IOCs) and relevant observables.
- Assess vulnerabilities, exposure, and potential business impact.
- Develop detection, mitigation, and risk-reduction recommendations.
- Communicate findings in a concise, evidence-based threat report.

## Frameworks, Platforms & Intelligence Sources

- **MITRE ATT&CK Enterprise** — adversary tactics, techniques, groups, software, and campaigns.
- **NIST Cybersecurity Framework** — organizational cybersecurity risk context.
- **NIST SP 800-53** — security and privacy control reference.
- **CISA, FBI, and U.S. Department of the Treasury** — government threat advisories.
- **Open-source threat intelligence** — campaign reporting and technical references.

## Investigation Progress

| Phase | Investigation Area | Status | Documentation |
|---|---|---|---|
| 01 | Threat Selection | Complete | [01-threat-selection](docs/01-threat-selection.md) |
| 02 | Threat Intelligence Research | Complete | [02-threat-intelligence-research](docs/02-threat-intelligence-research.md) |
| 03 | Threat Actor Profile | Complete | [03-threat-actor-profile](docs/03-threat-actor-profile.md) |
| 04 | MITRE ATT&CK Mapping | Complete — initial mapping | [04-mitre-attack-mapping](docs/04-mitre-attack-mapping.md) |
| 05 | Attack Lifecycle Analysis | Complete | [05-attack-lifecycle](docs/05-attack-lifecycle.md) |
| 06 | Indicators of Compromise | Next | [06-indicators-of-compromise](docs/06-indicators-of-compromise.md) |
| 07 | Vulnerability & Exposure Assessment | Pending | [07-vulnerability-exposure-assessment](docs/07-vulnerability-exposure-assessment.md) |
| 08 | Risk Assessment | Pending | [08-risk-assessment](docs/08-risk-assessment.md) |
| 09 | Detection & Mitigation | Pending | [09-detection-mitigation](docs/09-detection-mitigation.md) |
| 10 | Final Threat Report | Pending | [10-final-report](docs/10-final-report.md) |

## Visual Investigation Maps

These Mermaid diagrams are embedded directly in the project overview so readers can review the key findings without navigating to separate diagram pages. The editable diagram source files remain in the repository's `diagrams/` directory.

### 3CX Attack Lifecycle

The flowchart follows the reported progression of the cascading 3CX supply-chain compromise. It uses alternating rows and right-angle turns to keep the diagram compact.

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        S(["START"]) --> A["Trojanized X_TRADER<br/>application"] --> B["Employee endpoint<br/>compromised"] --> C["Corporate credentials<br/>obtained"]
    end

    subgraph R2[" "]
        direction RL
        D["VPN access to 3CX<br/>corporate network"] --> E["Credential harvesting<br/>and lateral movement"] --> F["Build environments<br/>compromised"]
    end

    subgraph R3[" "]
        direction LR
        G["Windows: TAXHAUL and COLDCAT<br/>macOS: POOLRAT"] --> H["3CX installers<br/>trojanized and distributed"] --> I(["CUSTOMER<br/>EXPOSURE"])
    end

    C --> D
    F --> G

    style S fill:#8054e8,color:#fff,stroke:#8054e8
    style I fill:#8054e8,color:#fff,stroke:#8054e8
    style A fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style B fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style C fill:#a9df9b,color:#222,stroke:#8acb7b
    style D fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style E fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style F fill:#a9df9b,color:#222,stroke:#8acb7b
    style G fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style H fill:#a9df9b,color:#222,stroke:#8acb7b
```

### MITRE ATT&CK Technique Relationship Map

The diagram organizes three independent technique references. Dotted connectors indicate association with the selected AppleJeus behavior set, not a chronological sequence or proof that all three behaviors occurred in the 3CX campaign.

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        S(["APPLEJEUS<br/>BEHAVIOR REFERENCES"]) --> A["T1657<br/>Financial Theft<br/><br/>Impact"]
    end

    subgraph R2[" "]
        direction RL
        B["T1027<br/>Obfuscated Files<br/>or Information<br/><br/>Defense Evasion"]
    end

    subgraph R3[" "]
        direction LR
        C["T1102.001<br/>Web Service:<br/>Dead Drop Resolver<br/><br/>Command and Control"]
    end

    S -.-> B
    S -.-> C

    style S fill:#8054e8,color:#fff,stroke:#8054e8
    style A fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style B fill:#f5d77e,color:#222,stroke:#e5bd55
    style C fill:#a9df9b,color:#222,stroke:#8acb7b
```

**Mapping caveats:** T1657 is a group-level behavior in this selected mapping, not a demonstrated step in the 3CX supply-chain sequence. Encryption alone does not prove every encrypted artifact is malicious or evasive. GitHub is a legitimate service that can be abused as a dead-drop resolver.

## Repository Guide

- **[docs/](docs/)** — phase-by-phase investigation notes and analysis.
- **[mappings/](mappings/)** — consolidated ATT&CK and risk/control mappings.
- **[diagrams/](diagrams/)** — editable Mermaid source for the visual investigation maps.
- **[references/](references/)** — source register and supporting intelligence references.

## Key Intelligence References

- [MITRE ATT&CK — AppleJeus (G1049)](https://attack.mitre.org/groups/G1049/)
- [MITRE ATT&CK — 3CX Supply Chain Campaign (C0057)](https://attack.mitre.org/campaigns/C0057/)
- [MITRE ATT&CK — AppleJeus Malware (S0584)](https://attack.mitre.org/software/S0584/)
- [CISA](https://www.cisa.gov/)
- [Federal Bureau of Investigation](https://www.fbi.gov/)
- [U.S. Department of the Treasury](https://home.treasury.gov/)

## Research Standards & Disclaimer

This is an independent educational and portfolio research project based on publicly available information. It does not claim access to private incident data or direct observation of an affected environment.

Findings are separated into:
- **Documented facts** — claims directly supported by cited intelligence sources.
- **Analyst assessments** — reasoned interpretations of documented facts, identified as analysis.
- **Hypotheses / unknowns** — plausible explanations that are not established by the available evidence.

MITRE ATT&CK mappings are used as references for observed behaviors; technique inclusion does not imply that every technique occurred in every AppleJeus operation. This project is not an attribution determination or a claim that any specific organization is compromised.

---

**Project status:** Active — Phases 1–5 documented; Phase 6 next.
