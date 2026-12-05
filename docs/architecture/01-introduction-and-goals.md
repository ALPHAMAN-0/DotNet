# 1. Introduction and goals

## Purpose

The repository is a set of .NET learning projects. It covers C# basics, object-oriented programming, ASP.NET Core web apps, a REST API backed by MongoDB, and one course planning app. The root `README.md` describes it as a "comprehensive .NET learning repository".

## Key features

| Area | What it shows | Folder |
|------|---------------|--------|
| C# exercises | Syntax, methods, OOP, generics, interfaces, sealed and abstract classes, value and reference types, copying, input validation | `C# /` |
| Hello World | Minimal ASP.NET Core app with one route | `HelloWorldNew/HelloWorldApp/` |
| MVC | ASP.NET Core MVC views, controllers and layout (two copies) | `MVC/Buisness/`, `MVC 01/Buisness/` |
| Web API | Minimal endpoints and a Swagger setup | `Web API/EcommerceWebAPI/` |
| MongoDB API | Product CRUD REST API on MongoDB, with health check | `MongoDB API/` |
| CourseSelector | Works out eligible courses from completed courses and prerequisites | `Project 1/CourseSelector/` |
| Riders examples | Small console samples made in JetBrains Rider | `RIder/` |

## Top quality goals

1. **Clarity of examples.** A learner can read one folder and see one idea. (inferred from the folder structure and the README)
2. **Correct prerequisite logic.** CourseSelector must only offer a course when all its prerequisites are completed.
3. **Runs locally with the .NET 9 SDK.** Each project starts with `dotnet run`, with no other services except MongoDB for the API.
4. **Simple code over frameworks.** Each app is small and uses a few framework features. No app adds layers that the examples do not need.

Quality goals are discussed in [section 10](10-quality-requirements.md).

## Stakeholders

| Role | Interest |
|------|----------|
| Repository owner (the learner who wrote the code) | Learning, working examples, a public portfolio |
| Course instructors and students | Read and run the examples (inferred: README mentions coursework at AIUB) |
| Visitors of the public repository | Read the code and the CourseSelector page (inferred) |
| Contributors | The CourseSelector README invites issues and pull requests |
