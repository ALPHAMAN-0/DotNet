# 2. Architecture constraints

## Technical constraints

| Constraint | Evidence |
|-----------|----------|
| Target framework is .NET 9 (`net9.0`) for every project | Each project file, for example `MongoDB API/MongoAPI.csproj` |
| Web projects use the ASP.NET Core SDK (`Microsoft.NET.Sdk.Web`) | Project files in `MVC/`, `MVC 01/`, `Web API/`, `HelloWorldNew/`, `MongoDB API/`, `Project 1/` |
| Nullable reference types and implicit usings are on in some projects | `MVC/Buisness/Buisness.csproj`, `RIder/LabTask/LabTask/LabTask.csproj` |
| The product API needs a MongoDB server on the local port set in config | `MongoDB API/appsettings.json` (local address on port 8081), `MongoDB API/README.md` |
| MongoDB API uses the official MongoDB .NET driver 2.24.0 | `MongoDB API/MongoAPI.csproj` |
| Swagger UI uses Swashbuckle 6.5.0 | `MongoDB API/MongoAPI.csproj`, `Web API/EcommerceWebAPI/EcommerceWebAPI.csproj` |
| CourseSelector reads the prerequisite file from the content root at start-up | `Project 1/CourseSelector/Services/CourseService.cs` |
| CourseSelector has no database and no login | `Project 1/CourseSelector/Program.cs` (no data store registered) |

## Organisational and convention constraints

- One folder per exercise or sample. Each folder has its own project or solution file and is built on its own. There is no root solution.
- Launch ports are set in each project's launch settings file (launchSettings.json, in its Properties folder).
- Settings go in the app settings JSON file and the development settings file, with the same keys in both.
- The root `README.md` lists the folders. The per-folder Markdown files at the root are short stubs.
- License: `Project 1/LICENSE` is MIT. No license file is at the repository root (observed).
- Coursework context: `Project 1/readme.md` says the project is part of .NET coursework at AIUB.

## Not applicable: runtime or hosting constraints

Not applicable: the repository has no Dockerfile, CI workflow or hosting configuration, so no hosting constraints are written in the code. See [section 7](07-deployment-view.md).
