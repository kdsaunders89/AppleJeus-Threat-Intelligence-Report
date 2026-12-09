# Attack Lifecycle Diagram

**Status:** Draft structure — complete during Phase 5.

The sequence below is a placeholder for the 3CX campaign reconstruction. Replace each pending label with sourced activity after reviewing MITRE's campaign references.

```mermaid
flowchart TD
    A["Initial compromise: trojanized X_Trader software"] --> B["Access to 3CX environment"]
    B --> C["Compromise of 3CX build environments"]
    C --> D["Trojanized 3CX desktop application distributed"]
    D --> E["Downstream customer exposure"]
```

**Source:** [MITRE ATT&CK — Campaign C0057](https://attack.mitre.org/campaigns/C0057/)

Validate each transition and add citations in Phase 5. This is a high-level reconstruction, not a complete technical execution sequence.
