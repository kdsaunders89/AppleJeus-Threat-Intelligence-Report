<img width="1754" height="897" alt="AppleJeus_ 3CX Supply Chain Attack" src="https://github.com/user-attachments/assets/250874c3-9dcf-4101-83f3-9536eca545a6" />


## Project Overview

## Overview

Have you ever been squeezed for information? Well, let me tell you a story about how that very thing happened on a much larger scale.

It started with a group known as **AppleJeus (MITRE G1049)**, a North Korean-associated threat group whose documented activities involved cryptocurrency operations, financial theft, and cyber operations. But this wasn't simply a story about stealing information. It was also about exploiting trust, targeting financial opportunities, and using cyberattacks to accomplish larger objectives.

One incident that brings this story into focus is the **3CX supply-chain campaign (C0057)**. Imagine trusting a piece of software, only to discover that the very software you rely on has become part of a cyberattack.

So, how did it happen? What techniques were used? And more importantly, what can organizations learn from it?

Using the **MITRE ATT&CK Enterprise framework**, this investigation follows the publicly documented activity, maps the adversary's tactics and techniques, examines the attack lifecycle, and turns those findings into organizational risks and defensive recommendations.

The story unfolds across **ten phases of investigation**. Each phase builds on the previous one, documenting the evidence and connecting the pieces to reveal a clearer picture of the threat, how it operated, and what organizations can do to defend themselves.

Using the **MITRE ATT&CK Enterprise framework**, this project organizes publicly documented adversary behavior into tactics and techniques, reviews a documented attack lifecycle, and translates technical observations into organizational risk and defensive recommendations.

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
| 06 | Indicators of Compromise | Complete | [06-indicators-of-compromise](docs/06-indicators-of-compromise.md) |
| 07 | Vulnerability & Exposure Assessment | Complete | [07-vulnerability-exposure-assessment](docs/07-vulnerability-exposure-assessment.md) |
| 08 | Risk Assessment | Complete | [08-risk-assessment](docs/08-risk-assessment.md) |
| 09 | Detection & Mitigation | Complete | [09-detection-mitigation](docs/09-detection-mitigation.md) |
| 10 | Final Threat Report | Complete | [10-final-report](docs/10-final-report.md) |
## Visual Investigation Maps

The investigation uses illustrated, comic-book-style infographics to make complex technical findings easier to follow. Characters and speech bubbles are storytelling devices; dialogue is illustrative and is not presented as a quotation from a real person. The visuals summarize sourced findings and preserve the distinction between documented activity and analyst interpretation.

### 3CX Attack Lifecycle

The infographic traces the cascading supply-chain compromise from the trojanized X_TRADER application through the employee endpoint, corporate access, build environments, trojanized 3CX installers, and downstream customer exposure.

<img width="1754" height="897" alt="3CX Attack Lifecycle Infographic" src="https://github.com/user-attachments/assets/89f8ea7f-f2d9-47a6-8334-c890e6795095" />

**Attack stages**

1. **Initial compromise:** A 3CX employee installed a trojanized X_TRADER application. VEILEDSIGNAL was associated with this initial endpoint compromise.
2. **Corporate access:** Stolen corporate credentials were used for VPN authentication to the 3CX environment, followed by credential harvesting and lateral movement.
3. **Build compromise:** TAXHAUL and COLDCAT were identified in the Windows build environment; POOLRAT was identified on the macOS build server.
4. **Downstream distribution:** Trojanized 3CX desktop installers were distributed to customers. SUDDENICON and follow-on payload activity are associated with this downstream stage.

**Malware distinction:** VEILEDSIGNAL was part of the initial X_TRADER compromise, not the customer-facing 3CX installer payload. Do not conflate it with SUDDENICON or ICONICSTEALER.

