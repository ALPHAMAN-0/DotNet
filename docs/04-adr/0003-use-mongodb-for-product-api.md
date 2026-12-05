---
status: accepted
date: 2025-08-05
decision-makers: project maintainers
---

# Use MongoDB with the official .NET driver for the product API

## Context and Problem Statement

The `MongoDB API/` sample is a REST API for products. Each product has a name, description, price, category and stock flag. The sample shows NoSQL data access and CRUD with a driver. The repository has no other data store. Which database and access library should the product API use?

## Decision Drivers

* Show a document database and a driver, not only a relational schema
* Data survives restarts
* Little setup for a learner

## Considered Options

* MongoDB with the official `MongoDB.Driver` package
* SQL Server or SQLite with Entity Framework Core
* In-memory list

## Decision Outcome

Chosen option: "MongoDB with the official `MongoDB.Driver` package", because the sample is about document data access, and the driver is the library the product API uses directly through `MongoClient` in `ProductService`.

### Consequences

* Good, because products are stored as documents. The `Product` class maps to them with BSON attributes.
* Good, because data survives restarts.
* Bad, because a MongoDB server must run before the product API is used. Without it, the data endpoints return HTTP 500 and the health route reports unhealthy.
* Bad, because the connection string is in a settings file and the API writes it to its log at start-up (see [R-02](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`MongoDB API/MongoAPI.csproj` references `MongoDB.Driver` version 2.24.0. `MongoDB API/Services/ProductService.cs` is the only code that creates a `MongoClient`. Entity Framework Core is not referenced in any project file.

## Pros and Cons of the Options

### SQL Server or SQLite with Entity Framework Core

* Good, because Entity Framework Core is named in the root README as a key component, and relational schemas are common in courses.
* Bad, because it needs a schema and migrations, which is more setup for a learner (inferred).

### In-memory list

* Good, because there is no server to run and the code is the simplest possible.
* Bad, because data is lost when the app stops, and no database is shown (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `MongoDB API/MongoAPI.csproj` and `MongoDB API/Services/ProductService.cs` (both first added 2025-08-05), `MongoDB API/README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. Risk: [R-02](../02-arc42/11-risks-and-technical-debt.md).
