# 5. Building block view

The building blocks are the folders at the top level, and the parts inside the two apps that have real structure. The diagrams are in the [C4 model](../03-c4-model/README.md): [Level 2](../03-c4-model/02-container.md) for the blocks, and [Level 3](../03-c4-model/03-component.md) for the parts inside CourseSelector and the Product API.

## Level 1: the blocks

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| CourseSelector | Course eligibility logic and a Razor Pages UI | `Project 1/CourseSelector/` |
| Product API | Product CRUD API with a health route, backed by MongoDB | `MongoDB API/` |
| Starter Web Apps | Hello World app, two MVC apps (same template) and a minimal Web API with Swagger | `HelloWorldNew/HelloWorldApp/`, `MVC/Buisness/`, `MVC 01/Buisness/`, `Web API/EcommerceWebAPI/` |
| Console Exercises | Standalone console programs for C# concepts, and JetBrains Rider solutions | `C# /`, `RIder/` |
| Windows Forms folder | Placeholder only. It holds a `.gitignore` and no code | `Windows Froms(AIUB)/` |

Starter Web Apps and Console Exercises are not drawn in Level 3, because each app has one or two files and no internal structure to show. The Windows Forms folder is not drawn at all.

## Level 2: CourseSelector

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Course Selection Page | Checkbox form grouped by category. On POST, shows the eligible courses | `Project 1/CourseSelector/Pages/Index.cshtml`, `Project 1/CourseSelector/Pages/Index.cshtml.cs` |
| Course Service | Holds the catalogue (94 courses), loads prerequisites, and works out eligibility | `Project 1/CourseSelector/Services/CourseService.cs` |
| Course Model | Code, name, prerequisites, category and semester order of one course | `Project 1/CourseSelector/Models/Course.cs` |
| Prerequisite File | Tab-separated list of course codes and their prerequisites, read at start-up | `Project 1/CourseSelector/prereq.txt` |
| Subjects File | Tab-separated subject list. The code does not read it | `Project 1/CourseSelector/Subjects.txt` |

## Level 2: Product API

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Product Controller | Maps the product routes under `api/product` to service calls and HTTP results | `MongoDB API/Controllers/ProductController.cs` |
| Health Controller | Reports whether the API and the database respond, under `api/health` | `MongoDB API/Controllers/HealthController.cs` |
| Product Service | Runs MongoDB queries on the `Products` collection | `MongoDB API/Services/ProductService.cs` |
| Product Model | Product fields with BSON names | `MongoDB API/Models/Product.cs` |
| MongoDB Settings | Typed settings: connection string, database name and collection name | `MongoDB API/Models/MongoDbSettings.cs` |
| Startup code | Wires services, CORS, Swagger and the request pipeline | `MongoDB API/Program.cs` |

## Important interfaces

- **Product API routes.** The routes are listed in [`MongoDB API/README.md`](../../MongoDB%20API/README.md). The controllers are the source of truth. `GET` by id returns 404 for an unknown id, and `POST` returns 201 with the new product. Update and delete return 204.
- **CourseSelector form.** The checkboxes post the field `SelectedCourses`, a list of course codes.
- **Prerequisite file format.** The first line is a header. Each data row has three tab-separated columns: the course code, the course name, and the prerequisite codes separated by commas. `Nil` or `-` means no prerequisites. The code reads only the first and third columns.

**Evidence:** `Project 1/CourseSelector/Services/CourseService.cs`, `Project 1/CourseSelector/Pages/Index.cshtml.cs`, `MongoDB API/Controllers/ProductController.cs`, `MongoDB API/Controllers/HealthController.cs`, `MongoDB API/Services/ProductService.cs`, `Project 1/CourseSelector/prereq.txt`, `Project 1/CourseSelector/Subjects.txt`
