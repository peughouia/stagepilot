[Back to README](../README.md)

# 04. Competitive Landscape

All public sources below were checked between 2026-12-08 and 2026-12-11.

## 1. Positioning Matrix

Axes (scored from 0 to 5):
- **Centralization (C, 0-5):** how many of the four technical areas of a show (riders, venue inventory, schedules, crews) live in one place.
- **Automated conflict detection (K, 0-5):** whether the tool automatically flags missing equipment or schedule overlaps.

```mermaid
quadrantChart
    title Competitive Positioning (StagePilot)
    x-axis Low technical centralization --> High technical centralization
    y-axis No automated conflict checks --> Full automated conflict checks
    quadrant-1 StagePilot target
    quadrant-2 Automated checks, partial scope
    quadrant-3 Manual workarounds
    quadrant-4 Centralized, manual checks
    Excel and emails: [0.20, 0.08]
    SoundDocs: [0.40, 0.08]
    Master Tour: [0.38, 0.24]
    FestivalPro: [0.60, 0.22]
    Rentman: [0.60, 0.78]
    Stage Portal: [0.78, 0.40]
    StagePilot target: [0.92, 0.92]
```

### Scoring Rubric (0 to 5)

| Score | Centralization (C) | Conflict Detection (K) |
|-------|--------------------|------------------------|
| 0 | Nothing centralized | No automated checks |
| 1 | Scattered files, emails, and chats | Manual reminders or alerts only |
| 2 | Single area centralized | Partial, non-automated checks |
| 3 | 2 to 3 areas out of 4 | Automated checks on one resource type |
| 4 | All 4 areas, not cross-checked | Automated equipment and crew checks with suggestions |
| 5 | All 4 areas linked together | Cross-checking riders, stock, and schedules with clear alerts |

## 2. Comparison Table (6 Alternatives)

| Alternative | Type | Verified Strengths | Limits for Our Use Case | Pricing (checked Dec 2026) | Scores (C / K) | Status |
|-------------|------|--------------------|-------------------------|------------------------------|----------------|--------|
| Excel / Sheets + email + WhatsApp | Status quo | Free, familiar to everyone, highly flexible | Conflicting versions, zero automated checks, relies on the production manager's memory | 0 EUR license (hidden cost: > 10 h/event in manual cross-checking) | 1 / 0 | Exploratory (to confirm in interviews) |
| SoundDocs (now eventools) | Open source (AGPL-3.0) | Technical riders, patch lists, stage plots, run of show, shareable links | No venue inventory or conflict detection; hosted version shut down on 2026-09-01; single maintainer | Free (AGPL-3.0, self-hostable); commercial successor eventools: 1 free tool, single tools from $10/month, Suite $39/month | 2 / 0 | Verified (repo cloned, official pricing page) |
| Rentman | Indirect (SaaS) | Inventory, availability, shortage alerts, crew planning and conflict detection | Built for equipment rental companies; no artist rider collection or multi-artist cross-checking | Platform 39 EUR/month + Crew 14-24 EUR/month + Inventory 14-19 EUR/month (per power user) | 3 / 4 | Verified (official pages) |
| Master Tour (Eventric) | Indirect (SaaS) | Itineraries, tour schedules, venue advancing, crew messaging | Built from the touring artist's point of view, not the venue's; no venue inventory checks | ~$64.99/month billed annually or $74.99/month (Professional), 14-day trial (unconfirmed on official site) | 2 / 1 | Partial (features verified, secondary pricing source) |
| FestivalPro | Direct (SaaS) | Artists upload riders and stage plots; stage schedules, soundchecks, changeovers | Riders remain static files; no automated cross-checking against venue stock | $49/month (5 users) to $149/month (unlimited users), billed annually | 3 / 1 | Verified (official pages) |
| Stage Portal | Direct (SaaS) | Venue-first: collects riders, stage plots, and guest lists per show via shareable link; assigns gear to shows, crews, and run sheets in one place; flags venue double-bookings; 15-min setup | No documented automated checks of artist riders against stock; closed source, UK-hosted, English-only; built for single-venue shows rather than cross-checking multiple artists on the same bill | Basic £50/month (2 users, 1 stage), Advanced £100/month, Pro £300/month; crews and artists free | 4 / 2 | Verified (official page) |

## 3. Summary (Three Lines)

1. **No existing alternative cross-checks multi-artist riders against venue inventory and soundcheck schedules:** Stage Portal (our closest direct competitor) centralizes venue workflows and flags room double-bookings without checking riders against stock, FestivalPro collects static riders without inventory checks, Rentman flags shortages without collecting artist riders, and most smaller organizers fall back to Excel, emails, and WhatsApp.
2. **Build vs. contribute (SoundDocs audit):** SoundDocs is effectively end-of-life (512 commits total, 496 by a single maintainer, only 2 commits since December 2025, last commit on 2026-06-15, hosted service closed on 2026-09-01 in favor of the commercial tool eventools) and does not cover inventory or conflict detection.
3. **Our decision:** build StagePilot as a new AGPL-3.0 open-source project focused on multi-artist coordination and automated conflict checks, keeping license and format compatibility with SoundDocs so existing users can migrate easily.

## 4. Build vs. Contribute Comparison

| Option | Pros | Cons | Decision |
|--------|------|------|----------|
| Contribute to SoundDocs | Existing codebase, audio community | Near end-of-life (1 maintainer, hosted app closed), different core scope | Rejected |
| Fork SoundDocs | Riders and stage plots already built | Legacy maintenance debt, core inventory and conflict engine still missing | Rejected |
| Build StagePilot (AGPL-3.0) | Designed from the start around multi-artist conflict checks; compatible with SoundDocs formats | Built from scratch | Selected |

## 5. Sources (Checked 2026-12-08 to 2026-12-11)

- **SoundDocs repository** (cloned and analyzed): https://github.com/SoundDocs/sounddocs
- **eventools pricing** (commercial successor to SoundDocs): https://eventools.io/pricing
- **Rentman Crew pricing**: https://rentman.io/pricing/crew
- **Rentman Inventory pricing**: https://rentman.io/pricing/inventory
- **Rentman event production planning**: https://rentman.io/solutions/event-production-planning-software
- **Master Tour official website**: https://www.eventric.com
- **Master Tour pricing** (secondary source, competitor comparison): https://www.ticketfairy.com/compare/event-management/ticket-fairy-vs-master-tour
- **FestivalPro artist features**: https://festivalpro.com/features/artists.html
- **FestivalPro pricing**: https://www.festivalpro.com/gnicirp.html
- **Stage Portal venue features & pricing** (checked 2026-12-11): https://app-stageportal-web-prd-001.azurewebsites.net/products/venues/
- **Project open-source requirements**: https://learn.glassworks.tech/projet-fil-rouge-2027/open-source
- **Internal baseline** (status quo workflow): StagePilot validation presentation, slide 2 (October 2026)
