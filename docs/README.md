# DotNet repository: documentation

The DotNet repository is a collection of small, independent .NET 9 learning projects written in C#. It holds console exercises, ASP.NET Core starter and MVC samples, a product REST API backed by MongoDB, and one course planning web app (CourseSelector). Each project has its own project file and runs on its own.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 section 1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 section 7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside this folder. The docs above do not replace them.

- [Repository README](../README.md): the root overview and the list of folders.
- [ARCHITECTURE.md](../ARCHITECTURE.md): a directory map kept at the repository root, which this folder does not replace.
- [CourseSelector readme](../Project%201/readme.md): the project's own description of CourseSelector. Some of its features are not in the code (see the [RTM gaps](05-rtm/README.md#gaps)).
- [CourseSelector project page](../Project%201/docs/index.html): a static HTML page for the project. The apps do not serve it.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `6e0f1bb` | Whole repository. Moved from the 2026-12-05 layout (`docs/architecture/`, `docs/adr/`, `docs/requirements/`) into the five pillars, with the facts re-checked against the code |
