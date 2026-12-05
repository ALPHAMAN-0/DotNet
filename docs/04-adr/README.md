# Architecture Decision Records

This folder records the significant technical decisions of the DotNet learning repository in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-aspnet-core-on-dotnet-9.md) | Use ASP.NET Core on .NET 9 for web samples | accepted | 2025-06-01 |
| [0003](0003-use-mongodb-for-product-api.md) | Use MongoDB with the official .NET driver for the product API | accepted | 2025-08-05 |
| [0004](0004-course-catalogue-in-code-and-prerequisites-in-text-file.md) | Keep the course catalogue in code and prerequisites in a text file | accepted | 2025-06-01 |
| [0005](0005-use-razor-pages-with-form-posts.md) | Use Razor Pages with form posts for CourseSelector | accepted | 2025-06-01 |

The dates of ADR-0002 to ADR-0005 are the earliest git evidence for each decision (the date the first related file was added). ADR-0001 is dated by the commit that first recorded it. Decisions 0002 to 0005 were backfilled from the code on 2026-12-05. Their reasoning is partly reconstructed, and points marked (inferred) say so.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title-in-kebab-case.md`. Numbers keep counting up and are never reused.
2. Fill it in with `status: proposed`, and include it in the same commit (or pull request) as the code change.
3. When the decision is final, set `status: accepted`, add a row to this table, and add the same row to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
