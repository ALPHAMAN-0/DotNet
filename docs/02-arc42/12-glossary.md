# 12. Glossary

Terms are sorted alphabetically. Project names are the ones used in the [C4 model](../03-c4-model/README.md).

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short file that records one decision (see the [ADR index](../04-adr/README.md)) |
| appsettings | JSON configuration files that ASP.NET Core reads |
| arc42 | The template for architecture documents. This folder follows it |
| ASP.NET Core | The web framework used by the web samples |
| BSON | Binary JSON, the format MongoDB stores. The `Product` class uses BSON attributes |
| C4 model | A way to draw software at four zoom levels. See the [C4 model](../03-c4-model/README.md) |
| Course Service | The class in CourseSelector that holds the catalogue and works out eligibility |
| CourseSelector | The Razor Pages app that shows the courses a student can take next |
| CORS | Cross-Origin Resource Sharing. The rules that allow a web page on another origin to call the API |
| Dependency injection | Passing services to classes through their constructors. The built-in container is used |
| Eligible course | A course whose prerequisites are all completed, and that the student has not completed |
| launchSettings | The file that sets the URL and environment for `dotnet run` in development |
| Main Course | The default category in CourseSelector. It is listed first |
| Major | A category of courses for a specialisation, for example "Major in Information Systems" |
| MADR | Markdown Architectural Decision Records, the ADR format used here |
| Minimal API | ASP.NET Core style where routes are mapped in the startup file, without controller classes |
| MongoDB | The document database used by the Product API |
| MVC | Model-View-Controller. Used by the `MVC/` and `MVC 01/` samples |
| .NET 9 | The .NET release that all projects target (`net9.0`) |
| Nullable reference types | A C# feature that marks which references can be null. Enabled in the web projects |
| ObjectId | MongoDB's default id type. `Product.Id` maps to it |
| Prerequisite | A course that must be completed before another course can be taken |
| Prerequisite File | The tab-separated file `prereq.txt`, read by the Course Service at start-up |
| Product API | The REST API for products, backed by MongoDB (`MongoDB API/`) |
| RTM | Requirements traceability matrix. The table that links each requirement to design, code and tests |
| Razor Pages | An ASP.NET Core model where each page has a Razor view file and a page model class file |
| Singleton | A service that is created once and shared for the whole app lifetime (Course Service, Product Service) |
| Starter Web Apps | The Hello World app, the two MVC apps and the minimal Web API. Each is a small template-style app |
| Swagger | A tool that gives a web page listing the API's endpoints. Here it is on in development only |
| Top-level statements | A program style with no `Main` method. Used in the startup files of the web apps |
