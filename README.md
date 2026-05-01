# Knowledge Decay Monitor

Detect stale, unsupported, and conflicting knowledge in AI retrieval systems.

> Version: 1.0.0 | License: MIT | Status: production-oriented v1 foundation

## Problem

RAG systems get worse quietly as policies, prices, laws, APIs, and docs change while old chunks remain highly ranked.

## What this project solves

A freshness audit that checks source dates, owners, update cadence, conflict markers, and review status for retrieval corpora.

Knowledge Decay Monitor ships as a small, dependency-free CLI and library. It validates a domain-specific JSON packet, emits actionable findings, and gives contributors a concrete surface for adding adapters, richer checks, schemas, and integrations.

## Who it is for

Knowledge-base owners, AI support teams, platform reliability engineers.

## Quick start

```bash
npm test
npm start -- sample
```

Analyze your own packet:

```bash
knowledge-decay-monitor ./packet.json
```

Or pipe JSON:

```bash
cat packet.json | node src/cli.js
```

## Example packet

```json
{
  "source": {
    "url": "https://example.org/pricing",
    "owner": "billing",
    "lastReviewed": "2025-01-01"
  },
  "policy": {
    "reviewEveryDays": 90
  },
  "retrieval": {
    "topKHitsLastMonth": 1200
  }
}
```

## Library usage

```js
const { analyze } = require("./src/index.js");

const report = analyze({
  "source": {
    "url": "https://example.org/pricing",
    "owner": "billing",
    "lastReviewed": "2025-01-01"
  },
  "policy": {
    "reviewEveryDays": 90
  },
  "retrieval": {
    "topKHitsLastMonth": 1200
  }
});
console.log(report.summary);
```

## v1 behavior

- Validates required fields for the domain packet.
- Scores readiness from 0 to 100.
- Reports missing or weak governance evidence.
- Suggests next actions and contributor extension points.
- Runs fully offline with no API keys and no network access.

## Contribution map

Good first contributions:

- Add crawler plugins.
- Add conflict detection.
- Add owner alerts.
- Add retrieval telemetry.

Larger contributions:

- Add a JSON Schema and compatibility tests.
- Build import/export adapters for popular AI frameworks.
- Add real-world fixtures from public, non-sensitive examples.
- Improve scoring with transparent, documented heuristics.

## Project principles

- Human agency over blind automation.
- Open standards over vendor lock-in.
- Auditable decisions over hidden magic.
- Privacy and safety as design constraints, not release notes.

## GitHub Pages

The marketing site lives in `site/index.html`. Enable GitHub Pages from the `site` folder or use the included Pages workflow after publishing.

## Security

This project does not process secrets by default. If you build adapters that touch production systems, keep least privilege, explicit consent, and auditable logs in the design.
