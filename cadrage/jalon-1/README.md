# StagePilot

Projet fil-rouge 2027, Master Tech-Lead/CTO, HETIC.  
Jalon 1 (J1) : Problème, terrain et marché.

## Périmètre du Jalon 1

Ce dépôt regroupe la documentation d'alignement business du Jalon 1. L'objectif à ce stade est de prouver que le problème existe, qu'il est sérieux et que nous savons qui le subit. L'architecture technique et les choix d'implémentation restent volontairement hors périmètre pour ce jalon.

## Synthèse

- **Problème :** Les régisseurs et coordinateurs techniques de petites salles de concert, productions indépendantes et petits festivals peinent à coordonner le matériel et les horaires de préparation des artistes, parce que les demandes circulent entre PDF, mails, WhatsApp et tableurs jamais synchronisés, ce qui leur coûte plus de 10 heures de coordination manuelle par événement (plus 15 à 60 minutes perdues par incident), des surcoûts de location en urgence et des retards devant le public.
- **Solution :** StagePilot est une plateforme web qui permet aux régisseurs et équipes de production d'anticiper et de coordonner sans erreur la préparation d'un concert multi-artistes grâce à la collecte structurée des besoins, la détection automatique des conflits de matériel ou d'horaires par rapport au stock disponible, et le partage d'un planning unique à jour.

*Note : Les ordres de grandeur chiffrés proviennent de notre phase exploratoire initiale et seront affinés au fil des entretiens en cours.*

Voir [docs/01-enonce.md](./docs/01-enonce.md) pour le détail.

## Documentation du Jalon 1

| Artefact | Contenu | Lien |
|----------|---------|------|
| Énoncé | Deux phrases : problème (qui, quoi, cause, coût) et solution | [docs/01-enonce.md](./docs/01-enonce.md) |
| Preuves terrain | Synthèse terrain (demi-page) basée sur de vraies personnes et entretiens en cours | [docs/02-preuves-terrain.md](./docs/02-preuves-terrain.md) |
| Parties prenantes | Carte visuelle des rôles (subit, décide, paie, influence) | [docs/03-parties-prenantes.md](./docs/03-parties-prenantes.md) |
| Paysage concurrentiel | Matrice 2D, tableau comparatif (6 alternatives), synthèse et sources vérifiées | [docs/04-paysage-concurrentiel.md](./docs/04-paysage-concurrentiel.md) |

### Annexes méthodologiques (publiques)

- [Guide d'entretien (méthode The Mom Test) et modèle de compte rendu](./docs/terrain/guide-entretien.md)
- [Trame du questionnaire terrain (24 questions)](./docs/terrain/questionnaire.md)

*Note de confidentialité : Les exports bruts, coordonnées personnelles et noms de structures n'ayant pas donné leur accord explicite de publication sont exclus de ce dépôt public.*

## Open source et décision « créer ou contribuer »

À la suite de notre audit de **SoundDocs** (quasi en fin de vie, un seul mainteneur, version hébergée fermée en septembre 2026 et absence de gestion de stock ou de détection de conflits), nous avons choisi de créer StagePilot comme nouveau projet open source sous licence **GNU AGPL-3.0**, tout en conservant la compatibilité de licence et de formats avec SoundDocs. Voir [docs/04-paysage-concurrentiel.md](./docs/04-paysage-concurrentiel.md) pour la comparaison détaillée.

## Équipe 10

- Melvin Becue
- Peughouia Ange Fred
- Tsiory Nobel Patrice

## Déclaration d'usage de l'IA

- **Paysage concurrentiel (Tsiory Nobel Patrice) :** Claude (Anthropic) a servi à rechercher et vérifier les sources et à mettre en forme les visuels. Les scores, les axes et la décision ont été relus et validés par le groupe.
- **Énoncé, parties prenantes et documentation (Peughouia Ange Fred) :** Gemini (Google) a aidé à reformuler l'énoncé problème/solution pour une compréhension rapide, à générer les schémas Mermaid, à structurer et traduire la documentation du dépôt, ainsi qu'à vérifier la cohérence globale avec la roadmap du Jalon 1. L'ensemble des livrables, schémas et formulations a été relu et validé par le groupe.
- **Preuves terrain et annexes méthodologiques (Melvin Becue) :** ChatGPT a aidé à structurer les livrables, préparer le questionnaire et produire des fichiers éditables. Les hypothèses, positions concurrentielles et formulations sont vérifiées et validées par le groupe et les données terrain ont été collectées réellement.

## Contribution et regard critique

- [Melvin Becue](./melvin-becue-contribution.md)
- [Peughouia Ange Fred](./ange-fred-peughouia-contribution.md)
- [Tsiory Nobel Patrice](./tsiory-patrice-contribution.md)
