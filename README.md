# StagePilot

**Open-source technical coordination platform for multi-artist live events.**

StagePilot is being developed as part of the **Capstone Project 2027** (Master Tech-Lead / CTO, HETIC — Team 10).

> **Project Status:** Framing & Discovery (Milestone 1).  
> We are currently validating the problem, conducting field research, and defining the product positioning. Technical architecture and application code will follow in upcoming milestones.

---

## Overview

Coordinating multi-artist concerts and festivals requires matching every artist's technical rider with available venue equipment and tight soundcheck/changeover schedules. Today, technical managers and production coordinators at small venues, independent production companies, and festivals still piece this together across uncoordinated PDFs, emails, WhatsApp messages, and spreadsheets.

The result is hours of manual cross-checking per event, late discoveries on show day, emergency rental costs, and stage delays in front of the audience.

**StagePilot** aims to replace this fragmented workflow with a single web platform that:

- **Collects structured technical requirements** from artists and managers (riders, gear needs, setups) instead of scattered static files.
- **Tracks venue and event inventory** and links it directly to artist requirements.
- **Automatically detects conflicts** across equipment availability and preparation schedules before show day.
- **Shares one up-to-date schedule** (soundchecks, changeovers, run of show) with the entire production and stage crew.

---

## Who It Is For

- **Primary users:** Production managers, technical managers, and stage/sound technicians.
- **Organizations:** Small concert venues, independent production companies, and festivals.
- **Ecosystem contributors:** Artists and managers submitting requirements, and equipment providers managing stock constraints.

---

## Open-Source Direction

Following our competitive analysis (including an audit of SoundDocs), StagePilot is planned as an **AGPL-3.0 open-source project** designed from the ground up for multi-artist coordination and automated conflict detection, while aiming for format compatibility with SoundDocs to ease migration for existing users.

---

## Repository Structure

```text
stagepilot/
├── README.md                          # General project presentation (this file)
└── cadrage/
    └── jalon-1/                       # Milestone 1: Problem, Field Research & Market
        ├── README.md                  # Milestone 1 overview, AI declaration & contributions
        ├── ange-fred-peughouia-contribution.md # Individual contribution & critical review
        ├── melvin-becue-contribution.md        # Individual contribution & critical review
        ├── tsiory-patrice-contribution.md      # Individual contribution & critical review
        └── docs/
            ├── 01-statement.md             # Problem & solution statement
            ├── 02-field-evidence.md        # Field research findings & ongoing log
            ├── 03-stakeholders.md          # Stakeholder map
            ├── 04-competitive-landscape.md # Positioning, benchmark & build-vs-contribute
            └── field/
                ├── interview-guide.md # Mom Test interview guide & notes template
                └── survey.md          # 24-question field survey
```

---

## Documentation

All current project framing documentation lives in [`cadrage/jalon-1/`](./cadrage/jalon-1/README.md):

| Document | Description |
|----------|-------------|
| [Milestone 1 Overview](./cadrage/jalon-1/README.md) | Scope, executive summary, and index of M1 deliverables |
| [Problem & Solution Statement](./cadrage/jalon-1/docs/01-statement.md) | Concise framing of the target problem and proposed solution |
| [Field Evidence](./cadrage/jalon-1/docs/02-field-evidence.md) | Exploratory findings, evidence ladder, and ongoing interview log |
| [Stakeholders](./cadrage/jalon-1/docs/03-stakeholders.md) | Role mapping (affected, deciders, payers, influencers) |
| [Competitive Landscape](./cadrage/jalon-1/docs/04-competitive-landscape.md) | Positioning matrix, 6-alternative benchmark, and build-vs-contribute decision |
| [Field Research Templates](./cadrage/jalon-1/docs/field/interview-guide.md) | [Interview Guide](./cadrage/jalon-1/docs/field/interview-guide.md) & [Survey Questions](./cadrage/jalon-1/docs/field/survey.md) |

*Privacy note: Raw survey exports, personal contact information, and organization names without explicit consent are intentionally excluded from this public repository.*

---

## Roadmap

- [x] **Milestone 1 — Problem, Field Research & Market** *(initial deliverables complete; field interviews ongoing)*
- [ ] **Upcoming milestones** — Product design, technical architecture, MVP implementation, and pilot testing with live-event professionals.

---

## Team 10

- **Melvin Becue**
- **Peughouia Ange Fred**
- **Tsiory Nobel Patrice**

---

## License

Target license: **GNU AGPL-3.0** (to be formally added alongside the application codebase).
