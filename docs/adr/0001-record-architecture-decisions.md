# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: no. This ADR was written on the date above when the docs set was created.

## Context
The repository holds several small .NET projects. Some choices (framework, database, where data lives) shape how each project works. Those choices are not written down anywhere except in the code. A reader has to guess the reasons.

## Decision
We record architecture decisions as numbered Markdown files in `docs/adr/`, in the format of [template.md](template.md), following the Nygard style.

## Alternatives Considered
### Alternative 1: Keep decisions in the README files
- **Pros**: Nothing new to learn. Lives next to the code.
- **Cons**: The root README and the project READMEs are short. Decisions get mixed with usage notes. Old choices cannot be told apart from current ones.
- **Why not**: No decision history is kept, and the READMEs do not explain why choices were made (inferred).

### Alternative 2: Use a wiki
- **Pros**: Easy to edit.
- **Cons**: Separate from the code. Changes do not go through pull requests with the code.
- **Why not**: The rule is that docs change in the same pull request as the code (inferred).

## Consequences
### Positive
- Each decision has one file, a date and a status.
- Reviewers can see when a decision changes.

### Negative
- Writing an ADR takes time for each decision.

### Risks
- ADRs for old decisions are reconstructed from code. Their reasons may be guesses. They are marked as backfilled.
