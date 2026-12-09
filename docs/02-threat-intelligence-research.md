# Phase 2 of 10 — Threat Intelligence Research

**Status:** Complete

## Group Identification

| Field | Research finding |
|---|---|
| Group | AppleJeus |
| MITRE ID | [G1049](https://attack.mitre.org/groups/G1049/) |
| Associated names | Gleaming Pisces, Citrine Sleet, UNC1720, UNC4736 |
| Reported mission | Generate and launder revenue to provide financial support to the North Korean government |
| Selected campaign | [3CX Supply Chain Attack (C0057)](https://attack.mitre.org/campaigns/C0057/) |

Associated names are tracking labels used across intelligence reporting. They should not be interpreted as proof that each label represents a separate organization or that every source uses the labels identically.

## Campaign Research — 3CX Supply Chain Attack

MITRE's campaign description documents a cascading, two-stage supply-chain compromise. The initial compromise involved a 3CX employee downloading and executing a trojanized, end-of-life version of X_Trader software from Trading Technologies. The activity is associated with UNC4736, a cluster linked in MITRE reporting to AppleJeus. The attackers subsequently compromised Windows and macOS build environments used to distribute the 3CX desktop application.

- **First seen:** November 2022
- **Last seen:** March 2023
- **Campaign ID:** C0057

## Selected Campaign Techniques

The following five techniques were selected for focused review. This is a sample for the portfolio project, not an exhaustive list of all techniques in the campaign.

| ATT&CK ID | Technique | Research note |
|---|---|---|
| [T1071.001](https://attack.mitre.org/techniques/T1071/001/) | Application Layer Protocol: Web Protocols | Web protocols used for command-and-control communications. |
| [T1217](https://attack.mitre.org/techniques/T1217/) | Browser Information Discovery | Browser-related information discovery. |
| [T1543.004](https://attack.mitre.org/techniques/T1543/004/) | Create or Modify System Process: Launch Daemon | macOS persistence through Launch Daemons. |
| [T1678](https://attack.mitre.org/techniques/T1678/) | Delay Execution | Delayed execution behavior. |
| [T1189](https://attack.mitre.org/techniques/T1189/) | Drive-by Compromise | Compromise through a user's interaction with a website. |

## Analyst Assessment — Supply-Chain Risk

The campaign demonstrates how an organization's security posture can be affected by its third-party software ecosystem. A compromise involving trusted software can provide an avenue into another organization's environment through an established trust or distribution relationship.

The use of end-of-life software highlights the importance of software lifecycle management, vendor risk assessment, dependency visibility, and monitoring of third-party software. The available campaign reporting does not, by itself, establish that Trading Technologies or 3CX lacked specific controls such as vulnerability scanning or patch management. Those would require separate evidence.

## Primary References

- [MITRE ATT&CK — AppleJeus (G1049)](https://attack.mitre.org/groups/G1049/)
- [MITRE ATT&CK — 3CX Supply Chain Campaign (C0057)](https://attack.mitre.org/campaigns/C0057/)
