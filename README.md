# Hawaiʻi Capitol Guide

![Illustration of the Hawaiʻi State Capitol with a legislative process diagram](assets/capitol-project.png)

An evidence-first, versioned corpus of Hawaiʻi State legislative procedure.

Hawaiʻi Capitol Guide preserves official procedural sources in machine-readable form, defines a controlled legislative vocabulary, and publishes an exploratory knowledge graph. It supports research and product development for WeTrack and WeHawaii.

> [!IMPORTANT]
> This is not a bill-status database and does not make legal conclusions. For the current status of a specific measure, use its official action history, hearing notices, and committee reports.

## What this repository covers

- Bill introduction, committee referral, floor passage, crossover, conference, and enactment.
- House and Senate resolutions, including the distinction between single-chamber and concurrent resolutions.
- Committee hearings, public testimony, floor sessions, budget process, and Senate advise-and-consent.
- Session-specific deadline calendars and procedural guidance.

## Repository layout

| Path | Purpose |
| --- | --- |
| `sources/manifest.yaml` | Canonical registry of captured sources and their metadata. |
| `raw/` | Captured official documents and pages; the Graphify source input. |
| `sources/normalized/` | Source-backed Markdown notes with frontmatter. |
| `concepts/` | Controlled terms and allowed relationship semantics. |
| `evidence/` | Machine-readable claims linked to source IDs. |
| `insights/` | Explicitly non-authoritative product opportunities. |
| `graphify-out/` | Reviewed generated graph data and report. |

## Using the knowledge graph

With Graphify installed, query the checked-in graph:

```sh
graphify query "How does a bill become law?"
graphify explain "Concurrent resolution"
graphify path "Bill" "Bill enactment"
```

Start with [`graphify-out/GRAPH_REPORT.md`](graphify-out/GRAPH_REPORT.md) for the corpus map, major concepts, and known gaps.

## Evidence rules

Sources have this authority order:

1. Official Hawaiʻi Constitution, Legislature, Legislative Reference Bureau (LRB), and Public Access Room (PAR) sources.
2. Normalized notes that quote or narrowly paraphrase those sources.
3. Structured evidence records derived from normalized notes.
4. Graph artifacts.

Derived artifacts never override official sources. `INFERRED` and `AMBIGUOUS` graph relationships are review prompts, never evidence of a bill outcome or an automated workflow decision.

Session calendars and deadline explainers describe scheduled dates and conditional rules only. They do not establish whether an individual measure met a deadline or completed a procedural action.

## Adding or updating a source

1. Capture the official page or document in `raw/`.
2. Add a source record to `sources/manifest.yaml` with its direct URL, retrieval date, SHA-256 hash, kind, and scope. Add `session_year` when the material is session-specific.
3. Add or update a narrowly sourced note in `sources/normalized/`.
4. Add controlled terminology or evidence records only when the source supports them.
5. Regenerate graph artifacts using `raw/` as the input. Never use the repository root: generated `graphify-out/` files must not become source material.

## Scope and limitations

- This repository is a procedural reference, not legal advice.
- It does not substitute for the Hawaiʻi Legislature’s official records.
- Annual calendars, chamber rules, and conference procedures are session-specific. Add a new source record rather than overwriting prior-session evidence.
