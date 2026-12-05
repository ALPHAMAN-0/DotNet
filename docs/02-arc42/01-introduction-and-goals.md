# 1. Introduction and goals

The repository is a set of learning projects that show C# and .NET 9 from the basics to small web apps, so a learner can read one folder and see one idea.

## Requirements overview

The repository is a set of .NET learning projects. It covers C# basics, object-oriented programming, ASP.NET Core web apps, a REST API backed by MongoDB, and one course planning app. The root `README.md` calls it a "comprehensive .NET learning repository". The full list of requirements, with their status, is in the [RTM](../05-rtm/README.md).

| Area | What it shows | Folder |
|------|---------------|--------|
| C# exercises | Syntax, methods, OOP, generics, interfaces, sealed and abstract classes, value and reference types, copying, input validation | `C# /` |
| Hello World | Minimal ASP.NET Core app with one route | `HelloWorldNew/HelloWorldApp/` |
| MVC | ASP.NET Core MVC views, controllers and layout (two copies) | `MVC/Buisness/`, `MVC 01/Buisness/` |
| Web API | Minimal endpoints, controller setup and a Swagger setup | `Web API/EcommerceWebAPI/` |
| MongoDB API | Product CRUD REST API on MongoDB, with a health check | `MongoDB API/` |
| CourseSelector | Works out eligible courses from completed courses and prerequisites | `Project 1/CourseSelector/` |
| Riders examples | Small console samples made in JetBrains Rider | `RIder/` |
| Windows Forms | Placeholder only. The folder holds a `.gitignore` and no code | `Windows Froms(AIUB)/` |

## Quality goals

The goals are in priority order. Each one is based on evidence in the code or the README. Where the repository does not state the motivation, it is marked `(inferred)`.

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Usability (learnability): a learner can read one folder and see one idea | Each sample has its own folder and project file, and the root README lists them (inferred from the folder structure) | None stated. See [section 10](10-quality-requirements.md) |
| 2 | Functional correctness: CourseSelector offers a course only when all its prerequisites are completed | The core feature of the app (`CourseService.GetAvailableCourses`) | FR-03, FR-04 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 3 | Portability: each project starts with `dotnet run` after restore, with no other services except MongoDB for the Product API | The READMEs and launch profiles describe this setup (inferred for the portability label) | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Maintainability: keep settings out of the code and keep the code small | Connection settings come from `MongoDbSettings`, and the samples avoid extra layers (inferred) | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Interest |
|------|----------|
| Repository owner (the learner who wrote the code) | Learning, working examples, a public portfolio |
| Course instructors and students | Read and run the examples (inferred: the project readme says it is coursework) |
| Visitors of the public repository | Read the code and the CourseSelector project page (inferred) |
| Contributors | The CourseSelector readme invites issues and pull requests |

**Evidence:** `README.md`, `Project 1/readme.md`, `Project 1/CourseSelector/Services/CourseService.cs`, `MongoDB API/appsettings.json`, `Project 1/LICENSE`
