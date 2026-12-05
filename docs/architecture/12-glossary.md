# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| .NET 9 | The .NET release all projects target (`net9.0`) |
| ASP.NET Core | Web framework used by the web samples |
| appsettings | JSON configuration files read by ASP.NET Core |
| ADR | Architecture Decision Record. A short file that records one decision (see [ADR index](../adr/README.md)) |
| arc42 | Template for architecture documents. This folder follows it |
| BSON | Binary JSON. The format MongoDB stores; the `Product` class uses BSON attributes |
| CORS | Cross-Origin Resource Sharing. The rules that allow a web page on another origin to call the API |
| Course catalogue | The list of courses in `Project 1/CourseSelector/Services/CourseService.cs` |
| Eligible course | A course whose prerequisites are all completed and that the student has not completed |
| Razor Pages | ASP.NET Core model where each page has a Razor view file and a page model class file |
| MVC | Model-View-Controller. Used by the `MVC/` and `MVC 01/` samples |
| Minimal API | ASP.NET Core style where routes are mapped in the startup file without controller classes |
| MongoDB | Document database used by the product API |
| ObjectId | MongoDB's default id type. `Product.Id` maps to it |
| Prerequisite | A course that must be completed before another course can be taken |
| Main Course | The default category in CourseSelector. It is listed first |
| Major | A category of courses for a specialisation, for example "Major in Information Systems" |
| Nullable reference types | C# feature that marks which references can be null. Enabled in some projects |
| Singleton | A service created once and shared for the whole app lifetime (CourseService, ProductService) |
| Swagger | Tool that gives a web page for the API's endpoints. Here it is on in development only |
| Top-level statements | Program style with no `Main` method. Used in the startup files of the web apps |
| Dependency injection | Passing services to classes through their constructors. The built-in container is used |
| launchSettings | File that sets the URL and environment for `dotnet run` in development |
