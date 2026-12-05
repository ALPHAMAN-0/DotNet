# 7. Deployment view

The projects are built and run on a developer's machine. The repository has no deployment pipeline. The diagram is in the [C4 deployment page](../03-c4-model/05-deployment.md).

## How the projects are built and run

No deployment pipeline is in the repository. There is no Dockerfile, compose file, CI workflow or hosting config (observed in the file list). Everything runs locally with the .NET 9 SDK.

Steps, as `MongoDB API/README.md` describes them. The same pattern applies to each project:

1. Restore packages: `dotnet restore` in the project folder.
2. Build: `dotnet build`.
3. Run: `dotnet run`. The app listens on the URLs in its `Properties/launchSettings.json`.

The README for the Product API says the .NET 8.0 SDK is needed. The project targets .NET 9, so the README is out of date (see [R-11](11-risks-and-technical-debt.md)).

Ports from the launch settings files (observed):

| Project | HTTP URL | HTTPS URL |
|---------|----------|-----------|
| `HelloWorldNew/HelloWorldApp` | `http://localhost:5042` | `https://localhost:7113` |
| `Web API/EcommerceWebAPI` | `http://localhost:5108` | `https://localhost:7143` |
| `MVC/Buisness` | `http://localhost:5265` | `https://localhost:7159` |
| `MVC 01/Buisness` | `http://localhost:5265` | `https://localhost:7159` |
| `MongoDB API` | `http://localhost:5000` | `https://localhost:5001` |
| `Project 1/CourseSelector` | `http://localhost:5289` | `https://localhost:7264` |

`MVC 01/Buisness/` and `MVC/Buisness/` use the same port (5265). Run one at a time.

## Environments

| Environment | Where | How it is reached |
|-------------|-------|-------------------|
| Local development | The developer's machine, with `dotnet run` | The URLs above. The launch profiles set `ASPNETCORE_ENVIRONMENT` to `Development` |
| Production | Not defined in the repository | Not applicable: no hosting files exist |

## Infrastructure

- **MongoDB:** run it locally. The Product API README says Docker, on port 8081. The repository does not provide it.
- **Static project page:** `Project 1/docs/index.html` is plain HTML, CSS and JavaScript. The root `Project 1/readme.md` links to a GitHub Pages site. The repository has no deploy config for it.

## Configuration

Names are from `appsettings.json` and the development settings file. No values are written here.

| Setting key | Purpose | Required |
|-------------|---------|----------|
| `MongoDbSettings:ConnectionString` | Address of the MongoDB server | Yes, for the Product API. The file sets a local default |
| `MongoDbSettings:DatabaseName` | Name of the database | Yes, for the Product API. The file sets a default |
| `MongoDbSettings:ProductCollectionName` | Name of the collection for products | Yes, for the Product API. The file sets a default |
| `ASPNETCORE_ENVIRONMENT` | Set by the launch profile. Decides whether Swagger is on and whether HTTPS redirection is off for the Product API | No. Set by the launch profile |

The connection string in the repository is a local MongoDB address with no user name or password. For any other environment, set the value through environment variables or user secrets, not in the JSON files (see [section 11](11-risks-and-technical-debt.md)).

**Evidence:** `MongoDB API/README.md`, `MongoDB API/appsettings.json`, `MongoDB API/appsettings.Development.json`, `MongoDB API/Properties/launchSettings.json`, `Project 1/CourseSelector/Properties/launchSettings.json`, `Web API/EcommerceWebAPI/Properties/launchSettings.json`, `MVC/Buisness/Properties/launchSettings.json`, `HelloWorldNew/HelloWorldApp/Properties/launchSettings.json`
