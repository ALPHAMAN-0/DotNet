# ADR-0005: Use Razor Pages with form posts for CourseSelector

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
CourseSelector shows a list of checkboxes and then shows the courses the student can take. The app has one screen and one action. It keeps no state between requests. The repository also has MVC samples, so the choice between Razor Pages and MVC is a visible one.

## Decision
We use Razor Pages. `IndexModel` loads the course list on GET and computes eligible courses on POST from the posted codes. The page is rendered on the server.

## Alternatives Considered
### Alternative 1: MVC controllers and views
- **Pros**: The repository's `MVC/` samples already use it. Same ideas as the other samples.
- **Cons**: More files for one page (controller, view, model).
- **Why not**: One page with one action fits Razor Pages better (inferred).

### Alternative 2: Single-page app with a JavaScript framework
- **Pros**: Updates without page reloads.
- **Cons**: Needs a second project or a build step and an API.
- **Why not**: The app is small and the page works without script (inferred).

## Consequences
### Positive
- One folder holds the page, its model and its view.
- No JavaScript build step is needed.

### Negative
- Each selection needs a full form post.
- Selections are not saved. The student must select the courses again after a reload.

### Risks
- The page has no saved state, so the planning features in the README cannot work without a new design (see the RTM gaps).