**Sources:** [MITRE ATT&CK — 3CX Supply Chain Campaign (C0057)](https://attack.mitre.org/campaigns/C0057/), [3CX — Mandiant Security Update](https://www.3cx.com/blog/news/mandiant-security-update2/), [Mandiant / Google Cloud — 3CX Software Supply Chain Compromise](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise), and [3CX — Mandiant Initial Results](https://www.3cx.com/blog/news/mandiant-initial-results/).

### MITRE ATT&CK Technique Relationship Map

This infographic presents three selected behavior references: T1657, T1027, and T1102.001. They are independent technique references, not a chronological sequence. T1657 is group-level context and is not presented as a demonstrated step in the 3CX supply-chain sequence.

<img width="1752" height="897" alt="MITRE ATT&CK Technique Map" src="https://github.com/user-attachments/assets/5555aa8e-2ba1-4bca-a877-97955c2fb7cc" />

| ATT&CK ID | Technique | Tactic | Documented context |
|---|---|---|---|
| [T1657](https://attack.mitre.org/techniques/T1657/) | Financial Theft | Impact | AppleJeus activity involving cryptocurrency-related financial theft. This is group-level context, not a demonstrated step in the 3CX supply-chain sequence. |
| [T1027](https://attack.mitre.org/techniques/T1027/) | Obfuscated Files or Information | Defense Evasion | 3CX reporting describes encrypted or obfuscated payload information associated with components including ICONSTEALER and VEILEDSIGNAL. |
| [T1102.001](https://attack.mitre.org/techniques/T1102/001/) | Web Service: Dead Drop Resolver | Command and Control | A GitHub repository hosted icon files containing a command-and-control URL. |

**Analyst notes**

- The three techniques represent distinct behaviors and are **not necessarily consecutive steps** in one attack chain.
- Encryption alone does not prove that every encrypted artifact is malicious or evasive. Interpret T1027 in the context of the specific reporting.
- GitHub is a legitimate service that can be abused as a dead-drop resolver. Its use does not automatically make the activity malicious; analysts need to investigate what is being accessed and why.
- Technique inclusion does not imply that every behavior occurred in every AppleJeus operation.

**Sources:** [MITRE ATT&CK — AppleJeus (G1049)](https://attack.mitre.org/groups/G1049/), [MITRE ATT&CK — 3CX Supply Chain Campaign (C0057)](https://attack.mitre.org/campaigns/C0057/), [T1657](https://attack.mitre.org/techniques/T1657/), [T1027](https://attack.mitre.org/techniques/T1027/), and [T1102.001](https://attack.mitre.org/techniques/T1102/001/).

## Key Intelligence References

- [MITRE ATT&CK — AppleJeus (G1049)](https://attack.mitre.org/groups/G1049/)
- [MITRE ATT&CK — 3CX Supply Chain Campaign (C0057)](https://attack.mitre.org/campaigns/C0057/)
- [MITRE ATT&CK — AppleJeus Malware (S0584)](https://attack.mitre.org/software/S0584/)
- [CISA](https://www.cisa.gov/)
- [Federal Bureau of Investigation](https://www.fbi.gov/)
- [U.S. Department of the Treasury](https://home.treasury.gov/)

## Repository Guide

- **[docs/](docs/)** — phase-by-phase investigation notes and analysis.
- **[mappings/](mappings/)** — consolidated ATT&CK and risk/control mappings.
- **[references/](references/)** — source register and supporting intelligence references.

## Research Standards & Disclaimer

This is an independent educational and portfolio research project based on publicly available information. It does not claim access to private incident data or direct observation of an affected environment.

Findings are separated into:
- **Documented facts** — claims directly supported by cited intelligence sources.
- **Analyst assessments** — reasoned interpretations of documented facts, identified as analysis.
- **Hypotheses / unknowns** — plausible explanations that are not established by the available evidence.

MITRE ATT&CK mappings are used as references for observed behaviors; technique inclusion does not imply that every technique occurred in every AppleJeus operation. This project is not an attribution determination or a claim that any specific organization is compromised.

---

**Project status:** Complete — All 10 investigation phases are complete.
