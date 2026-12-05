# Requirements traceability matrix

Last updated: 2026-12-05.

## Where the requirements come from

- **README files in the repository**: the root `README.md`, `Project 1/readme.md` and `MongoDB API/README.md`. Their feature lists are used as requirements.
- **Inferred from code**: behaviour that the code shows but no README states. These rows are marked `Inferred from code`.

Each requirement has a design link (an arc42 section or an ADR), the code that implements it, the test that verifies it, and a status.

## Status legend

| Status | Meaning |
|--------|---------|
| `Implemented` | The code does what the requirement says. Static reading only. |
| `Partial` | Some of the requirement is in the code. |
| `Not implemented` | The requirement is described in a README, but the code does not have it. |
| `Unverified` | Cannot be told from static reading. |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Show the full course catalogue, grouped by category. | `Project 1/readme.md` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-use-razor-pages-with-form-posts.md) | `Project 1/CourseSelector/Pages/Index.cshtml`, `Project 1/CourseSelector/Services/CourseService.cs` | None (no automated test) | Implemented |
| FR-02 | Let the student select completed courses with checkboxes. | `Project 1/readme.md` | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-use-razor-pages-with-form-posts.md) | `Project 1/CourseSelector/Pages/Index.cshtml`, `Project 1/CourseSelector/Pages/Index.cshtml.cs` | None (no automated test) | Implemented |
| FR-03 | Show the courses whose prerequisites are all completed, and leave out completed courses. | `Project 1/readme.md` | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-course-catalogue-in-code-and-prerequisites-in-text-file.md) | `Project 1/CourseSelector/Services/CourseService.cs` (`GetAvailableCourses`) | None (no automated test) | Implemented |
| FR-04 | Load prerequisites from the prerequisite file. The values `Nil` and `-` mean no prerequisites. | Inferred from code | [§4](../architecture/04-solution-strategy.md), [ADR-0004](../adr/0004-course-catalogue-in-code-and-prerequisites-in-text-file.md) | `Project 1/CourseSelector/Services/CourseService.cs` (`LoadPrerequisitesFromFile`), `Project 1/CourseSelector/prereq.txt` | None (no automated test) | Implemented |
| FR-05 | Sort eligible courses: Main Course first, then category, then course code. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `Project 1/CourseSelector/Services/CourseService.cs` (`GetAvailableCourses`) | None (no automated test) | Implemented |
| FR-06 | Recommend the best course combination for each semester. | `Project 1/readme.md` | [§11](../architecture/11-risks-and-technical-debt.md) (R-12) | None found in code | None (no automated test) | Not implemented |
| FR-07 | Save or export an academic plan. | `Project 1/readme.md` | [§11](../architecture/11-risks-and-technical-debt.md) (R-12) | None found in code | None (no automated test) | Not implemented |
| FR-08 | Show a graduation pathway and a visual map of course dependencies. | `Project 1/readme.md` | [§11](../architecture/11-risks-and-technical-debt.md) (R-12) | None found in code | None (no automated test) | Not implemented |
| FR-09 | Create and list products through the REST API (POST and GET on the product route). | `MongoDB API/README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-use-mongodb-for-product-api.md) | `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Services/ProductService.cs` | None (no automated test) | Implemented |
| FR-10 | Get, update and delete one product by its id. | `MongoDB API/README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-use-mongodb-for-product-api.md) | `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Services/ProductService.cs` | None (no automated test) | Implemented |
| FR-11 | Filter products by category and list the products in stock. | `MongoDB API/README.md` | [§5](../architecture/05-building-block-view.md) | `MongoDB API/Controllers/ProductController.cs` (`GetProductsByCategory`, `GetInStockProducts`) | None (no automated test) | Implemented |
| FR-12 | Report whether the API and the database respond, with a ping route that does not use the database. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `MongoDB API/Controllers/HealthController.cs` | None (no automated test) | Implemented |
| FR-13 | Return fixed text from the minimal endpoints for the siam route (GET) and the hello route (POST), and a status text at the root route (GET). | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Web API/EcommerceWebAPI/Program.cs` | None (no automated test) | Implemented |
| FR-14 | Provide C# console examples for the listed concepts: syntax, OOP, LINQ and collections. | `README.md` (root) | [§5](../architecture/05-building-block-view.md) | `C# /OOPS/Encapsulation.cs`, `C# /Interface/Interface/Program.cs`, `C# /Methods/Overloading.cs` | None (no automated test) | Partial |
| FR-15 | Provide a Windows Forms desktop application. | `README.md` (root) | [§5](../architecture/05-building-block-view.md) (R-13) | None. The folder `Windows Froms(AIUB)/` has only a `.gitignore` file. | None (no automated test) | Not implemented |
| FR-16 | Serve home, privacy and error pages in the MVC sample. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `MVC/Buisness/Controllers/HomeController.cs`, `MVC/Buisness/Views/Home/Index.cshtml` | None (no automated test) | Implemented |
| FR-17 | Return "Hello World!" at the root route in the starter app. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `HelloWorldNew/HelloWorldApp/Program.cs` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Read database settings from the app settings files through a typed section (`MongoDbSettings`). | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `MongoDB API/Program.cs`, `MongoDB API/Models/MongoDbSettings.cs` | None (no automated test) | Implemented |
| NFR-02 | Catch database errors, log them, and return HTTP 500 without stopping the app. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) (QS-03) | `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Controllers/HealthController.cs` | None (no automated test) | Implemented |
| NFR-03 | Show Swagger UI only in the development environment. | `MongoDB API/README.md` | [§8](../architecture/08-crosscutting-concepts.md) | `MongoDB API/Program.cs`, `Web API/EcommerceWebAPI/Program.cs` | None (no automated test) | Implemented |
| NFR-04 | Automated tests exist for application code. | Inferred from code | [§10](../architecture/10-quality-requirements.md), [§11](../architecture/11-risks-and-technical-debt.md) (R-09) | None. No test project exists. | None (no automated test) | Not implemented |
| NFR-05 | Every web project targets .NET 9 (`net9.0`). | Inferred from code | [§2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-use-aspnet-core-on-dotnet-9.md) | `MongoDB API/MongoAPI.csproj`, `Project 1/CourseSelector/CourseSelector.csproj`, `Web API/EcommerceWebAPI/EcommerceWebAPI.csproj` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 17 functional (FR) and 5 non-functional (NFR), 22 in total.
- Automated tests: 0 of 22 have an automated test. No test project exists.
- Implemented: 12 FR and 4 NFR.
- Partial: 1 FR (FR-14).
- Not implemented: 4 FR (FR-06, FR-07, FR-08, FR-15) and 1 NFR (NFR-04).

## Gaps

**Requirements without tests:** all 22 requirements, because no test project exists.

**Documented features missing from the code:**

- FR-06: semester planning and course combination recommendations (`Project 1/readme.md`).
- FR-07: saving and exporting a plan (`Project 1/readme.md`). The CourseSelector page keeps no state (see [ADR-0005](../adr/0005-use-razor-pages-with-form-posts.md)).
- FR-08: graduation pathway and dependency visualisation (`Project 1/readme.md`).
- FR-15: Windows Forms desktop application (root `README.md`). The folder has no code.
- FR-14: LINQ and collections appear in only one exercise file each (static check).

**Behaviour gaps found while reading:**

- The prerequisite file can name codes that are not in the catalogue. They are ignored without a message (see [risk R-05](../architecture/11-risks-and-technical-debt.md)).
- No authentication protects the product write routes (see [risk R-01](../architecture/11-risks-and-technical-debt.md)).
