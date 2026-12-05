# 7. Deployment view

## How the projects are built and run

No deployment pipeline is in the repository. There is no Dockerfile, compose file, CI workflow or hosting config (observed in the file list). Everything runs locally with the .NET 9 SDK.

Steps, as `MongoDB API/README.md` describes them (the same pattern applies to each project):

1. Restore packages: `dotnet restore` in the project folder.
2. Build: `dotnet build`.
3. Run: `dotnet run`. The apps listen on the URLs in their launch settings file (the file named launchSettings.json in each project's Properties folder).

Ports from the launch settings files (observed):

| Project | HTTP URL |
|---------|----------|
| HelloWorldNew/HelloWorldApp | localhost port 5042 |
| Web API/EcommerceWebAPI | localhost port 5108 |
| MVC/Buisness | localhost port 5265 |
| MongoDB API | localhost port 5000 |
| Project 1/CourseSelector | localhost port 5289 |

`MVC 01/Buisness/` and `MVC/Buisness/` use the same port (5265). Run one at a time.

## Configuration

| Setting | Where | Used by |
|---------|-------|---------|
| `MongoDbSettings:ConnectionString` | `MongoDB API/appsettings.json` and the development settings file in the same folder | MongoDB API |
| `MongoDbSettings:DatabaseName` | same files | MongoDB API |
| `MongoDbSettings:ProductCollectionName` | same files | MongoDB API |
| `ASPNETCORE_ENVIRONMENT` | Set by the launch profile or the environment (standard ASP.NET Core variable, inferred) | Decides whether Swagger and HTTPS redirection are on |

The connection string in the repository is a local MongoDB address with no user name or password (the scheme is the standard `mongodb` one). For any other environment, set the value through environment variables or user secrets, not in the JSON files (see [section 11](11-risks-and-technical-debt.md)).

## Infrastructure

- MongoDB: run it locally (the README says Docker, port 8081). The repository does not provide it.
- Static project page: `Project 1/docs/index.html` is plain HTML, CSS and JavaScript. The root `Project 1/readme.md` links to a GitHub Pages site. The repository has no deploy config for it.

Not applicable: no cloud, container or cluster deployment is defined in the code.
