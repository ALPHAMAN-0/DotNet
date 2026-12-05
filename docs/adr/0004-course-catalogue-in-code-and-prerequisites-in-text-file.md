# ADR-0004: Keep the course catalogue in code and prerequisites in a text file

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
CourseSelector needs a list of courses and the prerequisites of each. The list is fixed for one programme. The prerequisite data is a table that a person can edit. The app has no database (see [ADR-0005](0005-use-razor-pages-with-form-posts.md)).

## Decision
The course list is built in code in `CourseService.InitializeCourses`. Prerequisites are read from `Project 1/CourseSelector/prereq.txt` at start-up, which is tab-separated and has a header line. The file is read from the content root.

## Alternatives Considered
### Alternative 1: Load everything from a database
- **Pros**: One place for all data. Can change without a rebuild.
- **Cons**: Needs a database and set-up. Not needed for a single list.
- **Why not**: The app has no database by design (inferred).

### Alternative 2: Load everything from one JSON or CSV file
- **Pros**: One source of truth.
- **Cons**: The code already has the list. A new file format would need a migration.
- **Why not**: The repository does not say why the two sources were kept (inferred).

## Consequences
### Positive
- Prerequisites can be edited in a spreadsheet and saved as text.
- The app starts with no external setup.

### Negative
- The list is in two places: code and text file. They can disagree.
- A code in the text file that is not in the catalogue is ignored without a message.

### Risks
- A change to course codes needs an edit in both places. See [risk R-05](../architecture/11-risks-and-technical-debt.md).
