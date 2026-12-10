# MITRE ATT&CK Technique Relationship Map

**Scope:** Selected AppleJeus behaviors documented in Phase 4. The diagram organizes independent technique references in a compact, turning layout. Dotted connectors indicate association with the selected AppleJeus behavior set, not a chronological sequence or proof that all three behaviors occurred in the 3CX campaign.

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
