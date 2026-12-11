[Retour au README](../README.md)

# 04. Paysage concurrentiel

Toutes les sources publiques ci-dessous ont été vérifiées entre le 08/12/2026 et le 11/12/2026.

## 1. Matrice de positionnement

Axes (notés de 0 à 5) :
- **Centralisation (C, 0-5) :** combien des quatre informations techniques d'un concert (riders, stock de la salle, horaires, équipes) sont au même endroit.
- **Contrôle automatique des conflits (K, 0-5) :** l'outil détecte-t-il seul un manque de matériel ou un chevauchement d'horaires ?

```mermaid
quadrantChart
    title Positionnement concurrentiel (StagePilot)
    x-axis Centralisation technique faible --> Centralisation technique forte
    y-axis Aucun contrôle automatique --> Contrôle automatique des conflits
    quadrant-1 Cible StagePilot
    quadrant-2 Contrôle fort, périmètre partiel
    quadrant-3 Bricolage manuel
    quadrant-4 Centralisé, contrôle manuel
    Excel et mails: [0.20, 0.08]
    SoundDocs: [0.40, 0.08]
    Master Tour: [0.38, 0.24]
    FestivalPro: [0.60, 0.22]
    Rentman: [0.60, 0.78]
    Stage Portal: [0.78, 0.40]
    StagePilot cible: [0.92, 0.92]
```

### Grille de notation (0 à 5)

| Score | Centralisation (C) | Contrôle des conflits (K) |
|-------|--------------------|---------------------------|
| 0 | Rien de centralisé | Aucun contrôle |
| 1 | Infos dispersées (fichiers, mails, chats) | Alertes ou rappels manuels uniquement |
| 2 | Un seul domaine centralisé | Contrôle partiel, non automatique |
| 3 | 2 à 3 domaines sur 4 | Détection automatique sur un type de ressource |
| 4 | 4 domaines sans croisement | Détection automatique matériel et équipes avec propositions |
| 5 | 4 domaines reliés entre eux | Croisement riders, stock et horaires avec alertes expliquées |

## 2. Tableau comparatif (6 alternatives)

| Alternative | Type | Forces vérifiées | Limites pour notre cas | Prix (vérifié déc. 2026) | Scores (C / K) | Statut |
|-------------|------|------------------|------------------------|------------------------------|----------------|--------|
| Tableurs / mails / WhatsApp | Statu quo | Gratuit, connu de tous, très souple | Versions contradictoires, aucun contrôle automatique, tout repose sur la mémoire du régisseur | 0 EUR de licence (coût caché : > 10 h/événement de recoupement manuel) | 1 / 0 | Exploratoire (à confirmer en entretiens) |
| SoundDocs (devenu eventools) | Open source (AGPL-3.0) | Riders techniques, patch lists, plans de scène, run of show, partage par lien | Aucun stock ni détection de conflits ; version hébergée fermée le 01/09/2026 ; un seul mainteneur | Gratuit (AGPL-3.0, auto-hébergeable) ; successeur commercial eventools : 1 outil gratuit, outils seuls dès $10/mois, Suite $39/mois | 2 / 0 | Vérifié (dépôt cloné, page officielle) |
| Rentman | Indirect (SaaS) | Stock, disponibilités, alertes de pénurie, planning et conflits des équipes | Pensé pour les loueurs de matériel ; pas de collecte des riders artistes ni de croisement multi-artistes | Plateforme 39 EUR/mois + module Crew 14-24 EUR/mois + module Inventory 14-19 EUR/mois (par utilisateur avancé) | 3 / 4 | Vérifié (pages officielles) |
| Master Tour (Eventric) | Indirect (SaaS) | Itinéraires, planning de tournée, advance des salles, communication équipe | Point de vue de la tournée, pas de la salle ; aucun contrôle du stock de la salle | Environ $64,99/mois en annuel ou $74,99/mois (licence Professional), essai 14 jours (prix non confirmé sur le site officiel) | 2 / 1 | Partiel (fonctions vérifiées, prix de source secondaire) |
| FestivalPro | Direct (SaaS) | Les artistes déposent riders et plans de scène ; horaires de scène, balances, changements de plateau | Les riders restent des fichiers statiques ; aucun croisement automatique avec le stock | $49/mois (5 utilisateurs) à $149/mois (utilisateurs illimités), payé à l'année | 3 / 1 | Vérifié (pages officielles) |
| Stage Portal | Direct (SaaS) | Pensé côté salle : riders, plans de scène et listes d'entrées collectés par show via un lien ; matériel affecté aux shows, équipes et run sheets au même endroit ; doubles réservations de salle signalées ; mise en route en 15 min | Aucune vérification automatique des riders contre le stock documentée ; code fermé, hébergé au Royaume-Uni, interface en anglais ; pensé pour une salle plutôt que pour croiser plusieurs artistes sur une même soirée | Basic 50 £/mois (2 utilisateurs, 1 scène), Advanced 100 £/mois, Pro 300 £/mois ; équipes et artistes gratuits | 4 / 2 | Vérifié (page officielle) |

