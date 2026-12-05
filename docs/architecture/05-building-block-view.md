# 5. Building block view

## Level 1: folders as blocks

```mermaid
flowchart TD
    Root["DotNet repository"]
    Root --> CS["C# exercises"]
    Root --> HW["HelloWorldNew"]
    Root --> MVC["MVC and MVC 01"]
    Root --> WAPI["Web API"]
    Root --> MAPI["MongoDB API"]
    Root --> P1["Project 1 CourseSelector"]
    Root --> RD["RIder examples"]
    Root --> WF["Windows Froms AIUB"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| C# exercises | Standalone console programs for C# concepts | `C# /` |
| Hello World app | One route that returns text | `HelloWorldNew/HelloWorldApp/` |
| MVC app | Views, controller and layout for home, privacy and error pages | `MVC/Buisness/` |
| MVC 01 app | Same template as the MVC app | `MVC 01/Buisness/` |
| Web API app | Two minimal endpoints and a Swagger setup | `Web API/EcommerceWebAPI/` |
| MongoDB API | Product CRUD API with health check | `MongoDB API/` |
| CourseSelector | Course eligibility logic and a Razor Pages UI | `Project 1/CourseSelector/` |
| Riders examples | Console samples made in JetBrains Rider | `RIder/` |
| Windows Forms folder | Placeholder only; holds a `.gitignore` and no code | `Windows Froms(AIUB)/` |

## Level 2: MongoDB API

```mermaid
flowchart LR
    Client["HTTP client"] --> PC["ProductController"]
    Client --> HC["HealthController"]
    PC --> PS["ProductService"]
    HC --> PS
    PS --> Driver["MongoClient"]
    Driver --> DB[("MongoDB ProductDatabase")]
    Settings["MongoDbSettings from appsettings"] --> PS
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| ProductController | Maps the product routes under api/product to service calls and HTTP results | `MongoDB API/Controllers/ProductController.cs` |
| HealthController | Reports API and database status on the health route | `MongoDB API/Controllers/HealthController.cs` |
| ProductService | Runs MongoDB queries on the `Products` collection | `MongoDB API/Services/ProductService.cs` |
| Product model | Product fields with BSON names | `MongoDB API/Models/Product.cs` |
| MongoDbSettings | Typed settings: connection string, database name, collection name | `MongoDB API/Models/MongoDbSettings.cs` |
| Program | Wires services, CORS, Swagger and the pipeline | `MongoDB API/Program.cs` |

## Level 2: CourseSelector

```mermaid
flowchart LR
    Browser["Browser form"] --> IM["IndexModel"]
    IM --> CSV["CourseService singleton"]
    CSV --> Catalogue["Hard-coded course list"]
    CSV --> PrereqFile["prereq.txt in content root"]
    CSV --> Course["Course model"]
    IM --> Razor["Index.cshtml view"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| IndexModel | Shows the checkbox form; on post, computes eligible courses | `Project 1/CourseSelector/Pages/Index.cshtml.cs` |
| Index view | Accordion of course checkboxes grouped by category | `Project 1/CourseSelector/Pages/Index.cshtml` |
| CourseService | Holds the catalogue, loads prerequisites, computes eligibility | `Project 1/CourseSelector/Services/CourseService.cs` |
| Course model | Code, name, prerequisites, category, semester order | `Project 1/CourseSelector/Models/Course.cs` |
| Prerequisite file | Tab-separated list of course codes and prerequisites | `Project 1/CourseSelector/prereq.txt` |
| Subjects file | Tab-separated subject list; not read by the code | `Project 1/CourseSelector/Subjects.txt` |
| Static project page | HTML, CSS and JavaScript project page | `Project 1/docs/index.html` |

## Level 2: other samples

Not applicable: the other web samples (`HelloWorldNew/`, `MVC/`, `MVC 01/`, `Web API/`) have one or two files each and are described in [section 5 level 1](#level-1-folders-as-blocks). The C# exercises are described in [section 12](12-glossary.md) and in the root `README.md`.
