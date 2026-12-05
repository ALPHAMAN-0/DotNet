# 8. Crosscutting concepts

These concepts apply across the projects. Each one says where it is in the code, and it does not repeat the decisions behind it (those are in the [ADRs](../04-adr/README.md)).

## Authentication and authorisation

Not applicable: none of the apps has login, roles or authorisation rules. The authorisation middleware (`UseAuthorization`) is registered in several startup files, but no policy and no authorise attribute is used anywhere. Every Product API endpoint is open.

## Configuration

- Settings use the standard app settings JSON files and the development settings file.
- The Product API binds the `MongoDbSettings` section to a typed class (`MongoDB API/Models/MongoDbSettings.cs`).
- Launch ports and the environment name are in each project's `Properties/launchSettings.json`.

## Logging

- Each app uses the built-in `ILogger<T>`.
- Log levels are `Information` by default and `Warning` for `Microsoft.AspNetCore`, in the settings files.
- The Product API logs the connection string at `Information` level when it creates `ProductService`. The log line includes the full string (see [R-02](11-risks-and-technical-debt.md)).
- Errors are logged with the exception and the product or id involved.

## Error handling

- Product API controllers wrap each action in `try` and `catch`. They log the error and return HTTP 500 with a fixed message. Several messages tell the user to check that MongoDB runs.
- The health check returns the exception message in its body (`MongoDB API/Controllers/HealthController.cs`). This shows internal detail to any caller (see [R-04](11-risks-and-technical-debt.md)).
- CourseSelector and the MVC apps use the exception handler with an error page outside development.
- CourseService catches an exception while reading the prerequisite file, writes it to the console and continues with the catalogue as it is.

## Validation

- The Product API binds and validates request bodies through model binding and the `[ApiController]` attribute. No extra rules exist. `MongoDB API/Models/Product.cs` has no required or range attributes.
- CourseSelector checks only that some courses were selected before it computes results (`Project 1/CourseSelector/Pages/Index.cshtml.cs`).

## Persistence

- Product API: the `Products` collection in the `ProductDatabase` database (names from configuration), through `MongoClient`. Documents map to `Product` with BSON attributes. The `Id` is a MongoDB ObjectId.
- CourseSelector: no database. Courses are built in memory at start-up, and the prerequisite file is read once.

## Cross-origin requests and HTTPS

- The Product API allows any origin, method and header through a CORS policy named `AllowAll` (`MongoDB API/Program.cs`).
- HTTPS redirection is on outside development in the Product API. It is on in every environment in CourseSelector, the MVC apps and the Web API (`UseHttpsRedirection` is not inside an environment check there). The Hello World app does not redirect.
- Swagger UI is on only in development (Product API and Web API).

## Testing

No test project exists in the repository, so no automated tests run. The requirements that lack tests are in the [RTM](../05-rtm/README.md) (NFR-04).

## Internationalisation

Not applicable: all text is in English. No resource files or culture settings are used.

## User interface

- The MVC views use a shared layout file (`MVC/Buisness/Views/Shared/_Layout.cshtml`) with Bootstrap and jQuery from `MVC/Buisness/wwwroot/lib`.
- CourseSelector uses Bootstrap classes in Razor Pages (`Project 1/CourseSelector/Pages/Shared/_Layout.cshtml`). It uses an accordion for the categories.

**Evidence:** `MongoDB API/Program.cs`, `MongoDB API/Services/ProductService.cs`, `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Controllers/HealthController.cs`, `Project 1/CourseSelector/Program.cs`, `Project 1/CourseSelector/Services/CourseService.cs`, `MVC/Buisness/Program.cs`, `Web API/EcommerceWebAPI/Program.cs`, `HelloWorldNew/HelloWorldApp/Program.cs`
