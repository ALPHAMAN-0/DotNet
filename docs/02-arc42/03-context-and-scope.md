# 3. Context and scope

The system is the set of samples as a whole. Its context is the people who run it and the MongoDB server the Product API needs. The diagram is in [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Student (CourseSelector user) | Course codes already completed | List of courses they can take next |
| API client (Product API user) | Product records (name, description, price, category, stock flag) | Product data as JSON |
| Developer or learner | Runs the samples and reads the code | Learning outcome (inferred) |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser to CourseSelector | HTTP or HTTPS, form post, Razor Pages | Student |
| Client to Product API | HTTP, JSON. Swagger UI in development | API client |
| Product API to MongoDB Server | MongoDB wire protocol through `MongoClient` | MongoDB driver 2.24.0 |
| CourseSelector to Prerequisite File | Tab-separated text, read once at start-up | File read |
| Developer to each project | `dotnet run` from the project folder | Local terminal |

The connection to MongoDB uses the configuration key `MongoDbSettings:ConnectionString`. The repository sets a local address on port 8081. Other environments set the value through configuration or environment variables, and the value is never written in the docs.

The MongoDB server is not part of the repository. The repository expects it to run locally. `MongoDB API/README.md` says it runs on Docker.

## Outside the system

- The static project page in `Project 1/docs/` is plain HTML, CSS and JavaScript. The apps do not serve it, and it is not drawn in the C4 model.

## Scope

In scope: the code in this repository, its configuration files, and its documentation.

Out of scope: the MongoDB server, the Windows Forms folder (it has no code), and any hosting or deployment.

**Evidence:** `Project 1/CourseSelector/Pages/Index.cshtml.cs`, `MongoDB API/Program.cs`, `MongoDB API/appsettings.json`, `MongoDB API/README.md`, `Project 1/CourseSelector/Services/CourseService.cs`, `Project 1/docs/index.html`
