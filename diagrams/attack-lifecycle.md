# Attack Lifecycle Diagram

**Status:** Complete — Phase 5 of 10.

The diagram summarizes the documented cascading compromise in the 3CX supply-chain campaign. This wide, diagonal layout is designed to use the page more efficiently while preserving the sequence. It is a high-level reconstruction, not a complete forensic execution sequence.

```mermaid
flowchart LR
    subgraph Initial["Initial compromise"]
        direction TB
        A["Trojanized end-of-life<br/>X_TRADER application"]
        B["3CX employee personal<br/>computer compromised<br/>VEILEDSIGNAL deployed"]
        A --> B
    end

    subgraph Access["Corporate access"]
        direction TB
        C["Corporate credentials<br/>obtained"]
        D["VPN access to 3CX<br/>corporate environment"]
        E["Credential harvesting<br/>and lateral movement"]
        C --> D --> E
    end

    subgraph Build["Build environment compromise"]
        direction TB
        F["Windows and macOS<br/>build environments<br/>compromised"]
        G["Windows: TAXHAUL and COLDCAT<br/>macOS: POOLRAT"]
        F --> G
    end

    subgraph Distribution["Downstream distribution"]
        direction TB
        H["Legitimate 3CX desktop<br/>installers trojanized"]
        I["Compromised installers<br/>distributed through<br/>3CX channels"]
        J["Downstream customer exposure<br/>SUDDENICON and follow-on<br/>payload activity"]
        H --> I --> J
    end

    B --> C
    E --> F
    G --> H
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
