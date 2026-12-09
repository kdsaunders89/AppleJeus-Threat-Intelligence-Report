# Phase 6 of 10 — Indicators of Compromise

**Status:** Complete

## Objective

Collect publicly reported indicators associated with the 3CX supply-chain campaign and related malware. The indicators are organized by type and attack stage so investigators do not confuse the initial X_TRADER compromise with the later 3CX customer compromise.

An indicator of compromise (IOC) is an observable artifact that may help identify malicious activity. An IOC is a lead for investigation, not proof of compromise by itself.

## 1. File Hashes and Host-Based Indicators

### Initial compromise and 3CX corporate environment

| File / artifact | Indicator | Associated activity | Source | Confidence / context |
|---|---|---|---|---|
| `X_TRADER_r7.17.90p608.exe` | SHA256: `fbc50755913de619fb830fb95882e9703dbfda67dbd0f75bc17eadc9eda61370` | Trojanized X_TRADER installer associated with the initial employee endpoint compromise and VEILEDSIGNAL. | [3CX Mandiant Security Update, Apr. 20, 2023](https://www.3cx.com/blog/news/mandiant-security-update2/) | High — explicitly published by 3CX from Mandiant's investigation. |
| `Setup.exe` | SHA256: `6e11c02485ddd5a3798bf0f77206f2be37487ba04d3119e2d5ce12501178b378` | Additional file indicator published in the 3CX incident IOC list. | [3CX Mandiant Security Update, Apr. 20, 2023](https://www.3cx.com/blog/news/mandiant-security-update2/) | High as a reported IOC; the cited list does not provide a detailed role for this filename. |
| `MsMpEng.exe` | SHA256: `24d5dd3006c63d0f46fb33cbc1f576325d4e7e03e3201ff4a3c1ffa604f1b74a` | Renamed Fast Reverse Proxy (FRP) tool used by the threat actor for lateral movement within the 3CX environment. | [3CX Mandiant Security Update, Apr. 20, 2023](https://www.3cx.com/blog/news/mandiant-security-update2/) | High — explicitly described in the incident report. |

The 3CX report also published these supplementary identifiers:

- X_TRADER installer SHA1: `ced671856bbaef2f1878a2469fb44e9be8c20055`
- X_TRADER installer MD5: `ef4ab22e565684424b4142b1294f1f4d`
- Setup.exe SHA1: `3bda9ca504146ad5558939de9fece0700f57c1c0`
- Setup.exe MD5: `00a43d64f9b5187a1e1f922b99b09b77`
- MsMpEng.exe SHA1: `d7ba13662fbfb254acaad7ae10ad51e0bd631933`
- MsMpEng.exe MD5: `19dbffec4e359a198daf4ffca1ab9165`
- Code-signing certificate serial number associated with the malicious X_TRADER installer: `9599605970805149948`

### Downstream 3CX customer compromise

| File / artifact | Indicator | Associated activity | Source | Confidence / context |
|---|---|---|---|---|
| `infostealer.dll` | SHA256: `e2ef455e92b3cb5a4c0f3093191d0bfb4fe3ff961e2a403feaa26060a298c70f` | ICONICSTEALER sample included in the 3CXDesktopApp supply-chain attack. CISA reported that it collected browser information for exfiltration by a separate malicious component. | [CISA MAR-10435108.r1.v1, Apr. 18, 2023](https://www.cisa.gov/sites/default/files/2023-04/MAR-10435108.r1.v1.WHITE_.pdf) | High — CISA malware analysis report. |

Other public research published hashes for trojanized 3CX DesktopApp installers and client libraries. Elastic Security Labs reported the following examples:

| Platform / file | SHA256 | Context |
|---|---|---|
| Windows client | `dde03348075512796241389dfea5560c20a3d2a2eac95c894e7bbed5e85a0acc` | Potentially impacted 3CXDesktopApp client. |
| Windows installer `3cxdesktopapp-18.12.407.msi` | `aa124a4b4df12b34e74ee7f6c683b2ebec4ce9a8edcf9be345823b4fdcf5d868` | Installer associated with affected Windows version. |
| Windows client | `fad482ded2e25ce9e1dd3d3ecc3227af714bdfbbde04347dbc1b21d6a3670405` | Potentially impacted 3CXDesktopApp client. |
| Windows installer `3cxdesktopapp-18.12.416.msi` | `59e1edf4d82fae4978e97512b0331b7eb21dd4b838b850ba46794d9c7a2c0983` | Installer associated with affected Windows version. |
| macOS client | `92005051ae314d61074ed94a52e76b1c3e21e7f0e8c1d1fdd497a006ce45fa61` | Potentially impacted 3CXDesktopApp client. |
| macOS installer `3CXDesktopApp-18.11.1213.dmg` | `5407cda7d3a75e7b1e030b1f33337a56f293578ffa8b3ae19c671051ed314290` | Installer associated with affected macOS version. |
| macOS client | `b86c695822013483fa4e2dfdf712c5ee777d7b99cbad8c2fa2274b133481eadb` | Potentially impacted 3CXDesktopApp client. |
| macOS installer `3cxdesktopapp-latest.dmg` | `e6bbc33815b9f20b0cf832d7401dd893fbc467c800728b5891336706da0dbcec` | Installer associated with affected macOS version. |

Source: [Elastic Security Labs — SUDDENICON supply-chain attack](https://www.elastic.co/security-labs/threat-command/elastic-users-protected-from-suddenicon-supply-chain-attack). Treat these as historical, source-reported indicators and validate against the exact software version and environment before operational use.

## 2. Network Indicators

### Command-and-control URL reported by 3CX

`www.tradingtechnologies[.]com/trading/order-management`

3CX reported that malware within its environment used this URL as additional command-and-control infrastructure. The domain is defanged with `[.]` to prevent accidental navigation.

Source: [3CX Mandiant Security Update, Apr. 20, 2023](https://www.3cx.com/blog/news/mandiant-security-update2/).

### Additional domains reported in SUDDENICON research

Elastic Security Labs published a list of potentially malicious domains associated with analysis of the 3CXDesktopApp incident. Examples include:

- `akamaicontainer[.]com`
- `azuredeploystore[.]com`
- `dunamistrd[.]com`
- `journalide[.]org`
- `msedgepackageinfo[.]com`
- `msstorageboxes[.]com`
- `officeaddons[.]com`
- `officestoragebox[.]com`
- `pbxcloudeservices[.]com`
- `pbxphonenetwork[.]com`
- `sourceslabs[.]com`
- `visualstudiofactory[.]com`
- `zacharryblogs[.]com`

Source: [Elastic Security Labs — SUDDENICON supply-chain attack](https://www.elastic.co/security-labs/threat-command/elastic-users-protected-from-suddenicon-supply-chain-attack).

**Context:** Elastic labels these as potentially malicious domains and highlights selected domains observed in its analysis. Do not interpret every domain in the list as confirmed infrastructure used by every infected 3CX endpoint.

## 3. Behavioral and Detection Observables

Not all useful indicators are hashes or domains. Incident reporting and defensive research also describe behaviors that can be investigated in endpoint and network telemetry.

| Observable | Why it matters | Source |
|---|---|---|
| `3CXDesktopApp.exe` resolving `raw.githubusercontent.com` | Elastic published a hunting query for 3CXDesktopApp DNS resolution of this host, associated with staging malicious application content. This is a contextual hunting lead, not proof by itself. | [Elastic Security Labs](https://www.elastic.co/security-labs/threat-command/elastic-users-protected-from-suddenicon-supply-chain-attack) |
| Unexpected DLL loading by a 3CX-signed process | Elastic published detection logic for suspicious DLLs loaded by 3CX-signed software, including checks for untrusted signatures and DLLs loaded from the process directory. | [Elastic Security Labs](https://www.elastic.co/security-labs/threat-command/elastic-users-protected-from-suddenicon-supply-chain-attack) |
| Shellcode injection associated with 3CXDesktopApp | Elastic described memory threat detection and shellcode injection alerts as relevant detection opportunities for SUDDENICON. | [Elastic Security Labs](https://www.elastic.co/security-labs/threat-command/elastic-users-protected-from-suddenicon-supply-chain-attack) |
| Browser database access by `infostealer.dll` | CISA reported ICONICSTEALER accessing Chrome, Edge, Brave, and Firefox browser data and collecting browsing information. | [CISA MAR-10435108.r1.v1](https://www.cisa.gov/sites/default/files/2023-04/MAR-10435108.r1.v1.WHITE_.pdf) |

## 4. How Defenders Use These Indicators

- **File hashes:** Search endpoint detection and response (EDR), antivirus, and file inventory systems for exact known samples.
- **Domains and URLs:** Search DNS, proxy, firewall, and network detection logs for connections or resolution activity.
- **Certificate identifiers:** Review code-signing certificate metadata and software trust decisions.
- **Process and behavioral indicators:** Investigate process trees, DLL loads, memory alerts, DNS requests, and unexpected browser data access.
- **Correlation:** Combine multiple indicators with timestamps, host identity, user context, software version, and other telemetry before deciding whether an incident occurred.

## 5. Limitations and Handling Notes

- These are historical indicators from public reporting, primarily from 2023. Infrastructure may be inactive, repurposed, or no longer controlled by the original actor.
- A hash match is strong evidence that a particular file is present, but a non-match does not prove a system is clean. Malware variants can have different hashes.
- A domain lookup or connection alone does not establish compromise. Confirm process, host, timing, and surrounding activity.
- Some third-party sources label indicators as potentially malicious. Preserve that qualification rather than upgrading them to confirmed indicators.
- Do not block or investigate a domain solely because it appears in a historical list without checking current business use and threat context.
- Keep initial X_TRADER/VEILEDSIGNAL indicators separate from downstream 3CXDesktopApp/SUDDENICON/ICONICSTEALER indicators.

## Primary References

1. [3CX — Mandiant Security Update: Initial Intrusion Vector Found (Apr. 20, 2023)](https://www.3cx.com/blog/news/mandiant-security-update2/)
2. [CISA — Malware Analysis Report MAR-10435108.r1.v1 (Apr. 18, 2023)](https://www.cisa.gov/sites/default/files/2023-04/MAR-10435108.r1.v1.WHITE_.pdf)
3. [Mandiant / Google Cloud — 3CX Software Supply Chain Compromise](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise/)
4. [Elastic Security Labs — SUDDENICON supply-chain attack analysis (May 5, 2023)](https://www.elastic.co/security-labs/threat-command/elastic-users-protected-from-suddenicon-supply-chain-attack)

---

**Phase 6 outcome:** File hashes, a reported command-and-control URL, additional potentially malicious domains, and behavioral detection observables have been collected with source context and handling limitations.
