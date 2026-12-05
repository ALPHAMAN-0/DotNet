# 2. Architecture constraints

The constraints below come from the project files, the settings files and the folder layout.

## Technical constraints

| Constraint | Evidence |
|------------|----------|
| Every project targets .NET 9 (`net9.0`). All 13 project files were checked | Each `*.csproj`, for example `MongoDB API/MongoAPI.csproj` |
| Web projects use the ASP.NET Core SDK (`Microsoft.NET.Sdk.Web`) | `MVC/Buisness/Buisness.csproj`, `MVC 01/Buisness/Buisness.csproj`, `Web API/EcommerceWebAPI/EcommerceWebAPI.csproj`, `HelloWorldNew/HelloWorldApp/HelloWorldApp.csproj`, `MongoDB API/MongoAPI.csproj`, `Project 1/CourseSelector/CourseSelector.csproj` |
| Nullable reference types and implicit usings are on in the web projects | The `Nullable` and `ImplicitUsings` properties in the same project files |
| The Product API needs a MongoDB server at the address set in configuration (a local address on port 8081 by default) | `MongoDB API/appsettings.json`, `MongoDB API/README.md` |
| The Product API uses the official MongoDB .NET driver 2.24.0 | `MongoDB API/MongoAPI.csproj` |
| Swagger UI uses Swashbuckle 6.5.0 in the Product API and the Web API | `MongoDB API/MongoAPI.csproj`, `Web API/EcommerceWebAPI/EcommerceWebAPI.csproj` |
| The Web API also references `Microsoft.AspNetCore.OpenApi` 9.0.5 | `Web API/EcommerceWebAPI/EcommerceWebAPI.csproj` |
| CourseSelector reads the prerequisite file from the content root at start-up | `Project 1/CourseSelector/Services/CourseService.cs` |
| CourseSelector has no database and no login | `Project 1/CourseSelector/Program.cs` (no data store and no authentication registered) |

## Organisational constraints

- One folder per exercise or sample. Each folder has its own project or solution file and is built on its own. There is no solution file at the repository root.
- Launch ports are set in each project's `Properties/launchSettings.json`.
- Settings are in `appsettings.json` and `appsettings.Development.json`, with the same keys in both.
- The root `README.md` lists the folders. Short Markdown stubs at the root (for example `MVC.md` and `Project_1.md`) describe one folder each.
- Licence: `Project 1/LICENSE` is MIT. No licence file is at the repository root.
- Coursework context: `Project 1/readme.md` says the project was built as part of .NET coursework at AIUB.

## Conventions

- Dependency injection is used with singleton services in the larger apps (`MongoDB API/Program.cs`, `Project 1/CourseSelector/Program.cs`).
- The Product API and the CourseSelector use the controller and Razor Pages folder conventions of ASP.NET Core.
- Build output folders (`bin/`, `obj/`) are listed in the root `.gitignore`, but several of them are tracked in git anyway (see [R-17](11-risks-and-technical-debt.md)).

## Not applicable: runtime or hosting constraints

Not applicable: the repository has no Dockerfile, CI workflow or hosting configuration, so no hosting constraints are written in the code. See [section 7](07-deployment-view.md).

**Evidence:** `*.csproj` files, `MongoDB API/appsettings.json`, `Project 1/LICENSE`, `README.md`, `.gitignore`
