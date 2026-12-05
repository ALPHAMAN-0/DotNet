# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"]
    Q --> C["Correctness"]
    Q --> U["Usability for learners"]
    Q --> M["Maintainability"]
    Q --> R["Runnability"]
    C --> C1["Prerequisite rules applied exactly"]
    U --> U1["One idea per folder"]
    M --> M1["Settings kept out of code"]
    R --> R1["Runs with dotnet run after restore"]
```

Quality goals and their priority are in [section 1](01-introduction-and-goals.md). The tree above is inferred from the code and README.

## Quality scenarios

| ID | Quality | Scenario | Evidence | Status |
|----|---------|----------|----------|--------|
| QS-01 | Correctness | Given completed courses, when the student posts the form, then a course is listed only if all its prerequisites are in the completed list and it is not completed itself. | `Project 1/CourseSelector/Services/CourseService.cs` | Implemented in code. Not verified by a test. |
| QS-02 | Correctness | Given a prerequisite code that is not in the catalogue, when the file loads, then the code does not add a course for it. | `Project 1/CourseSelector/Services/CourseService.cs` (`FindCourse`) | Implemented. The unknown code is silently ignored. |
| QS-03 | Diagnosability | Given MongoDB is not running, when a client calls the health route, then the API returns HTTP 500 and a status of unhealthy, and does not crash. | `MongoDB API/Controllers/HealthController.cs` | Implemented in code. Not verified by a test. |
| QS-04 | Runnability | Given a clean clone and the .NET 9 SDK, when a developer runs restore and run in one project folder, then that app starts on its launch URL. | `MongoDB API/README.md`, the launch settings file in each project folder | Unverified (no build was run for this document). |
| QS-05 | Maintainability | Given a new environment, when the developer sets the MongoDB connection string, then the app uses it without a code change. | `MongoDB API/Program.cs`, `MongoDB API/appsettings.json` | Implemented. |

Automated tests: none. The repository has no test project (see [requirements traceability matrix](../requirements/traceability-matrix.md)).
