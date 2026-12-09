[← Retour au README](../README.md)

# 04 · Paysage concurrentiel

## 1. Matrice de positionnement

```mermaid
quadrantChart
    title Positionnement concurrentiel (StagePilot)
    x-axis Centralisation technique faible --> Centralisation technique forte
    y-axis Controle manuel --> Controle automatique des conflits
    quadrant-1 Cible StagePilot
    quadrant-2 Controle fort mais isole
    quadrant-3 Bricolage manuel
    quadrant-4 Centralise sans controle
    Excel et mails: [0.15, 0.18]
    HEEDS: [0.35, 0.25]
    FestivalPro: [0.38, 0.40]
    Master Tour: [0.50, 0.48]
    SoundDocs: [0.68, 0.28]
    Rentman: [0.62, 0.68]
    StagePilot cible: [0.85, 0.88]
```

> *Positions illustratives basées sur notre benchmark initial — affinées au fil des entretiens terrain.*

---

## 2. Tableau comparatif *(6 alternatives)*

| Alternative | Type | Forces | Faiblesses | Prix |
|-------------|------|--------|------------|------|
| **Excel / Sheets + mails + WhatsApp** | Statu quo | Gratuit, familier, souplesse immédiate | Versions contradictoires, relances manuelles, zéro détection de conflits | Gratuit *(> 10 h / événement en coût temps)* |
| **SoundDocs** | Open source | Gratuit (AGPL-3.0), éditeur de plans de scène, riders, patch lists et mic plots | Centré sur la création de documents isolés : pas d'inventaire salle, pas d'agrégation multi-artistes ni de contrôle de conflits | Gratuit (open source) |
| **FestivalPro** | Directe | Suite complète pour organiser artistes, plannings et logistique de festivals | Lourd et onéreux pour petites salles/producteurs ; pas de contrôle automatique des conflits matériels par scène | ~99 à 420+ $/mois *(facturation annuelle)* |
| **HEEDS** | Directe | Plateforme 360° éprouvée sur des festivals européens | Orienté gros comptes, tarifs opaques, pas centré sur le croisement riders / stocks / balances | Sur devis |
| **Rentman** | Indirecte | Référence pour la gestion de parc matériel, équipes et location audiovisuelle | Pensé comme ERP de prestataire/loueur, complexe à déployer, ne gère pas la collecte structurée des besoins multi-artistes | Dès ~39 $/mois + modules (~14–30 $/module) |
| **Master Tour (Eventric)** | Indirecte | Standard mondial pour itinéraires, day sheets et suivi de tournée (mobile gratuit pour l'équipe) | Conçu côté **artiste / tournée**, pas côté régisseur de salle gérant un stock partagé entre plusieurs groupes | ~65 à 75 $/mois par éditeur |

---

## 3. Synthèse en trois lignes

1. **Le vrai concurrent au quotidien reste le statu quo (Excel, mails, WhatsApp)** : les logiciels commerciaux existants sont soit trop chers et lourds pour les petites salles et producteurs indépendants (*FestivalPro*, *HEEDS*), soit conçus pour un autre métier (*Rentman* pour les loueurs, *Master Tour* pour les tournées).
2. **Pourquoi créer plutôt que contribuer à SoundDocs ?** SoundDocs répond à un besoin différent (*éditer des fiches techniques et plans de scène isolés*), sans inventaire partagé ni agrégation multi-artistes ; StagePilot s'attaque à la coordination sous contraintes et reste complémentaire plutôt que redondant.
3. **Notre positionnement cible** : offrir aux régisseurs et équipes de production une alternative simple qui centralise les besoins de tous les artistes et détecte automatiquement les conflits de matériel et d'horaires avant le jour J.
