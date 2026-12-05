# C4 Level 2: Container, DotNet Learning Samples

This diagram zooms into the system. It shows the runnable projects and the data file that CourseSelector reads, and the external MongoDB server. It is for technical readers. The names here are used on every other page.

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]"])
    client(["<b>API Client</b><br/>[Person]"])
    dev(["<b>Developer</b><br/>[Person]"])
    subgraph boundary ["DotNet Learning Samples [Software System]"]
        cs["<b>CourseSelector</b><br/>[Container: ASP.NET Core 9 Razor Pages]<br/>Shows the courses the student can take next"]
        prereqFile[("<b>Prerequisite File</b><br/>[Container: tab-separated text file]<br/>Prerequisite codes for each course")]
        api["<b>Product API</b><br/>[Container: ASP.NET Core 9 Web API]<br/>Product CRUD and search routes, health routes"]
        starter["<b>Starter Web Apps</b><br/>[Container: ASP.NET Core 9]<br/>Hello World, two MVC apps and a minimal Web API"]
        console["<b>Console Exercises</b><br/>[Container: .NET 9 console apps]<br/>C# concept examples, each run on its own"]
    end
    mongo[("<b>MongoDB Server</b><br/>[External System: MongoDB]<br/>Stores product documents")]

    student -->|"Selects completed courses using<br/>[HTTPS form post]"| cs
    cs -->|"Reads prerequisites at start-up using<br/>[file read]"| prereqFile
    client -->|"Manages products using<br/>[HTTP JSON]"| api
    api -->|"Reads and writes products using<br/>[MongoDB driver]"| mongo
    dev -->|"Runs each project using<br/>[dotnet run]"| starter
    dev -->|"Runs each program using<br/>[dotnet run]"| console
    dev -->|"Runs each project using<br/>[dotnet run]"| cs
    dev -->|"Runs each project using<br/>[dotnet run]"| api

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student,client,dev c4person
    class cs,prereqFile,api,starter,console c4container
    class mongo c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| CourseSelector | Container | ASP.NET Core 9, Razor Pages, Bootstrap | Shows a checkbox form and the courses the student can take next |
| Prerequisite File | Container (data store) | Tab-separated text file, `prereq.txt` | Lists the prerequisite courses of each course |
| Product API | Container | ASP.NET Core 9 Web API, Swashbuckle 6.5.0 | Product CRUD, category and stock routes, and a health check |
| Starter Web Apps | Container | ASP.NET Core 9 (minimal API, MVC) | Hello World, two MVC template apps and a minimal Web API with Swagger |
| Console Exercises | Container | .NET 9 console programs | Standalone examples of C# concepts and Rider solutions |
| MongoDB Server | External System | MongoDB, run outside the repository | Stores product documents in the `Products` collection |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Student | CourseSelector | Selects completed courses and reads the eligible list | HTTPS, form post |
| CourseSelector | Prerequisite File | Reads prerequisites at start-up | File read |
| API Client | Product API | Creates, reads, changes and deletes products | HTTP, JSON |
| Product API | MongoDB Server | Reads and writes product documents | MongoDB driver 2.24.0 |
| Developer | Starter Web Apps | Runs each project | `dotnet run` |
| Developer | Console Exercises | Runs each program | `dotnet run` |
| Developer | CourseSelector | Runs the project | `dotnet run` |
| Developer | Product API | Runs the project | `dotnet run` |

The Starter Web Apps and Console Exercises have no link to any other container. The projects do not share code.

**Evidence:** `Project 1/CourseSelector/CourseSelector.csproj`, `MongoDB API/MongoAPI.csproj`, `Web API/EcommerceWebAPI/EcommerceWebAPI.csproj`, `HelloWorldNew/HelloWorldApp/Program.cs`, `MVC/Buisness/Program.cs`, `MVC 01/Buisness/Program.cs`, `C# /`, `RIder/`
