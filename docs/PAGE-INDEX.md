---
verified: "9be8240317749d42d6297cd0ef37fc11c6a09379"
covers: "docs/ARCHITECTURE.md, docs/AUDIT-REPORT.md, docs/DESIGN-GUIDE.md, docs/RECORDS.md, docs/RUNBOOK.md, docs/audit/2026-08-01-SLIDE_TYPE_AUDIT.md, docs/handoff/STATE.md, docs/kb/ASKS.md, docs/kb/CLOSED.md, docs/kb/WORKLOG.md, docs/kb/feed.md, docs/plans/2026-07-22-plan.md, docs/rendering-engine-audit.md, docs/styling-architecture-v2.md, docs/styling-typologies-hierarchy.md, docs/superpowers/plans/2026-07-01-agentic-ux-qr-aspect-ratio-upgrade.md, docs/superpowers/plans/2026-07-01-aspect-ratio-composition-scaling.md, docs/superpowers/plans/2026-07-01-vectoric-carousel-scaling.md, docs/superpowers/plans/2026-07-02-litellm-proxy-setup.md, docs/superpowers/plans/2026-07-16-investigation-export-pipeline.md, docs/superpowers/plans/2026-07-16-ux-report-bugfix-plan.md, docs/superpowers/plans/2026-07-17-layout-fixes-and-dataviz-upgrade.md, docs/superpowers/plans/2026-07-20-full-scope-upgrade-and-edge-cases.md, docs/superpowers/plans/2026-07-20-slide-type-bugfixes.md, docs/superpowers/plans/2026-08-07-slide-body-auto-scaling.md, docs/superpowers/specs/2026-07-02-litellm-proxy-setup-design.md, docs/superpowers/specs/2026-07-22-pool-based-preset-composition-design.md, docs/superpowers/specs/2026-07-23-dataviz-utilization-fix.md"
---

# Page index — every active doc, the question it owns

| File | Status | Owns | Not for |
|---|---|---|---|
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | LIVE | How a slide is built from a request, and why there is no browser in the pipeline | the full API surface (that is the code) |
| [`AUDIT-REPORT.md`](AUDIT-REPORT.md) | LIVE | Deckmill Rust Port: Audit Report & Refactor Plan | — |
| [`DESIGN-GUIDE.md`](DESIGN-GUIDE.md) | LIVE | Deckmill Design Guide | — |
| [`RECORDS.md`](RECORDS.md) | LIVE | Records — decisions (AD) and regressions (RG) | — |
| [`RUNBOOK.md`](RUNBOOK.md) | LIVE | Runbook — exact commands, environment traps | — |
| [`STATE.md`](handoff/STATE.md) | HANDOFF | State | — |
| [`ASKS.md`](kb/ASKS.md) | LEDGER | Operator questions and rulings | — |
| [`CLOSED.md`](kb/CLOSED.md) | LEDGER | CLOSED — tried and rejected | — |
| [`WORKLOG.md`](kb/WORKLOG.md) | LEDGER | Worklog | — |
| [`feed.md`](kb/feed.md) | LEDGER | Agent feed | — |
| [`rendering-engine-audit.md`](rendering-engine-audit.md) | LIVE | Rendering Engine Audit — blitz vs Servo vs Chrome | — |
| [`styling-architecture-v2.md`](styling-architecture-v2.md) | LIVE | Deckmill Styling Architecture v2 — Audit + Thematic Expansion Plan | — |
| [`styling-typologies-hierarchy.md`](styling-typologies-hierarchy.md) | LIVE | Deckmill Styling Hierarchy — Formal Specification | — |
| [`2026-07-01-agentic-ux-qr-aspect-ratio-upgrade.md`](superpowers/plans/2026-07-01-agentic-ux-qr-aspect-ratio-upgrade.md) | PLAN | Agentic UX, QR Destination, and Aspect Ratio Upgrade Implementation Plan | — |
| [`2026-07-01-aspect-ratio-composition-scaling.md`](superpowers/plans/2026-07-01-aspect-ratio-composition-scaling.md) | PLAN | Aspect-Ratio-Aware Composition Scaling | — |
| [`2026-07-01-vectoric-carousel-scaling.md`](superpowers/plans/2026-07-01-vectoric-carousel-scaling.md) | PLAN | Vectoric Carousel Scaling Implementation Plan | — |
| [`2026-07-02-litellm-proxy-setup.md`](superpowers/plans/2026-07-02-litellm-proxy-setup.md) | PLAN | LiteLLM Proxy Setup Implementation Plan | — |
| [`2026-07-16-investigation-export-pipeline.md`](superpowers/plans/2026-07-16-investigation-export-pipeline.md) | PLAN | Chrome Weight Reduction — Investigation Report | — |
| [`2026-07-16-ux-report-bugfix-plan.md`](superpowers/plans/2026-07-16-ux-report-bugfix-plan.md) | PLAN | Deckmill UX Report Bugfix & Polish Plan | — |
| [`2026-07-17-layout-fixes-and-dataviz-upgrade.md`](superpowers/plans/2026-07-17-layout-fixes-and-dataviz-upgrade.md) | PLAN | Deckmill Layout Fixes & Data Visualization Upgrade Plan | — |
| [`2026-07-20-full-scope-upgrade-and-edge-cases.md`](superpowers/plans/2026-07-20-full-scope-upgrade-and-edge-cases.md) | PLAN | Full-Scope Slide-Types Upgrade & Edge-Case Validation Plan | — |
| [`2026-07-20-slide-type-bugfixes.md`](superpowers/plans/2026-07-20-slide-type-bugfixes.md) | PLAN | Slide-Type Bug Fixes — column_chart, myth_fact, grid_cards | — |
| [`2026-08-07-slide-body-auto-scaling.md`](superpowers/plans/2026-08-07-slide-body-auto-scaling.md) | PLAN | Slide-Body Auto-Scaling Audit & Upgrade Plan | — |
| [`2026-07-02-litellm-proxy-setup-design.md`](superpowers/specs/2026-07-02-litellm-proxy-setup-design.md) | PLAN | LiteLLM Proxy Setup Design Specification | — |
| [`2026-07-22-pool-based-preset-composition-design.md`](superpowers/specs/2026-07-22-pool-based-preset-composition-design.md) | PLAN | Design Spec: Pool-Based Preset Composition (Approach C) | — |
| [`2026-07-23-dataviz-utilization-fix.md`](superpowers/specs/2026-07-23-dataviz-utilization-fix.md) | PLAN | Dataviz Slide Utilization Gap — Fix Plan | — |
| [`2026-08-01-SLIDE_TYPE_AUDIT.md`](audit/2026-08-01-SLIDE_TYPE_AUDIT.md) | EVIDENCE | Slide Type Audit — Overflow Bugs + Redundancy Analysis — The dynamic-scaling formula at src/components.rs:5094-5102 underestimates real content height so bad… | — |
| [`2026-07-22-plan.md`](plans/2026-07-22-plan.md) | PLAN | Implementation Plan: Pool-Based Preset Composition — Add pool-based composition mode to the preset system. Presets gain arcstructure + constraints fields… | — |
