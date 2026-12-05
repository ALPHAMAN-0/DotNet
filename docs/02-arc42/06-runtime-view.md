# 6. Runtime view

Four scenarios show how the main apps behave at run time. The participants use the names of the [C4 Level 3](../03-c4-model/03-component.md) components.

## Scenario 1: student checks eligible courses (CourseSelector)

The student opens the page, selects completed courses and posts the form. The page then lists the courses that the student can take next.

```mermaid
sequenceDiagram
    participant Student as "Student"
    participant Page as "Course Selection Page"
    participant Svc as "Course Service"
    Student->>Page: GET page
    Page->>Svc: GetAllCourses()
    Svc-->>Page: course list
    Page-->>Student: checkbox form grouped by category
    Student->>Page: POST selected completed course codes
    alt no course selected
        Page-->>Student: page with a hint and no list
    else one or more selected
        Page->>Svc: GetAvailableCourses(selected)
        Note over Svc: skip completed courses and keep those whose prerequisites are all completed
        Svc-->>Page: eligible courses sorted by category then code
        Page-->>Student: page with eligible courses and their prerequisites
    end
```

**Notable points:**

- No data is saved. Each post starts from the form values only.
- The eligible list puts the "Main Course" category first, then the other categories by name, and each category by course code.
- Each eligible course shows its prerequisites.

**Evidence:** `Project 1/CourseSelector/Pages/Index.cshtml.cs`, `Project 1/CourseSelector/Pages/Index.cshtml`, `Project 1/CourseSelector/Services/CourseService.cs`

## Scenario 2: create a product (Product API)

```mermaid
sequenceDiagram
    participant Client as "API Client"
    participant Ctrl as "Product Controller"
    participant Svc as "Product Service"
    participant DB as "MongoDB Server"
    Client->>Ctrl: POST api/product with JSON body
    Ctrl->>Svc: CreateAsync(product)
    Svc->>DB: InsertOneAsync
    DB-->>Svc: inserted
    Svc-->>Ctrl: product with generated id
    Ctrl-->>Client: 201 Created with location of the new product
```

**Notable points:** the request body is bound to the `Product` model, and model validation runs with the `[ApiController]` attribute. The model has no required or range rules (see [section 8](08-crosscutting-concepts.md#validation)). On error, the controller logs the error and returns HTTP 500 with a fixed message that tells the caller to check that MongoDB runs.

**Evidence:** `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Services/ProductService.cs`, `MongoDB API/Models/Product.cs`

## Scenario 3: read a product that does not exist (Product API)

```mermaid
sequenceDiagram
    participant Client as "API Client"
    participant Ctrl as "Product Controller"
    participant Svc as "Product Service"
    Client->>Ctrl: GET api/product/id
    Ctrl->>Svc: GetByIdAsync(id)
    Svc-->>Ctrl: null
    Ctrl-->>Client: 404 Not Found with message
```

**Evidence:** `MongoDB API/Controllers/ProductController.cs`

## Scenario 4: health check when the database is down (Product API)

```mermaid
sequenceDiagram
    participant Client as "Monitor or client"
    participant Health as "Health Controller"
    participant Svc as "Product Service"
    Client->>Health: GET api/health
    Health->>Svc: GetAllAsync()
    Svc-->>Health: exception
    Health-->>Client: 500 with status unhealthy and error text
```

**Notable points:** the health route returns the exception message in its body, which is a risk ([R-04](11-risks-and-technical-debt.md)). A separate `GET api/health/ping` returns "alive" without touching the database.

**Evidence:** `MongoDB API/Controllers/HealthController.cs`
