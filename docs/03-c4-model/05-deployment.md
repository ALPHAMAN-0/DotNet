# C4 deployment diagram: how the samples run

This supplementary diagram shows where the projects run. The repository has no deployment files, so this is the local setup that the READMEs describe. Production hosting is unknown.

```mermaid
flowchart TB
    subgraph devMachine ["Developer machine [Deployment node: .NET 9 SDK, dotnet run]"]
        csI["<b>CourseSelector</b><br/>[Container: ASP.NET Core 9 Razor Pages]<br/>Port 5289 over HTTP"]
        apiI["<b>Product API</b><br/>[Container: ASP.NET Core 9 Web API]<br/>Port 5000 over HTTP"]
        startI["<b>Starter Web Apps</b><br/>[Container: ASP.NET Core 9]<br/>One project runs at a time per port"]
        consoleI["<b>Console Exercises</b><br/>[Container: .NET 9 console apps]"]
    end
    subgraph dbHost ["MongoDB host [Deployment node: MongoDB server on port 8081]"]
        dbI[("<b>MongoDB Server</b><br/>[External System: MongoDB]<br/>Stores product documents")]
    end

    apiI -->|"Reads and writes products using<br/>[MongoDB wire protocol]"| dbI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class csI,apiI,startI,consoleI c4container
    class dbI c4external
    style devMachine fill:none,stroke:#444444
    style dbHost fill:none,stroke:#444444
```

Legend: a container is a running project. The MongoDB node is a server that runs outside this repository.

## Environments

| Environment | Where it runs | How it is reached |
|-------------|---------------|-------------------|
| Local development | The developer's machine, with `dotnet run` | The launch URLs in each project's `Properties/launchSettings.json` |
| Production | Not defined in the repository | Not applicable: no hosting or deployment files exist |

## Notes

- The CourseSelector and the Starter Web Apps need no database.
- The Product API reads its connection settings from `MongoDbSettings` in `appsettings.json`. The default points to a local server on port 8081.
- Swagger UI is on for the Product API only in the Development environment, which the launch profile sets.

**Evidence:** `MongoDB API/README.md`, `MongoDB API/appsettings.json`, `MongoDB API/Properties/launchSettings.json`, `Project 1/CourseSelector/Properties/launchSettings.json`, `HelloWorldNew/HelloWorldApp/Properties/launchSettings.json`, `Web API/EcommerceWebAPI/Properties/launchSettings.json`, `MVC/Buisness/Properties/launchSettings.json`
