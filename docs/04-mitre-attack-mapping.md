# Phase 4 of 10 — MITRE ATT&CK Mapping

**Status:** Complete — initial three-technique mapping

## Objective

Map selected AppleJeus behaviors to the MITRE ATT&CK Enterprise framework. A tactic describes the adversary's objective; a technique describes the method used to pursue that objective. The mapping should be tied to the specific use description and source context.

## Selected Technique Mapping

| ATT&CK ID | Technique | Tactic | Observed behavior / use |
|---|---|---|---|
| [T1657](https://attack.mitre.org/techniques/T1657/) | Financial Theft | Impact | AppleJeus has targeted cryptocurrency-related activity with the objective of stealing digital assets. |
| [T1027](https://attack.mitre.org/techniques/T1027/) | Obfuscated Files or Information | Defense Evasion | In the 3CX campaign reporting, encrypted/obfuscated payload information is associated with components including ICONSTEALER and VEILEDSIGNAL. |
| [T1102.001](https://attack.mitre.org/techniques/T1102/001/) | Web Service: Dead Drop Resolver | Command and Control | During the 3CX campaign, a GitHub repository hosted icon files containing a command-and-control URL. |

## Analyst Notes

- These three techniques represent distinct behaviors and are not necessarily consecutive steps in one attack chain.
- The group profile includes additional techniques. This table is a selected sample for a focused portfolio exercise, not an exhaustive list.
- AES-256-GCM is an encryption mode. Its use to encrypt payload data may support an obfuscation mapping in the documented context; encryption alone should not be treated as proof that every encrypted artifact is malicious or evasive.
- GitHub is a legitimate web service. Its use as a dead-drop resolver illustrates how trusted services can be repurposed for command-and-control infrastructure.

## Technique References

- [T1657 — Financial Theft](https://attack.mitre.org/techniques/T1657/)
- [T1027 — Obfuscated Files or Information](https://attack.mitre.org/techniques/T1027/)
- [T1102.001 — Dead Drop Resolver](https://attack.mitre.org/techniques/T1102/001/)

## Next Work

As later phases identify additional relevant behaviors, this mapping will be expanded and consolidated in [the ATT&CK mapping register](../mappings/attack-technique-mapping.md).
