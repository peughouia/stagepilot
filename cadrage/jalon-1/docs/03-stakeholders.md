[Back to README](../README.md)

# 03. Stakeholders

Legend: `[Affected]` | `[Decider]` | `[Payer]` | `[Influencer]`

```mermaid
flowchart LR
    A["Artists and Managers\n[Influencer]"]
    P["Equipment Providers\n[Influencer]"]
    R["Production & Technical Managers\n[Affected]"]
    T["Stage & Sound Technicians\n[Affected]"]
    DT["Technical Direction\n[Decider]"]
    DG["Venue / Producer / Festival Management\n[Payer - also Decider in small orgs]"]
    SP["StagePilot"]

    A -. "late riders / changes" .-> R
    P -. "stock & constraints" .-> R
    R -. "show-day delays & issues" .-> T
    R -- "> 10 h / event" --> DT
    A -. "risk of rejecting forms" .-> DT
    DT -- "tool approval" --> DG
    DG == "subscription (TBD)" ==> SP

    classDef affected fill:#fdecec,stroke:#d9534f,color:#1f2937,stroke-width:1.5px;
    classDef decider fill:#e6f6f2,stroke:#0f766e,color:#1f2937,stroke-width:1.5px;
    classDef payer fill:#fef6e4,stroke:#d97706,color:#1f2937,stroke-width:1.5px;
    classDef influencer fill:#f3f4f6,stroke:#6b7280,color:#1f2937,stroke-width:1.5px;
    classDef us fill:#0f766e,stroke:#0f766e,color:#ffffff,stroke-width:2px;

    class R,T affected;
    class DT decider;
    class DG payer;
    class A,P influencer;
    class SP us;
```
