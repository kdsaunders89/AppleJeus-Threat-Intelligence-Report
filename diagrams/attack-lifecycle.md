# 3CX Attack Lifecycle Flowchart

**Status:** Complete — Phase 5 of 10.

This left-to-right, alternating-row flowchart summarizes the reported progression of the cascading 3CX supply-chain compromise. It is a high-level reconstruction, not a complete forensic execution sequence.

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        S(["START"]) --> A["Trojanized X_TRADER<br/>application"] --> B["Employee endpoint<br/>compromised"] --> C["Corporate credentials<br/>obtained"]
    end

    subgraph R2[" "]
        direction RL
        D["VPN access to 3CX<br/>corporate network"] --> E["Credential harvesting<br/>and lateral movement"] --> F["Build environments<br/>compromised"]
    end

    subgraph R3[" "]
        direction LR
        G["Windows: TAXHAUL and COLDCAT<br/>macOS: POOLRAT"] --> H["3CX installers<br/>trojanized and distributed"] --> I(["CUSTOMER<br/>EXPOSURE"])
    end

    C --> D
    F --> G

    style S fill:#8054e8,color:#fff,stroke:#8054e8
    style I fill:#8054e8,color:#fff,stroke:#8054e8
    style A fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style B fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style C fill:#a9df9b,color:#222,stroke:#8acb7b
    style D fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style E fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style F fill:#a9df9b,color:#222,stroke:#8acb7b
    style G fill:#b9e2f5,color:#222,stroke:#8bbfdc
    style H fill:#a9df9b,color:#222,stroke:#8acb7b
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
