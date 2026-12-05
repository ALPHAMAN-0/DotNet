# C4 Level 1: System Context, DotNet Learning Samples

This diagram shows the repository as one system, the people who use it and the external system it depends on at run time. It is for everyone.

```mermaid
flowchart TB
    student(["<b>Student</b><br/>[Person]<br/>Selects completed courses to see what is available next"])
    client(["<b>API Client</b><br/>[Person]<br/>Creates, reads, changes and deletes products over HTTP"])
    dev(["<b>Developer</b><br/>[Person]<br/>Runs and reads the samples on a local machine"])
    samples["<b>DotNet Learning Samples</b><br/>[Software System]<br/>Small .NET 9 projects for learning C# and ASP.NET Core"]
    mongo[("<b>MongoDB Server</b><br/>[External System: MongoDB]<br/>Stores product documents. Not part of this repository")]

    student -->|"Selects completed courses using<br/>[HTTPS form post]"| samples
    client -->|"Manages products using<br/>[HTTP JSON]"| samples
    dev -->|"Runs the projects using<br/>[dotnet run]"| samples
    samples -->|"Reads and writes product documents using<br/>[MongoDB wire protocol]"| mongo

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class student,client,dev c4person
    class samples c4system
    class mongo c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Student | Person | Browser | Chooses the courses already completed and reads the eligible list |
| API Client | Person | Any HTTP client, or Swagger UI in development | Works with the product data |
| Developer | Person | .NET 9 SDK and the `dotnet` command | Runs each sample and reads its code |
| DotNet Learning Samples | Software System | Several independent .NET 9 projects | The whole repository, as one system |
| MongoDB Server | External System | MongoDB, run outside the repository (the README suggests Docker) | Stores product documents |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Student | DotNet Learning Samples | Selects completed courses and reads the eligible list | HTTPS, form post |
| API Client | DotNet Learning Samples | Creates, reads, changes and deletes products | HTTP, JSON |
| Developer | DotNet Learning Samples | Runs each project | `dotnet run` |
| DotNet Learning Samples | MongoDB Server | Stores and reads product documents | MongoDB driver 2.24.0 |

**Evidence:** `Project 1/CourseSelector/Pages/Index.cshtml.cs`, `MongoDB API/Program.cs`, `MongoDB API/appsettings.json`, `MongoDB API/README.md`, `Project 1/CourseSelector/Program.cs`
