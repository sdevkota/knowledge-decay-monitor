# Knowledge Decay Monitor

Detect stale, unsupported, and conflicting knowledge in AI retrieval systems.

> Version: 2.0.0 | Runtime: Python | License: MIT | Status: production-oriented v2 foundation

## Problem

RAG systems get worse quietly as policies, prices, laws, APIs, and docs change while old chunks remain highly ranked.

## What this project solves

A freshness audit that checks source dates, owners, update cadence, conflict markers, and review status for retrieval corpora.

Knowledge Decay Monitor is now Python-first. It ships as a dependency-free Python package and CLI that validates a domain-specific JSON packet, emits actionable findings, and gives contributors a practical foundation for adapters, datasets, evals, and workflow integrations.

## Quick start

```bash
python3 -m unittest discover -s tests
python3 -m knowledge_decay_monitor.cli sample
```

Analyze your own packet:

```bash
python3 -m knowledge_decay_monitor.cli ./packet.json
```

Or pipe JSON:

```bash
cat packet.json | python3 -m knowledge_decay_monitor.cli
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

```python
from knowledge_decay_monitor import analyze

report = analyze({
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
})
print(report["summary"])
```

## v2 behavior

- Python-first CLI and importable library.
- Validates required fields for the domain packet.
- Scores readiness from 0 to 100.
- Reports missing or weak governance evidence.
- Runs fully offline with no API keys and no network access.

## Contribution map

- Add crawler plugins.
- Add conflict detection.
- Add owner alerts.
- Add retrieval telemetry.

## Project principles

- Human agency over blind automation.
- Open standards over vendor lock-in.
- Auditable decisions over hidden magic.
- Privacy and safety as design constraints, not release notes.
