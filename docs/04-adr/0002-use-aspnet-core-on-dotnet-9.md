---
status: accepted
date: 2025-06-01
decision-makers: project maintainers
---

# Use ASP.NET Core on .NET 9 for web samples

## Context and Problem Statement

The repository teaches web development in C#. Its web samples include a minimal app, MVC apps, a Web API, a MongoDB-backed product API and a Razor Pages app. Which framework and runtime should these samples target?

## Decision Drivers

* One runtime and SDK for all web samples
* Built-in tools for learners: dependency injection, logging and project templates
* The root README recommends .NET 8 or later for new projects

## Considered Options

* ASP.NET Core on .NET 9
* .NET 8 (LTS)
* Node.js with Express

## Decision Outcome

Chosen option: "ASP.NET Core on .NET 9", because every web project already targets `net9.0` with the `Microsoft.NET.Sdk.Web` SDK, and it is a current release of the framework the repository teaches.

### Consequences

* Good, because one runtime and one SDK serve all web samples.
* Good, because dependency injection and logging are built in. Swagger comes from the Swashbuckle package.
* Bad, because learners must install the .NET 9 SDK.
* Bad, because the MongoDB API README still says the .NET 8.0 SDK is required, which does not match the project.

### Confirmation

Each web project file (`*.csproj`) sets `<TargetFramework>net9.0</TargetFramework>` and uses `Microsoft.NET.Sdk.Web`. Checked for all 13 project files in the repository on 2026-12-06.

## Pros and Cons of the Options

### .NET 8 (LTS)

* Good, because it has long-term support. The MongoDB API README already says ".NET 8.0 SDK".
* Bad, because it is one release older than the target used here (inferred: the projects target .NET 9).

### Node.js with Express

* Good, because it is common in courses and simple to start (inferred).
* Bad, because it is a different language and would not teach C# (inferred from the repository's name and purpose).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Project 1/CourseSelector/CourseSelector.csproj` (first added 2025-06-01), `Web API/EcommerceWebAPI/EcommerceWebAPI.csproj` (2025-06-12), `MVC/Buisness/Buisness.csproj` (2025-06-12), `MongoDB API/MongoAPI.csproj` (2025-08-05). The first date is the earliest web project file in git. The original reasoning was not recorded; points marked (inferred) are reconstructed. Risk: [R-11](../02-arc42/11-risks-and-technical-debt.md) (README version mismatch).
