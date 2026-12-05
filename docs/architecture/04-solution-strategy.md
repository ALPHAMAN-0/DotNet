# 4. Solution strategy

## Key choices

| Choice | Why (evidence or inferred) | Decision record |
|--------|----------------------------|-----------------|
| ASP.NET Core on .NET 9 for all web samples | All web projects target `net9.0` and use the ASP.NET Core SDK | [ADR-0002](../adr/0002-use-aspnet-core-on-dotnet-9.md) |
| MongoDB with the official .NET driver for the product API | `MongoDB API/MongoAPI.csproj` references `MongoDB.Driver` | [ADR-0003](../adr/0003-use-mongodb-for-product-api.md) |
| Course catalogue in code, prerequisites in a text file | `Project 1/CourseSelector/Services/CourseService.cs` | [ADR-0004](../adr/0004-course-catalogue-in-code-and-prerequisites-in-text-file.md) |
| Razor Pages with server-rendered form posts for CourseSelector | `Project 1/CourseSelector/Pages/Index.cshtml` and its page model file `Project 1/CourseSelector/Pages/Index.cshtml.cs` | [ADR-0005](../adr/0005-use-razor-pages-with-form-posts.md) |
| Record decisions as ADRs | This repository | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Structure choices

- **Folder per sample.** Each sample is self-contained, with its own project file, settings and code. Nothing is shared between folders. This keeps each example easy to read (inferred).
- **Layers only where needed.** `MongoDB API/` has controllers, a service and models. `Project 1/CourseSelector/` has pages, a service and a model. The minimal apps have no layers.
- **Dependency injection** is used in the larger apps (`MongoDB API/Program.cs`, `Project 1/CourseSelector/Program.cs`), with singleton services.
- **Quality approach.** Quality is kept by keeping code small. Automated tests are not used (see [section 10](10-quality-requirements.md)).

See [section 5](05-building-block-view.md) for the building blocks.
