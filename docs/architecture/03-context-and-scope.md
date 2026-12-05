# 3. Context and scope

## Business context

| Partner | Input | Output |
|---------|-------|--------|
| Student (CourseSelector user) | Checks the courses already completed | List of courses they can take next |
| API client (MongoDB API user) | Product records (name, price, category, stock flag) | Product data as JSON |
| Developer or learner | Runs the samples and reads the code | Learning outcome (inferred) |

## Technical context

```mermaid
flowchart LR
    Student["Student in a browser"]
    Client["API client or Swagger UI"]
    Dev["Developer with dotnet CLI"]
    CS["CourseSelector web app"]
    API["MongoDB API web app"]
    Other["Other sample apps"]
    Mongo["MongoDB server on localhost port 8081"]
    Pages["Static project page in Project 1/docs"]

    Student -->|"HTTPS form post"| CS
    Client -->|"HTTP JSON"| API
    API -->|"MongoDB driver"| Mongo
    Dev -->|"dotnet run"| CS
    Dev -->|"dotnet run"| API
    Dev -->|"dotnet run"| Other
    Student -->|"opens HTML"| Pages
```

| Channel | Protocol | Partner |
|---------|----------|---------|
| Browser to CourseSelector | HTTP or HTTPS, form post, Razor Pages | Student |
| Client to MongoDB API | HTTP JSON | API client, Swagger UI in development |
| MongoDB API to MongoDB | MongoDB wire protocol through `MongoClient` | MongoDB server |
| Static page | Plain HTML, CSS and JavaScript | Visitors (the page is static and not served by the apps) |

The MongoDB server is not part of the repository. The repository expects it to run locally (for example in Docker, as `MongoDB API/README.md` describes).

## Scope

In scope: the code in this repository, its configuration files and its documentation.

Out of scope: the MongoDB server, the Windows Forms desktop apps (the folder has no code), and any hosting or deployment.
