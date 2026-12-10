# Attack Lifecycle Sequence Diagram

**Status:** Complete — Phase 5 of 10.

This sequence diagram shows the documented progression of the cascading 3CX supply-chain compromise. Messages represent reported stages of the campaign; the diagram is a high-level reconstruction, not a complete forensic execution sequence.

```mermaid
sequenceDiagram
    autonumber
    participant X as X_TRADER Software
    participant E as 3CX Employee Endpoint
    participant C as 3CX Corporate Environment
    participant B as Build Environments
    participant D as 3CX Distribution
    participant U as Downstream Customers

    X-->>E: Trojanized end-of-life application installed
    Note over E: VEILEDSIGNAL associated with initial endpoint compromise
    E->>C: Stolen corporate credentials used for VPN access
    C-->>E: Corporate environment access established
    E->>C: Credential harvesting and lateral movement
    C->>B: Build environment compromise
    Note over B: Windows: TAXHAUL and COLDCAT<br/>macOS: POOLRAT
    B->>D: Legitimate desktop installers trojanized
    D->>U: Compromised installers distributed through 3CX channels
    Note over U: Downstream exposure; SUDDENICON and follow-on payload activity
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
