# C4 Level 3: Component, CourseSelector and Product API

This page zooms into the two containers that have real internal structure. It is for developers.

## CourseSelector

```mermaid
flowchart TB
    prereqFile[("<b>Prerequisite File</b><br/>[Container: text file]")]
    subgraph csBoundary ["CourseSelector [Container: ASP.NET Core 9 Razor Pages]"]
        page["<b>Course Selection Page</b><br/>[Component: Razor Page model and view]<br/>Shows the checkbox form and the eligible courses"]
        svc["<b>Course Service</b><br/>[Component: singleton C# service]<br/>Holds the catalogue and works out eligibility"]
        model["<b>Course Model</b><br/>[Component: C# class]<br/>Course code, name, prerequisites and category"]
    end

    page -->|"Gets all courses and eligible courses from<br/>[method calls]"| svc
    svc -->|"Creates and holds"| model
    svc -->|"Reads prerequisites at start-up using<br/>[file read]"| prereqFile

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class prereqFile c4container
    class page,svc,model c4component
    style csBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Course Selection Page | Component | Razor Page model and `Index.cshtml` view | On GET, loads all courses. On POST, computes the eligible courses from the selected codes. The view groups courses by category |
| Course Service | Component | Singleton C# class, registered in `Program.cs` | Builds the course list in code, reads the prerequisites, and works out eligibility and sort order |
| Course Model | Component | C# class | One course: code, name, prerequisites, category and semester order |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Course Selection Page | Course Service | Gets all courses and the eligible courses | Method calls |
| Course Service | Course Model | Creates and holds the courses | In memory |
| Course Service | Prerequisite File | Reads prerequisites once, at start-up | File read |

The startup code in `Project 1/CourseSelector/Program.cs` and the error page are not drawn as components. The error page only shows a request ID.

**Evidence:** `Project 1/CourseSelector/Pages/Index.cshtml.cs`, `Project 1/CourseSelector/Pages/Index.cshtml`, `Project 1/CourseSelector/Services/CourseService.cs`, `Project 1/CourseSelector/Models/Course.cs`, `Project 1/CourseSelector/Program.cs`

## Product API

```mermaid
flowchart TB
    mongo[("<b>MongoDB Server</b><br/>[External System: MongoDB]")]
    subgraph apiBoundary ["Product API [Container: ASP.NET Core 9 Web API]"]
        pc["<b>Product Controller</b><br/>[Component: API controller]<br/>Product routes under api/product"]
        hc["<b>Health Controller</b><br/>[Component: API controller]<br/>Health and ping routes under api/health"]
        ps["<b>Product Service</b><br/>[Component: singleton C# service]<br/>Runs MongoDB queries on the Products collection"]
        pm["<b>Product Model</b><br/>[Component: C# class]<br/>Product fields with BSON names"]
        ms["<b>MongoDB Settings</b><br/>[Component: typed configuration]<br/>Connection string, database and collection names"]
    end

    pc -->|"Calls<br/>[method calls]"| ps
    hc -->|"Checks the database through<br/>[method calls]"| ps
    ps -->|"Maps documents to"| pm
    ms -->|"Supplies settings to"| ps
    ps -->|"Reads and writes products using<br/>[MongoDB driver]"| mongo

    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class mongo c4external
    class pc,hc,ps,pm,ms c4component
    style apiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Product Controller | Component | ASP.NET Core API controller | Maps the product routes to service calls and HTTP results. Each action catches errors and returns HTTP 500 |
| Health Controller | Component | ASP.NET Core API controller | Reports whether the API and the database respond. The ping route does not use the database |
| Product Service | Component | Singleton C# class with `MongoClient` | Runs the queries on the `Products` collection |
| Product Model | Component | C# class with BSON attributes | Product fields: name, description, price, category, stock flag and dates |
| MongoDB Settings | Component | Typed configuration class | Holds the connection string, database name and collection name from `MongoDbSettings` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Product Controller | Product Service | Runs each product operation | Method calls |
| Health Controller | Product Service | Reads all products to check the database | Method calls |
| Product Service | Product Model | Maps documents to products | BSON |
| MongoDB Settings | Product Service | Supplies the connection settings | Configuration binding |
| Product Service | MongoDB Server | Reads and writes product documents | MongoDB driver |

The startup code in `MongoDB API/Program.cs` (dependency injection, CORS, Swagger and the request pipeline) is not drawn as a component. See [arc42 section 8](../02-arc42/08-crosscutting-concepts.md).

**Evidence:** `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Controllers/HealthController.cs`, `MongoDB API/Services/ProductService.cs`, `MongoDB API/Models/Product.cs`, `MongoDB API/Models/MongoDbSettings.cs`, `MongoDB API/Program.cs`
