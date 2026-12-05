# ADR-0003: Use MongoDB with the official .NET driver for the product API

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The `MongoDB API/` sample is a REST API for products. Products have a name, description, price, category and stock flag. The sample is meant to show NoSQL and CRUD with a driver (see the `MongoDB API/README.md` and the root README table). The repository has no other data store.

## Decision
We store products in MongoDB. The API uses the official `MongoDB.Driver` package (version 2.24.0) through a `MongoClient` inside `ProductService`.

## Alternatives Considered
### Alternative 1: SQL Server or SQLite with Entity Framework Core
- **Pros**: Entity Framework Core is named in the root README as a key component. Relational schemas are common in courses.
- **Cons**: Needs a schema and migrations. More setup for a learner.
- **Why not**: The repository chose a document database for this sample (inferred). Entity Framework Core is not used anywhere in the code.

### Alternative 2: In-memory list
- **Pros**: No server to run. Simplest possible code.
- **Cons**: Data is lost when the app stops. Does not show a database.
- **Why not**: The sample is about data access (inferred).

## Consequences
### Positive
- Products are stored as documents. The `Product` class maps to them with BSON attributes.
- Data survives restarts.

### Negative
- A MongoDB server must run before the API starts. Otherwise the endpoints return HTTP 500.
- The connection string is in a settings file.

### Risks
- The API logs the connection string, which could expose credentials (see [risk R-02](../architecture/11-risks-and-technical-debt.md)).
