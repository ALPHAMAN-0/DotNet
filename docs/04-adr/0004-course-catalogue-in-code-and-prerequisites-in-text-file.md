---
status: accepted
date: 2025-06-01
decision-makers: project maintainers
---

# Keep the course catalogue in code and prerequisites in a text file

## Context and Problem Statement

CourseSelector needs a list of courses and the prerequisites of each course. The course list is fixed for one programme. The prerequisite data is a table that a person can edit. The app has no database (see [ADR-0005](0005-use-razor-pages-with-form-posts.md)). Where should the course list and the prerequisites live?

## Decision Drivers

* The course list changes rarely
* Prerequisites are easy to edit as a table
* The app starts with no external setup

## Considered Options

* Course list in code, prerequisites in a tab-separated text file
* Everything in a database
* Everything in one JSON or CSV file

## Decision Outcome

Chosen option: "Course list in code, prerequisites in a tab-separated text file", because the list is built in `CourseService.InitializeCourses`, and the prerequisites are read from `Project 1/CourseSelector/prereq.txt` at start-up. Both need no external service.

### Consequences

* Good, because prerequisites can be edited in a spreadsheet and saved as text.
* Good, because the app starts with no external setup.
* Bad, because the course list is in two places, code and text file, and they can disagree.
* Bad, because a code in the text file that is not in the catalogue is ignored without a message (see [R-05](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`Project 1/CourseSelector/Services/CourseService.cs` holds 94 course entries and reads `prereq.txt` (100 data rows, header skipped, tab-separated, with the prerequisites in the third column). The file is read from the content root. Unknown codes are dropped in `FindCourse`.

## Pros and Cons of the Options

### Everything in a database

* Good, because all data is in one place and can change without a rebuild.
* Bad, because it needs a database and setup, which is not needed for one list (inferred).

### Everything in one JSON or CSV file

* Good, because it gives one source of truth.
* Bad, because the code already has the list, and a new file format would need a migration (inferred). The repository does not say why the two sources were kept.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Project 1/CourseSelector/prereq.txt` and `Project 1/CourseSelector/Services/CourseService.cs` (both first added 2025-06-01). The original reasoning was not recorded; points marked (inferred) are reconstructed. Risk: [R-05](../02-arc42/11-risks-and-technical-debt.md).
