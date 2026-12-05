---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the current design are hard to recover. The choices of framework, database and project layout shape how each sample works, and they are visible only in the code. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record, and [arc42 section 9](../02-arc42/09-architecture-decisions.md) links to each one.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short: context, decision and consequences.
* Bad, because it has no standard place for the options that were considered, and the earlier record of this decision was in that style (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit.
* Bad, because it is separate from the code, and changes do not go through the same review as the code (inferred).

### No written records

* Good, because nothing new has to be written.
* Bad, because the reasons for the design stay hidden in the code.

## More Information

Replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`, which was written by hand on the day the docs set was first created. Converted to MADR on 2026-12-06. Evidence: commit `6e0f1bb` (`docs/`). Decisions made before this ADR were backfilled from the code, see the [ADR index](README.md). MADR: https://adr.github.io/madr/
