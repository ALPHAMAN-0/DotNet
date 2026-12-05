# 11. Risks and technical debt

Each item has a short mitigation. Items are ordered by how much they matter for a public repository.

| ID | Risk or debt | Where seen | Suggested mitigation |
|----|--------------|------------|----------------------|
| R-01 | MongoDB API endpoints have no authentication. Anyone who can reach the server can create, change or delete products. | `MongoDB API/Controllers/ProductController.cs` | Before any shared deployment, add authentication and an authorisation policy on write routes. Keep it local for learning use. |
| R-02 | The connection string is logged at Information level when the service starts. Credentials in a real connection string would be written to logs. | `MongoDB API/Services/ProductService.cs` (constructor) | Log only the database name. Move secrets out of JSON files into environment variables or user secrets. |
| R-03 | Any origin, method and header is allowed by CORS. | `MongoDB API/Program.cs` (`AllowAll` policy) | Restrict origins to the front-end origins that are needed. |
| R-04 | The health route returns the exception message to the caller. | `MongoDB API/Controllers/HealthController.cs` | Return a generic message in production and log the detail. |
| R-05 | Two sources of truth for CourseSelector data. The catalogue is in code (94 entries), and prerequisites are in a text file (100 rows). Codes in the text file that are not in the catalogue are silently ignored. | `Project 1/CourseSelector/Services/CourseService.cs`, `Project 1/CourseSelector/prereq.txt` | Load the whole catalogue from one data file. Report unknown codes at start-up. |
| R-06 | The subjects file is not read by the code. | `Project 1/CourseSelector/Subjects.txt` | Either read it or remove it. |
| R-07 | The `SemesterOrder` property on `Course` is set but never used. | `Project 1/CourseSelector/Models/Course.cs` | Remove it or use it in the planning feature (see the RTM gaps). |
| R-08 | The MongoDB API route for an id that is not a valid ObjectId may fail with a server error instead of a client error (inferred from the code, not run). | `MongoDB API/Services/ProductService.cs`, `MongoDB API/Models/Product.cs` | Validate the id format and return HTTP 400 for bad input. |
| R-09 | No automated tests exist in the repository. | Whole repository | Add a test project for CourseService and for the product routes. |
| R-10 | Template leftovers. The HTTP request file calls the weatherforecast route, which no controller serves. The Web API README is empty. | `Web API/EcommerceWebAPI/EcommerceWebAPI.http`, `Web API/EcommerceWebAPI/README.md` | Remove the leftover request or add the endpoint. Add a short README. |
| R-11 | README version mismatch. `MongoDB API/README.md` says .NET 8.0 SDK, but the project targets .NET 9. It also says the API runs on port 8081 for MongoDB, and the launch profile uses ports 5000 and 5001 for the API. | `MongoDB API/README.md`, `MongoDB API/MongoAPI.csproj`, `MongoDB API/Properties/launchSettings.json` | Update the README to match the project. |
| R-12 | Documented features are missing. The CourseSelector README describes planning, export and a graduation path that the code does not have. | `Project 1/readme.md`, `Project 1/CourseSelector/` | Either build the features or change the README. See the RTM gaps. |
| R-13 | The Windows Forms folder has no code, although the root README lists it as a desktop section. | `Windows Froms(AIUB)/` | Add the project or mark the section as planned. |
| R-14 | Duplicate MVC template. `MVC/Buisness/` and `MVC 01/Buisness/` are near-identical. | Both folders | Keep one, or note the difference in each README. |
| R-15 | Vendored browser libraries (Bootstrap, jQuery) are kept in the wwwroot lib folder of the MVC projects. They are not reviewed by this document. | `MVC/Buisness/wwwroot/lib`, `MVC 01/Buisness/wwwroot/lib` | Restore them with a package manager and do not keep them in source control. |
| R-16 | Hard-coded assumption that the prerequisite file is in the content root. A missing file causes no error. The catalogue then has no prerequisites. | `Project 1/CourseSelector/Services/CourseService.cs` | Log a warning when the file is missing. |
