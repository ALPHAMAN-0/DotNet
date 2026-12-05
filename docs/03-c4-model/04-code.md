# C4 Level 4: Code, core domain classes

This page shows the two classes that hold the data of the samples. It is for developers. Only the fields that the code declares are shown. The two classes belong to different containers and have no relation to each other.

```mermaid
classDiagram
    class Product {
        +string Id
        +string Name
        +string Description
        +decimal Price
        +string Category
        +bool InStock
        +DateTime CreatedAt
        +DateTime UpdatedAt
    }
    class Course {
        +string CourseCode
        +string CourseName
        +List~string~ Prerequisites
        +int SemesterOrder
        +string Category
    }
```

## Product (Product API)

`Product` is stored in the `Products` collection. `Id` maps to a MongoDB ObjectId. The other fields map to the names `name`, `description`, `price`, `category`, `inStock`, `createdAt` and `updatedAt`. `InStock` defaults to true, and both dates default to the current UTC time. The service sets `UpdatedAt` on each update.

## Course (CourseSelector)

`Course` holds one course. `Prerequisites` lists course codes and is filled from `prereq.txt`. `Category` defaults to `Main Course`. `SemesterOrder` is set in the constructor but no code reads it (see [R-07](../02-arc42/11-risks-and-technical-debt.md)).

**Evidence:** `MongoDB API/Models/Product.cs`, `Project 1/CourseSelector/Models/Course.cs`, `Project 1/CourseSelector/Services/CourseService.cs`