## 3. Synthèse en trois lignes

1. **Aucune alternative ne croise riders multi-artistes, stock de la salle et planning des balances :** Stage Portal (notre concurrent le plus direct) centralise les flux côté salle et signale les doubles réservations de salle sans vérifier les riders face au stock, FestivalPro collecte des riders statiques sans contrôle du stock, Rentman détecte les pénuries sans collecter les riders, et la majorité des petites structures restent sur Excel, mails et WhatsApp.
2. **Créer ou contribuer (audit de SoundDocs) :** SoundDocs est quasi arrêté (512 commits au total, 496 par un seul mainteneur, seulement 2 commits depuis décembre 2025, dernier commit le 15/06/2026, version hébergée fermée le 01/09/2026 au profit de l'outil commercial eventools) et ne couvre ni le stock ni la détection de conflits.
3. **Notre décision :** créer StagePilot comme nouveau projet open source sous AGPL-3.0 axé sur la coordination multi-artistes et le contrôle automatique des conflits, tout en gardant la compatibilité de licence et de formats avec SoundDocs pour faciliter la migration de ses utilisateurs.

## 4. Comparaison : créer ou contribuer

| Option | Pour | Contre | Décision |
|--------|------|--------|----------|
| Contribuer à SoundDocs | Base existante, communauté audio | Quasi en fin de vie (1 mainteneur, version hébergée fermée), périmètre différent | Écartée |
| Forker SoundDocs | Riders et plans de scène déjà présents | Dette de maintenance à reprendre, cœur stock et détection de conflits absent | Écartée |
| Créer StagePilot (AGPL-3.0) | Pensé dès le départ pour la détection automatique des conflits multi-artistes ; compatible avec les formats SoundDocs | Tout à construire | Retenue |

## 5. Sources (vérifiées du 08/12/2026 au 11/12/2026)

- **Dépôt SoundDocs** (cloné et analysé) : https://github.com/SoundDocs/sounddocs
- **eventools, tarifs** (successeur commercial de SoundDocs) : https://eventools.io/pricing
- **Rentman, tarifs Crew** : https://rentman.io/pricing/crew
- **Rentman, tarifs Inventory** : https://rentman.io/pricing/inventory
- **Rentman, planification d'événements** : https://rentman.io/solutions/event-production-planning-software
- **Master Tour, site officiel** : https://www.eventric.com
- **Master Tour, prix** (source secondaire, comparatif concurrent) : https://www.ticketfairy.com/compare/event-management/ticket-fairy-vs-master-tour
- **FestivalPro, fonctions artistes** : https://festivalpro.com/features/artists.html
- **FestivalPro, tarifs** : https://www.festivalpro.com/gnicirp.html
- **Stage Portal, fonctions salles et tarifs** (vérifié le 11/12/2026) : https://app-stageportal-web-prd-001.azurewebsites.net/products/venues/
- **Exigences open source du projet** : https://learn.glassworks.tech/projet-fil-rouge-2027/open-source
- **Base interne** (statu quo) : présentation de validation StagePilot, slide 2 (octobre 2026)
