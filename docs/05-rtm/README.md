# Requirements Traceability Matrix

The requirements come from three places: the README files (the root `README.md`, `Project 1/readme.md` and `MongoDB API/README.md`), the behaviour the code clearly implements (source `Inferred from code`), and the non-functional settings visible in code or configuration. They were traced against commit `6e0f1bb` on 2026-12-06. The code has not changed since the earlier docs set (2026-12-05), and the status of each row was checked by reading the files named in it. No test was run.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Show the full course catalogue, grouped by category. | `Project 1/readme.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-use-razor-pages-with-form-posts.md) | `Project 1/CourseSelector/Pages/Index.cshtml`, `Project 1/CourseSelector/Services/CourseService.cs` | None (no automated test) | Implemented |
| FR-02 | Let the student select completed courses with checkboxes. | `Project 1/readme.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-use-razor-pages-with-form-posts.md) | `Project 1/CourseSelector/Pages/Index.cshtml`, `Project 1/CourseSelector/Pages/Index.cshtml.cs` | None (no automated test) | Implemented |
| FR-03 | Show the courses whose prerequisites are all completed, and leave out completed courses. | `Project 1/readme.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-course-catalogue-in-code-and-prerequisites-in-text-file.md) | `Project 1/CourseSelector/Services/CourseService.cs` (`GetAvailableCourses`) | None (no automated test) | Implemented |
| FR-04 | Load prerequisites from the prerequisite file. The values `Nil` and `-` mean no prerequisites. | Inferred from code | [§4](../02-arc42/04-solution-strategy.md), [ADR-0004](../04-adr/0004-course-catalogue-in-code-and-prerequisites-in-text-file.md) | `Project 1/CourseSelector/Services/CourseService.cs` (`LoadPrerequisitesFromFile`), `Project 1/CourseSelector/prereq.txt` | None (no automated test) | Implemented |
| FR-05 | Sort eligible courses: Main Course first, then category, then course code. | Inferred from code | [§6](../02-arc42/06-runtime-view.md) | `Project 1/CourseSelector/Services/CourseService.cs` (`GetAvailableCourses`) | None (no automated test) | Implemented |
| FR-06 | Recommend the best course combination for each semester. | `Project 1/readme.md` | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-12) | None found in code | None (no automated test) | Not implemented |
| FR-07 | Save or export an academic plan. | `Project 1/readme.md` | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-12), [ADR-0005](../04-adr/0005-use-razor-pages-with-form-posts.md) | None found in code. The page keeps no state | None (no automated test) | Not implemented |
| FR-08 | Show a graduation pathway and a visual map of course dependencies. | `Project 1/readme.md` | [§11](../02-arc42/11-risks-and-technical-debt.md) (R-12) | None found in code | None (no automated test) | Not implemented |
| FR-09 | Create and list products through the REST API (POST and GET on the product route). | `MongoDB API/README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-use-mongodb-for-product-api.md) | `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Services/ProductService.cs` | None (no automated test) | Implemented |
| FR-10 | Get, update and delete one product by its id. | `MongoDB API/README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-use-mongodb-for-product-api.md) | `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Services/ProductService.cs` | None (no automated test) | Implemented |
| FR-11 | Filter products by category and list the products in stock. | `MongoDB API/README.md` | [§5](../02-arc42/05-building-block-view.md) | `MongoDB API/Controllers/ProductController.cs` (`GetProductsByCategory`, `GetInStockProducts`) | None (no automated test) | Implemented |
| FR-12 | Report whether the API and the database respond, with a ping route that does not use the database. | Inferred from code | [§6](../02-arc42/06-runtime-view.md) | `MongoDB API/Controllers/HealthController.cs` | None (no automated test) | Implemented |
| FR-13 | Return fixed text from the minimal endpoints: a GET route at `/siam`, a POST route at `/hello`, and a status text at the root route (GET). | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Web API/EcommerceWebAPI/Program.cs` | None (no automated test) | Implemented |
| FR-14 | Provide C# console examples for the listed concepts: syntax, OOP, generics, collections and LINQ. | `README.md` (root) | [§5](../02-arc42/05-building-block-view.md) | `C# /OOPS/Encapsulation.cs`, `C# /Interface/Interface/Program.cs`, `C# /Methods/Overloading.cs`, `C# /Generics/Generics/Program.cs`, `RIder/Constructor/Constructor/Program.cs` | None (no automated test) | Partial |
| FR-15 | Provide a Windows Forms desktop application. | `README.md` (root) | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-13) | None. The folder `Windows Froms(AIUB)/` has only a `.gitignore` file | None (no automated test) | Not implemented |
| FR-16 | Serve home, privacy and error pages in the MVC sample. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `MVC/Buisness/Controllers/HomeController.cs`, `MVC/Buisness/Views/Home/Index.cshtml` | None (no automated test) | Implemented |
| FR-17 | Return "Hello World!" at the root route in the starter app. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `HelloWorldNew/HelloWorldApp/Program.cs` | None (no automated test) | Implemented |
| FR-18 | Show the prerequisites of each eligible course in the results. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [C4 Level 3](../03-c4-model/03-component.md) | `Project 1/CourseSelector/Pages/Index.cshtml` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Read database settings from the app settings files through a typed section (`MongoDbSettings`). | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#configuration) | `MongoDB API/Program.cs`, `MongoDB API/Models/MongoDbSettings.cs` | None (no automated test) | Implemented |
| NFR-02 | Catch database errors, log them, and return HTTP 500 without stopping the app. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling), [§10](../02-arc42/10-quality-requirements.md) (QS-03) | `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Controllers/HealthController.cs` | None (no automated test) | Implemented |
| NFR-03 | Show Swagger UI only in the development environment. | `MongoDB API/README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#cross-origin-requests-and-https) | `MongoDB API/Program.cs`, `Web API/EcommerceWebAPI/Program.cs` | None (no automated test) | Implemented |
| NFR-04 | Automated tests exist for application code. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-09) | None. No test project exists. | None (no automated test) | Not implemented |
| NFR-05 | Every project targets .NET 9 (`net9.0`). | Inferred from code | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0002](../04-adr/0002-use-aspnet-core-on-dotnet-9.md) | `MongoDB API/MongoAPI.csproj`, `Project 1/CourseSelector/CourseSelector.csproj`, `Web API/EcommerceWebAPI/EcommerceWebAPI.csproj` and the other project files | None (no automated test) | Implemented |
| NFR-06 | The Product API accepts cross-origin calls from any origin, with any method and any header. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#cross-origin-requests-and-https), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-03) | `MongoDB API/Program.cs` (`AllowAll` policy) | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 24 (18 FR, 6 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 18 / 1 / 5 / 0 / 0 |

## Gaps

**Requirements without tests:** all 24 requirements, because no test project exists.

**Documented features missing from the code:**

- FR-06: semester planning and course combination recommendations (`Project 1/readme.md`).
- FR-07: saving and exporting a plan (`Project 1/readme.md`). The CourseSelector page keeps no state (see [ADR-0005](../04-adr/0005-use-razor-pages-with-form-posts.md)). The readme's "create a new profile" step has no code either.
- FR-08: graduation pathway and dependency visualisation (`Project 1/readme.md`).
- FR-15: Windows Forms desktop application (root `README.md`). The folder has no code.
- FR-14 (Partial): the console examples cover the concepts. Collections and generics appear in `C# /Generics/Generics/Program.cs`. LINQ appears only in `RIder/Constructor/Constructor/Program.cs`. The listed concepts are shown, but not every concept has a file of its own.

**Behaviour gaps found while reading:**

- The prerequisite file can name codes that are not in the catalogue. They are ignored without a message (see [R-05](../02-arc42/11-risks-and-technical-debt.md)).
- No authentication protects the product write routes (see [R-01](../02-arc42/11-risks-and-technical-debt.md)).
- CORS allows any origin (see [R-03](../02-arc42/11-risks-and-technical-debt.md), NFR-06).
- The health route returns internal error text (see [R-04](../02-arc42/11-risks-and-technical-debt.md)).
- The Product API README gives the .NET 8.0 SDK as the prerequisite, but the project targets .NET 9 (see [R-11](../02-arc42/11-risks-and-technical-debt.md)).

**Rows added on 2026-12-06:** FR-18 (prerequisites shown per eligible course, found in the results view) and NFR-06 (CORS, found in the startup code). No requirement was removed, renumbered or reused.
