# 6. Runtime view

Four scenarios show how the main apps behave at run time.

## Scenario 1: student checks eligible courses (CourseSelector)

```mermaid
sequenceDiagram
    participant Student as "Student browser"
    participant Page as "IndexModel"
    participant Svc as "CourseService"
    Student->>Page: GET page
    Page->>Svc: GetAllCourses()
    Svc-->>Page: course list
    Page-->>Student: checkbox form grouped by category
    Student->>Page: POST selected completed course codes
    Page->>Svc: GetAvailableCourses(selected)
    Note over Svc: skip completed courses and keep those whose prerequisites are all completed
    Svc-->>Page: eligible courses sorted by category then code
    Page-->>Student: page with eligible courses
```

Source: `Project 1/CourseSelector/Pages/Index.cshtml.cs`, `Project 1/CourseSelector/Services/CourseService.cs`. No data is saved. Each post starts from the form values only.

## Scenario 2: create a product (MongoDB API)

```mermaid
sequenceDiagram
    participant Client as "API client"
    participant Ctrl as "ProductController"
    participant Svc as "ProductService"
    participant DB as "MongoDB Products collection"
    Client->>Ctrl: POST api/product with JSON body
    Ctrl->>Svc: CreateAsync(product)
    Svc->>DB: InsertOneAsync
    DB-->>Svc: inserted
    Svc-->>Ctrl: product with generated id
    Ctrl-->>Client: 201 Created with location of the new product
```

Source: `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Services/ProductService.cs`.

## Scenario 3: read a product that does not exist (MongoDB API)

```mermaid
sequenceDiagram
    participant Client as "API client"
    participant Ctrl as "ProductController"
    participant Svc as "ProductService"
    Client->>Ctrl: GET api/product/id
    Ctrl->>Svc: GetByIdAsync(id)
    Svc-->>Ctrl: null
    Ctrl-->>Client: 404 Not Found with message
```

## Scenario 4: health check when the database is down (MongoDB API)

```mermaid
sequenceDiagram
    participant Client as "Monitor or client"
    participant Health as "HealthController"
    participant Svc as "ProductService"
    Client->>Health: GET api/health
    Health->>Svc: GetAllAsync()
    Svc-->>Health: exception
    Health-->>Client: 500 with status unhealthy and error text
```

Source: `MongoDB API/Controllers/HealthController.cs`. A separate GET route under the health path (ping) returns "alive" without touching the database.

Note: the API and health routes use the controller-name route pattern. The base paths are api/product and api/health.
