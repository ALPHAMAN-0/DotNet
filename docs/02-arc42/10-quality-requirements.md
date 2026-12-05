# 10. Quality requirements

The quality goals and their priority are in [section 1](01-introduction-and-goals.md). The quality tree below uses the ISO 25010 names. It is inferred from the code and the README.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> C["Functional correctness"]
    Q --> U["Usability (learnability)"]
    Q --> M["Maintainability"]
    Q --> R["Reliability"]
    Q --> P["Portability"]
    C --> QS01["QS-01 eligibility rule"]
    C --> QS02["QS-02 unknown prerequisite code"]
    U --> UN["No scenario yet"]
    M --> QS05["QS-05 connection string from configuration"]
    R --> QS03["QS-03 database down"]
    P --> QS04["QS-04 clean clone runs"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response. The measure is a real one only where the repository states it. Otherwise it is `Target not defined`.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Functional correctness | Given a set of completed course codes, when the student posts the form, then a course is listed only if it is not completed and all its prerequisites are completed (`CourseService.GetAvailableCourses`) | Target not defined. Implemented in code, not verified by a test | [FR-03](../05-rtm/README.md#functional-requirements) |
| QS-02 | Functional correctness | Given a prerequisite code that is not in the catalogue, when the prerequisite file loads, then no course is added for that code and the code is ignored without a message | Target not defined. Implemented, not verified by a test | [FR-04](../05-rtm/README.md#functional-requirements) |
| QS-03 | Reliability | Given MongoDB is not running, when a client calls the health route, then the API returns HTTP 500 with status unhealthy, and the process does not crash | Target not defined. Implemented in code, not verified by a test | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-04 | Portability | Given a clean clone and the .NET 9 SDK, when a developer runs restore and run in one project folder, then that app starts on its launch URL | Unverified: no build was run for this document | [NFR-05](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Maintainability | Given a new environment, when the developer sets the MongoDB connection string in configuration, then the Product API uses it without a code change | Target not defined. Implemented | [NFR-01](../05-rtm/README.md#non-functional-requirements) |

Automated tests: none. The repository has no test project (see the [requirements traceability matrix](../05-rtm/README.md)).

**Evidence:** `Project 1/CourseSelector/Services/CourseService.cs`, `MongoDB API/Controllers/HealthController.cs`, `MongoDB API/Program.cs`, `MongoDB API/appsettings.json`, `MongoDB API/README.md`, `MongoDB API/MongoAPI.csproj`
