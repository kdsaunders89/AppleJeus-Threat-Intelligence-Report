# Attack Lifecycle Diagram

**Status:** Complete — Phase 5 of 10.

The diagram summarizes the documented cascading compromise in the 3CX supply-chain campaign. Its two-row S-shaped layout reduces page length while preserving the documented sequence. It is a high-level reconstruction, not a complete forensic execution sequence.

```mermaid
flowchart TB
    subgraph TopRow["Initial access and corporate compromise"]
        direction LR
        A["Trojanized end-of-life<br/>X_TRADER application"] --> B["3CX employee personal<br/>computer compromised<br/>VEILEDSIGNAL deployed"]
        B --> C["Corporate credentials<br/>obtained"]
        C --> D["VPN access to 3CX<br/>corporate environment"]
        D --> E["Credential harvesting<br/>and lateral movement"]
    end

    subgraph BottomRow["Build compromise and downstream exposure"]
        direction RL
        F["Windows and macOS<br/>build environments<br/>compromised"] --> G["Windows: TAXHAUL and COLDCAT<br/>macOS: POOLRAT"]
        G --> H["Legitimate 3CX desktop<br/>installers trojanized"]
        H --> I["Compromised installers<br/>distributed through<br/>3CX channels"]
        I --> J["Downstream customer exposure<br/>SUDDENICON and follow-on<br/>payload activity"]
    end

    E --> F
```

## Stage Notes

1. **Initial compromise:** A 3CX employee installed a trojanized X_TRADER application. VEILEDSIGNAL was associated with this initial endpoint compromise.
2. **Corporate access:** Stolen corporate credentials were used for VPN authentication to the 3CX environment, followed by credential harvesting and lateral movement.
3. **Build compromise:** TAXHAUL and COLDCAT were identified in the Windows build environment; POOLRAT was identified on the macOS build server.
4. **Downstream distribution:** Trojanized 3CX desktop installers were distributed to customers. SUDDENICON and follow-on payload activity are associated with this downstream stage.

**Malware distinction:** VEILEDSIGNAL was part of the initial X_TRADER compromise, not the customer-facing 3CX installer payload. Do not conflate it with SUDDENICON or ICONICSTEALER.

## Sources

- [MITRE ATT&CK — 3CX Supply Chain Campaign (C0057)](https://attack.mitre.org/campaigns/C0057/)
- [3CX — Mandiant Security Update](https://www.3cx.com/blog/news/mandiant-security-update2/)
- [Mandiant / Google Cloud — 3CX Software Supply Chain Compromise](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise)
- [3CX — Mandiant Initial Results](https://www.3cx.com/blog/news/mandiant-initial-results/)
