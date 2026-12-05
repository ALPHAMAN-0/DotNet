# ADR-0002: Use ASP.NET Core on .NET 9 for web samples

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository teaches web development in C#. Its web samples include a minimal app, MVC apps, a Web API, a MongoDB API and a Razor Pages app. Each `.csproj` file targets `net9.0` and uses the ASP.NET Core SDK. The root README recommends .NET 8 or later for new projects.

## Decision
We use ASP.NET Core on .NET 9 for all web samples. Each web project uses the `Microsoft.NET.Sdk.Web` SDK and the `net9.0` target.

## Alternatives Considered
### Alternative 1: .NET 8 (LTS)
- **Pros**: Long-term support. The MongoDB API README already says ".NET 8.0 SDK".
- **Cons**: One release older than the target used here.
- **Why not**: The projects target .NET 9 (inferred). The README was not updated to match (see the risks document).

### Alternative 2: Node.js with Express
- **Pros**: Common in courses. Simple to start.
- **Cons**: Different language. Would not teach C#.
- **Why not**: The repository teaches C# (inferred from the repository's name and purpose).

## Consequences
### Positive
- One runtime and one SDK for all web samples.
- Built-in Swagger, logging and dependency injection.

### Negative
- Learners must install the .NET 9 SDK.
- The MongoDB API README states .NET 8, which does not match the project.

### Risks
- A future .NET release will need the target framework moved in each project file.
