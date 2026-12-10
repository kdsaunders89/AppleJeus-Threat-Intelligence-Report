# MITRE ATT&CK Technique Sequence Diagram

**Scope:** Selected AppleJeus behaviors documented in Phase 4. This visualization uses parallel branches to organize independent technique references; it does **not** represent a chronological attack chain or assert that all three behaviors occurred in the 3CX campaign.

```mermaid
sequenceDiagram
    participant R as Threat Intelligence Reporting
    participant T1657 as T1657 - Financial Theft
    participant T1027 as T1027 - Obfuscated Files
    participant T1102 as T1102.001 - Dead Drop Resolver

    par Group-level financial activity
        R-->>T1657: AppleJeus activity involving cryptocurrency-related financial theft
    and Payload obfuscation context
        R-->>T1027: Encrypted or obfuscated payload information reported
    and Command-and-control reference
        R-->>T1102: GitHub-hosted icon files contained a C2 URL
    end

    Note over T1657,T1102: Independent behavior references, not sequential campaign stages
```

## Technique reference

| ATT&CK ID | Technique | Tactic | Documented context in this project |
|---|---|---|---|
| [T1657](https://attack.mitre.org/techniques/T1657/) | Financial Theft | Impact | AppleJeus activity involving cryptocurrency-related financial theft. |
| [T1027](https://attack.mitre.org/techniques/T1027/) | Obfuscated Files or Information | Defense Evasion | 3CX reporting describes encrypted/obfuscated payload information associated with components including ICONSTEALER and VEILEDSIGNAL. |
| [T1102.001](https://attack.mitre.org/techniques/T1102/001/) | Web Service: Dead Drop Resolver | Command and Control | A GitHub repository hosted icon files containing a command-and-control URL. |

## Analyst notes

- The three techniques represent distinct behaviors and are **not necessarily consecutive steps** in one attack chain.
- T1657 is a group-level behavior in this selected mapping; it is not presented as a demonstrated step in the 3CX supply-chain sequence.
- Encryption alone does not prove that every encrypted artifact is malicious or evasive. Interpret T1027 in the context of the specific reporting.
- GitHub is a legitimate service that can be abused as a dead-drop resolver. The use of a legitimate service does not make the activity benign.

## Source document

- [Phase 4 — MITRE ATT&CK Mapping](../docs/04-mitre-attack-mapping.md)
- [MITRE ATT&CK — AppleJeus (G1049)](https://attack.mitre.org/groups/G1049/)
- [MITRE ATT&CK — 3CX Supply Chain Campaign (C0057)](https://attack.mitre.org/campaigns/C0057/)
