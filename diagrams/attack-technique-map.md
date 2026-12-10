# MITRE ATT&CK Technique Map

**Scope:** Selected AppleJeus behaviors documented in Phase 4. This is a technique reference map, not a chronological attack chain.

```mermaid
flowchart LR
    subgraph Impact["Impact"]
        T1657["T1657<br/>Financial Theft"]
        B1["Cryptocurrency-related<br/>financial theft activity"]
        T1657 --> B1
    end

    subgraph DefenseEvasion["Defense Evasion"]
        T1027["T1027<br/>Obfuscated Files or Information"]
        B2["Encrypted or obfuscated<br/>payload information"]
        T1027 --> B2
    end

    subgraph CommandControl["Command and Control"]
        T1102001["T1102.001<br/>Web Service: Dead Drop Resolver"]
        B3["GitHub-hosted icon files<br/>containing a C2 URL"]
        T1102001 --> B3
    end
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
