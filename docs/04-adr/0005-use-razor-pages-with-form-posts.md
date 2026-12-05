---
status: accepted
date: 2025-06-01
decision-makers: project maintainers
---

# Use Razor Pages with form posts for CourseSelector

## Context and Problem Statement

CourseSelector shows a list of checkboxes and then the courses the student can take next. The app has one screen and one action, and it keeps no state between requests. The repository also has MVC samples, so the choice between Razor Pages and MVC is visible. Which ASP.NET Core UI model should CourseSelector use?

## Decision Drivers

* One screen with one action
* No saved state between requests
* Works without a JavaScript build step

## Considered Options

* Razor Pages with server-rendered form posts
* MVC controllers and views
* Single-page app with a JavaScript framework

## Decision Outcome

Chosen option: "Razor Pages with server-rendered form posts", because `IndexModel` loads the course list on GET and computes the eligible courses on POST from the posted codes, which fits one page with one action.

### Consequences

* Good, because one folder holds the page, its model and its view.
* Good, because no JavaScript build step is needed.
* Bad, because each selection needs a full form post.
* Bad, because selections are not saved. The student must select the courses again after a reload.

### Confirmation

`Project 1/CourseSelector/Pages/Index.cshtml.cs` has `OnGet` and `OnPost` only, and `Project 1/CourseSelector/Program.cs` calls `AddRazorPages` and `MapRazorPages`.

## Pros and Cons of the Options

### MVC controllers and views

* Good, because the `MVC/` samples already use it, so the ideas are the same as in the other samples.
* Bad, because one page with one action needs more files (controller, view and model) (inferred).

### Single-page app with a JavaScript framework

* Good, because the page updates without reloads.
* Bad, because it needs a second project or a build step, and an API (inferred). The app is small, and the page works without custom script (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Project 1/CourseSelector/Pages/Index.cshtml` and `Project 1/CourseSelector/Pages/Index.cshtml.cs` (both first added 2025-06-01). The original reasoning was not recorded; points marked (inferred) are reconstructed. The page has no saved state, so the planning features in the project readme need a new design (see the [RTM gaps](../05-rtm/README.md#gaps)).
