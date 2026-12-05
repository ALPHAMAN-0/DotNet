# 8. Crosscutting concepts

## Authentication and authorisation

Not applicable: none of the apps has login, roles or authorisation rules. The authorisation middleware is registered in several startup files, but no policy and no authorise attribute is used. Every MongoDB API endpoint is open.

## Configuration

- Settings use the standard app settings JSON files and the development settings file.
- The MongoDB API binds the `MongoDbSettings` section to a typed class (`MongoDB API/Models/MongoDbSettings.cs`).
- Launch ports and environment names are in each project's launch settings file (launchSettings.json, in its Properties folder).

## Logging

- Each app uses the built-in `ILogger<T>`.
- Log levels are `Information` by default and `Warning` for `Microsoft.AspNetCore` (settings files).
- The MongoDB API logs the connection string when it creates `ProductService` (see [section 11](11-risks-and-technical-debt.md)).
- Errors are logged with the exception and the product or id involved.

## Error handling

- MongoDB API controllers wrap each action in `try` and `catch`. They log the error and return HTTP 500 with a fixed message. Several messages tell the user to check that MongoDB runs.
- The health check returns the exception message in its body (`MongoDB API/Controllers/HealthController.cs`). This leaks internal detail to any caller.
- MVC and CourseSelector use the exception handler with an error page outside development.
- CourseService catches an exception while reading the prerequisite file, writes it to the console and continues with the catalogue as it is.

## Validation

- Model binding and the API controller attribute validate request bodies in the MongoDB API. No extra rules exist (no required or range attributes in `MongoDB API/Models/Product.cs`).
- CourseSelector checks only that some courses were selected before it computes results (`Project 1/CourseSelector/Pages/Index.cshtml.cs`).

## Persistence

- MongoDB API: MongoDB collection `Products` in database `ProductDatabase`, via `MongoClient`. Documents map to `Product` with BSON attributes.
- CourseSelector: no database. Courses are built in memory at start-up. The prerequisite file is read once.

## Cross-origin requests and HTTPS

- MongoDB API allows any origin, method and header through a CORS policy named `AllowAll` (`MongoDB API/Program.cs`).
- HTTPS redirection is on outside development in MongoDB API and CourseSelector. It is on in every environment in MVC and Web API.
- Swagger UI is on only in development (MongoDB API, Web API).

## Internationalisation

Not applicable: all text is in English. No resource files or culture settings are used.

## User interface

- MVC views use a shared layout file (`MVC/Buisness/Views/Shared/_Layout.cshtml`) with Bootstrap and jQuery from `MVC/Buisness/wwwroot/lib`.
- CourseSelector uses Bootstrap classes in Razor Pages (`Project 1/CourseSelector/Pages/Shared/_Layout.cshtml`).
