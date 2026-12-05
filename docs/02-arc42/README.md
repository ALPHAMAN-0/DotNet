# arc42: architecture of the DotNet repository

This folder documents the DotNet repository with the arc42 template (https://arc42.org), one file per section.

The repository holds several independent .NET 9 projects, not one system. The C# console exercises are small standalone programs. The ASP.NET Core starter apps (`HelloWorldNew/`, `MVC/`, `MVC 01/`, `Web API/`) are template-style web apps. `MongoDB API/` is a product REST API that uses MongoDB. `Project 1/CourseSelector/` is the only app with real domain logic: it works out which courses a student can take next. Each project has its own project file and runs on its own. No project depends on another.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the samples teach, the key features and the top quality goals |
| 2 | [Architecture constraints](02-architecture-constraints.md) | .NET 9 and the packages used, the folder-per-project convention, and the lack of hosting config |
| 3 | [Context and scope](03-context-and-scope.md) | The students, API clients and developers who use the projects, and the MongoDB server outside the repository |
| 4 | [Solution strategy](04-solution-strategy.md) | Technology choices, one project per folder, and how the quality goals are met |
| 5 | [Building block view](05-building-block-view.md) | The folders as building blocks, and the parts inside CourseSelector and the Product API |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: course eligibility, product creation, a missing product and a failing health check |
| 7 | [Deployment view](07-deployment-view.md) | Local run steps, the launch ports, and the configuration keys |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Configuration, logging, errors, validation, persistence, CORS and HTTPS |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The list of ADRs in the [ADR folder](../04-adr/README.md) |
| 10 | [Quality requirements](10-quality-requirements.md) | The quality tree and five quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Sixteen risks and debts found in the code, highest priority first |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs |

## Quick tour

For a ten-minute overview, read [section 1](01-introduction-and-goals.md), [section 3](03-context-and-scope.md), [section 4](04-solution-strategy.md) and [section 5](05-building-block-view.md). The diagrams are in the [C4 model](../03-c4-model/README.md). The requirements are in the [traceability matrix](../05-rtm/README.md).

**Evidence:** `README.md`, `Project 1/CourseSelector/`, `MongoDB API/`, `HelloWorldNew/`, `MVC/`, `MVC 01/`, `Web API/`
