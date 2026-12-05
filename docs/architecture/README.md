# Architecture (arc42)

This folder documents the DotNet repository with the arc42 template (https://arc42.org), one file per section.

The repository holds several independent .NET 9 projects, not one system. The C# console exercises are small standalone programs. The ASP.NET Core sample apps (`HelloWorldNew/`, `MVC/`, `MVC 01/`, `Web API/`) are template-style web apps. `MongoDB API/` is a product REST API that uses MongoDB. `Project 1/CourseSelector/` is the only app with real domain logic: it works out which courses a student can take next. Each project has its own `.csproj` and runs on its own. No project depends on another.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Related: [requirements traceability matrix](../requirements/traceability-matrix.md), [ADR index](../adr/README.md).
