[Back to README](../README.md)

# 04. Competitive Landscape

## 1. Positioning Matrix

```mermaid
quadrantChart
    title Competitive Positioning (StagePilot)
    x-axis Low technical centralization --> High technical centralization
    y-axis Manual conflict checks --> Automated conflict detection
    quadrant-1 StagePilot target
    quadrant-2 Strong checks but isolated
    quadrant-3 Manual workarounds
    quadrant-4 Centralized without checks
    Excel and emails: [0.15, 0.18]
    HEEDS: [0.35, 0.25]
    FestivalPro: [0.38, 0.40]
    Master Tour: [0.50, 0.48]
    SoundDocs: [0.68, 0.28]
    Rentman: [0.62, 0.68]
    StagePilot target: [0.85, 0.88]
```

*Illustrative positions based on our initial benchmark, to be refined as field interviews progress.*

## 2. Comparison Table (6 Alternatives)

| Alternative | Type | Strengths | Weaknesses | Pricing |
|-------------|------|-----------|------------|---------|
| Excel / Sheets + emails + WhatsApp | Status quo | Free, familiar, immediately flexible | Conflicting versions, manual follow-ups, no automated conflict detection | Free (costs > 10 h/event in manual work) |
| SoundDocs | Open source | Free (AGPL-3.0), visual editor for stage plots, riders, patch lists, and mic plots | Built for creating isolated documents: no venue inventory, no multi-artist aggregation, no conflict checks | Free (open source) |
| FestivalPro | Direct | All-in-one suite for managing festival artists, schedules, and logistics | Heavy and expensive for small venues or indie producers; no automated per-stage gear conflict detection | ~$99 to $420+/month (billed annually) |
| HEEDS | Direct | Established 360-degree production platform used by European festivals | Geared toward large festivals, opaque pricing, not built around cross-checking riders, stock, and soundchecks | Custom quote |
| Rentman | Indirect | Industry reference for AV inventory, crew scheduling, and rental operations | Designed as a rental company ERP, complex setup, does not collect or cross-check multi-artist riders with soundchecks | From ~$39/month + modules (~$14-30/module) |
| Master Tour (Eventric) | Indirect | Global standard for tour itineraries and day sheets (free mobile app for crew) | Built for touring artists, not for venue managers balancing shared stock across multiple bands on one bill | ~$65 to $75/month per editor |

## 3. Summary (Three Lines)

1. **Our real day-to-day competitor is the status quo (Excel, email, WhatsApp):** commercial tools are either too costly and heavy for small venues and independent producers (FestivalPro, HEEDS), or designed for a different job (Rentman for rental houses, Master Tour for touring artists).
2. **Why build instead of contributing to SoundDocs?** SoundDocs solves a different problem (authoring standalone stage plots and rider documents) without shared venue inventory or multi-artist constraint checking; StagePilot focuses on multi-act coordination and complements it rather than duplicating it.
3. **Our target positioning:** give technical managers and production teams a straightforward workspace that centralizes all artist needs and flags equipment or schedule conflicts before show day.
