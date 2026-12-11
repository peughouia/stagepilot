# StagePilot

Capstone Project 2027, Master Tech-Lead/CTO, HETIC.  
Milestone 1 (M1): Problem, Field Research, and Market.

## Milestone 1 Scope

This repository holds the business alignment documentation for Milestone 1. The goal at this stage is to prove that the problem exists, that it is serious, and that we know who experiences it. Technical architecture and implementation details are intentionally kept out of scope for now.

## Summary

- **Problem:** Technical managers and production coordinators at small concert venues, independent production companies, and small festivals struggle to coordinate equipment and preparation schedules for multi-artist shows because artist requirements circulate across uncoordinated PDFs, emails, WhatsApp messages, and spreadsheets, costing them over 10 hours of manual coordination per event (plus 15 to 60 minutes lost per incident), emergency rental costs, and delays in front of the audience.
- **Solution:** StagePilot is a web platform that enables technical managers and production teams to plan multi-artist concerts without errors by collecting structured requirements, automatically detecting equipment and scheduling conflicts against available inventory, and sharing one up-to-date schedule.

*Note: Time and cost estimates come from our initial exploratory data and will be refined as ongoing interviews progress.*

See [docs/01-statement.md](./docs/01-statement.md) for details.

## Milestone 1 Documentation

| Artifact | Content | Link |
|----------|---------|------|
| Problem & Solution Statement | Two sentences covering the problem (who, what, cause, cost) and the solution | [docs/01-statement.md](./docs/01-statement.md) |
| Field Evidence | Half-page synthesis based on real people and ongoing interviews | [docs/02-field-evidence.md](./docs/02-field-evidence.md) |
| Stakeholders | Visual map of roles (affected, decider, payer, influencer) | [docs/03-stakeholders.md](./docs/03-stakeholders.md) |
| Competitive Landscape | 2D positioning matrix, comparison table (up to 6 alternatives), and summary | [docs/04-competitive-landscape.md](./docs/04-competitive-landscape.md) |

### Field Research Templates

- [Interview Guide (The Mom Test) & Notes Template](./docs/field/interview-guide.md)
- [Field Survey Questions (24 items)](./docs/field/survey.md)

*Privacy note: Raw exports, personal contact details, and organization names without explicit publication consent are excluded from this public repository.*

## Open-Source & Build vs. Contribute

Following our audit of **SoundDocs** (effectively end-of-life, single maintainer, hosted app shut down in September 2026, and no venue inventory or conflict detection), we decided to build StagePilot as a new **GNU AGPL-3.0** open-source project while maintaining license and format compatibility with SoundDocs. See [docs/04-competitive-landscape.md](./docs/04-competitive-landscape.md) for the full comparison.

## Team 10

- Melvin Becue
- Peughouia Ange Fred
- Tsiory Nobel Patrice

## AI Usage Declaration

- **Competitive Landscape (Tsiory Nobel Patrice):** Claude (Anthropic) was used to research and verify sources and to format the visuals. The scores, axes, and decision were reviewed and validated by the team.
- **Problem & Solution Statement, Stakeholders, and Documentation (Peughouia Ange Fred):** Gemini (Google) was used to refine the problem and solution statement for quick, clear comprehension, generate Mermaid diagrams, structure and translate the repository documentation into English, and check overall alignment with the Milestone 1 roadmap. All deliverables, diagrams, and wording were reviewed and validated by the team.
- **Field Evidence and Research Templates (Melvin Becue):** ChatGPT was used to help structure the deliverables, prepare the survey, and produce editable files. The hypotheses, competitive positioning, and wording were reviewed and validated by the team, and the field data was genuinely collected.

## Contribution and Critical Review

- [Melvin Becue](./melvin-becue-contribution.md)
- [Peughouia Ange Fred](./ange-fred-peughouia-contribution.md)
- [Tsiory Nobel Patrice](./tsiory-patrice-contribution.md)
