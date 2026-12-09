# AppleJeus — MITRE ATT&CK Technique Mapping Register

This register consolidates the selected techniques documented in the investigation. It is a curated subset, not an exhaustive list of group behavior.

| Group | Campaign | Tactic | Technique ID | Technique | Observed use / notes |
|---|---|---|---|---|---|
| [AppleJeus (G1049)](https://attack.mitre.org/groups/G1049/) | Group-level reporting | Impact | [T1657](https://attack.mitre.org/techniques/T1657/) | Financial Theft | Cryptocurrency-related financial theft. |
| AppleJeus / UNC4736 reporting | [3CX (C0057)](https://attack.mitre.org/campaigns/C0057/) | Defense Evasion | [T1027](https://attack.mitre.org/techniques/T1027/) | Obfuscated Files or Information | Encrypted/obfuscated payload information in campaign reporting. |
| AppleJeus / UNC4736 reporting | [3CX (C0057)](https://attack.mitre.org/campaigns/C0057/) | Command and Control | [T1102.001](https://attack.mitre.org/techniques/T1102/001/) | Web Service: Dead Drop Resolver | GitHub-hosted icon files containing a C2 URL. |

## Mapping Quality Notes

- The group and campaign records are not interchangeable. Record whether a behavior is attributed to the group generally or to a specific campaign.
- T1657 is a group-level behavior selected for this project; do not imply it occurred in the 3CX campaign.
- Add new rows only after checking the ATT&CK page's specific use description and supporting reference.
