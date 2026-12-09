[Retour au README](../README.md)

# 03. Parties prenantes

Légende : `[Subit]` | `[Décide]` | `[Paie]` | `[Influence]`

```mermaid
flowchart LR
    A["Artistes et managers\n[Influence]"]
    P["Prestataires matériel\n[Influence]"]
    R["Régisseurs et coordinateurs\n[Subit]"]
    T["Techniciens plateau / son\n[Subit]"]
    DT["Direction technique\n[Décide]"]
    DG["Direction salle / Producteur / Festival\n[Paie - décide aussi en petite structure]"]
    SP["StagePilot"]

    A -. "fiches tardives / modifs" .-> R
    P -. "stocks et contraintes" .-> R
    R -. "imprévus et retards jour J" .-> T
    R -- "> 10 h / événement" --> DT
    A -. "risque refus formulaires" .-> DT
    DT -- "validation outil" --> DG
    DG == "abonnement (à valider)" ==> SP

    classDef subit fill:#fdecec,stroke:#d9534f,color:#1f2937,stroke-width:1.5px;
    classDef decide fill:#e6f6f2,stroke:#0f766e,color:#1f2937,stroke-width:1.5px;
    classDef paie fill:#fef6e4,stroke:#d97706,color:#1f2937,stroke-width:1.5px;
    classDef influence fill:#f3f4f6,stroke:#6b7280,color:#1f2937,stroke-width:1.5px;
    classDef us fill:#0f766e,stroke:#0f766e,color:#ffffff,stroke-width:2px;

    class R,T subit;
    class DT decide;
    class DG paie;
    class A,P influence;
    class SP us;
```
