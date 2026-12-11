# StagePilot

**Plateforme open source de coordination technique pour les concerts et festivals multi-artistes.**

StagePilot est développé dans le cadre du **Projet fil-rouge 2027** (Master Tech-Lead / CTO, HETIC — Équipe 10).

> **Statut du projet :** Cadrage & Découverte (Jalon 1).  
> Nous validons actuellement le problème, menons l'étude terrain et définissons le positionnement produit. L'architecture technique et le code applicatif suivront dans les prochains jalons.

---

## Présentation générale

Coordonner un concert ou un festival multi-artistes impose de croiser les fiches techniques (*riders*) de chaque artiste avec le matériel réellement disponible dans la salle et des créneaux serrés de balances et changements de plateau. Aujourd'hui, les régisseurs et coordinateurs de production des petites salles, productions indépendantes et festivals jonglent encore entre PDF, mails, fils WhatsApp et tableurs non synchronisés.

Résultat : des heures de recoupement manuel par événement, des imprévus découverts le jour J, des surcoûts de location en urgence et des retards devant le public.

**StagePilot** vise à remplacer ce fonctionnement fragmenté par une plateforme web unique qui :

- **Collecte des besoins techniques structurés** auprès des artistes et managers (riders, matériel, configurations) au lieu de fichiers statiques dispersés.
- **Suit l'inventaire matériel de la salle / de l'événement** et le relie directement aux demandes des artistes.
- **Détecte automatiquement les conflits** de matériel et d'horaires avant le jour J.
- **Partage un planning unique à jour** (balances, changements de plateau, conducteur) avec toute l'équipe de production et de régie.

---

## Pour qui ?

- **Utilisateurs principaux :** Régisseurs généraux, coordinateurs de production et techniciens plateau/son.
- **Structures visées :** Petites salles de concert, sociétés de production indépendantes et festivals.
- **Acteurs de l'écosystème :** Artistes et managers transmettant leurs besoins, et prestataires matériel gérant les contraintes de stock.

---

## Orientation open source

À la suite de notre analyse concurrentielle (incluant un audit de SoundDocs), StagePilot est pensé comme un **projet open source sous licence GNU AGPL-3.0**, conçu dès le départ pour la coordination multi-artistes et la détection automatique des conflits, tout en visant une compatibilité de formats avec SoundDocs pour faciliter la migration de ses utilisateurs.

---

## Structure du dépôt

```text
stagepilot/
├── README.md                                 # Présentation générale du projet (ce fichier)
└── cadrage/
    └── jalon-1/                              # Jalon 1 : Problème, terrain et marché
        ├── README.md                         # Synthèse J1, déclaration IA & contributions
        ├── ange-fred-peughouia-contribution.md # Contribution & regard critique individuel
        ├── melvin-becue-contribution.md        # Contribution & regard critique individuel
        ├── tsiory-patrice-contribution.md      # Contribution & regard critique individuel
        └── docs/
            ├── 01-enonce.md                  # Énoncé problème & solution
            ├── 02-preuves-terrain.md         # Synthèse terrain & journal des retours
            ├── 03-parties-prenantes.md       # Carte des parties prenantes
            ├── 04-paysage-concurrentiel.md   # Matrice, benchmark & créer vs contribuer
            └── terrain/
                ├── guide-entretien.md        # Guide d'entretien (The Mom Test) & modèle
                └── questionnaire.md          # Trame du questionnaire terrain (24 questions)
```

---

## Documentation

L'ensemble de la documentation de cadrage actuelle se trouve dans [`cadrage/jalon-1/`](./cadrage/jalon-1/README.md) :

| Document | Description |
|----------|-------------|
| [Synthèse du Jalon 1](./cadrage/jalon-1/README.md) | Périmètre, résumé exécutif, déclaration IA et liens vers les fiches membres |
| [Énoncé Problème & Solution](./cadrage/jalon-1/docs/01-enonce.md) | Formulation concise du problème visé et de la solution proposée |
| [Preuves terrain](./cadrage/jalon-1/docs/02-preuves-terrain.md) | Résultats exploratoires, échelle des preuves et journal des retours |
| [Parties prenantes](./cadrage/jalon-1/docs/03-parties-prenantes.md) | Cartographie des rôles (subit, décide, paie, influence) |
| [Paysage concurrentiel](./cadrage/jalon-1/docs/04-paysage-concurrentiel.md) | Matrice de positionnement, benchmark (6 alternatives) et décision créer vs contribuer |
| [Annexes terrain](./cadrage/jalon-1/docs/terrain/guide-entretien.md) | [Guide d'entretien](./cadrage/jalon-1/docs/terrain/guide-entretien.md) & [Questionnaire](./cadrage/jalon-1/docs/terrain/questionnaire.md) |

*Note de confidentialité : Les exports bruts, coordonnées personnelles et noms de structures sans accord explicite de publication sont volontairement exclus de ce dépôt public.*

---

## Feuille de route

- [x] **Jalon 1 — Problème, terrain et marché** *(livrables initiaux complétés ; entretiens terrain en cours)*
- [ ] **Prochains jalons** — Conception produit, architecture technique, développement du MVP et tests pilotes avec des professionnels du spectacle vivant.

---

## Équipe 10

- **Melvin Becue**
- **Peughouia Ange Fred**
- **Tsiory Nobel Patrice**

---

## Licence

Licence cible : **GNU AGPL-3.0** (ajoutée formellement lors de l'initialisation du code applicatif).
