# 4. Solution strategy

The strategy is to keep each example small and separate. Each sample is its own project, uses only the framework features it needs, and runs with `dotnet run`.

## Key choices

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Web samples on one current runtime | ASP.NET Core on .NET 9 for all web samples. Every web project file targets `net9.0` | [ADR-0002](../04-adr/0002-use-aspnet-core-on-dotnet-9.md) |
| Product data with a driver and no schema setup | MongoDB, with the official .NET driver used in `ProductService` | [ADR-0003](../04-adr/0003-use-mongodb-for-product-api.md) |
| Course data that is easy to edit, and no database | Course list in code, prerequisites in a tab-separated file | [ADR-0004](../04-adr/0004-course-catalogue-in-code-and-prerequisites-in-text-file.md) |
| One page with one action | Razor Pages with server-rendered form posts | [ADR-0005](../04-adr/0005-use-razor-pages-with-form-posts.md) |
| Decisions that are visible later | Each decision is an ADR in `docs/04-adr/`, in the MADR format | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Quality goals in [section 1](01-introduction-and-goals.md) | Small code with no extra layers. Settings in configuration files. Quality is checked by reading the code, not by tests (see [section 10](10-quality-requirements.md)) | Not recorded as an ADR |

## Structure choices

- **Folder per sample.** Each sample is self-contained, with its own project file, settings and code. Nothing is shared between folders. This keeps each example easy to read (inferred). The root has no solution file that joins them.
- **Layers only where needed.** `MongoDB API/` has controllers, a service and models. `Project 1/CourseSelector/` has pages, a service and a model. The starter apps have no layers.
- **Dependency injection** is used in the larger apps (`MongoDB API/Program.cs`, `Project 1/CourseSelector/Program.cs`), with singleton services.
- **Top-level decomposition.** Each project is a standalone program. There is no client and server split between projects, except that the Product API is called by HTTP clients.

See [section 5](05-building-block-view.md) for the building blocks.

**Evidence:** `README.md`, `MongoDB API/MongoAPI.csproj`, `MongoDB API/Program.cs`, `Project 1/CourseSelector/Program.cs`, `Project 1/CourseSelector/Pages/Index.cshtml.cs`, `Project 1/CourseSelector/Services/CourseService.cs`
