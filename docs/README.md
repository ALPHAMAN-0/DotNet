# DotNet repository docs

This folder holds the architecture and requirements documentation for the DotNet repository. The repository is a collection of .NET learning projects: C# console exercises, ASP.NET Core sample web apps, a MongoDB-backed product API, and one small course planning web app (`Project 1/`).

Last reviewed: 2026-12-05. Documentation was reconstructed from the code. See the backfill notes in each ADR.

## What is in this folder

| Folder or file | Holds |
|----------------|-------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, sections 1 to 12, one file per section |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs), with the index table and a blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirement, design, code, tests, status |

## Docs as code

- Docs live in this repository next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to code that changes architecture, requirements or behaviour updates the matching docs in the same pull request as the code.
- A new architectural decision gets a new ADR. An accepted ADR is never rewritten. To change a decision, write a new ADR that supersedes the old one and update the old ADR's status.
- Every new requirement gets a row in the RTM, with its design, implementation, verification and status.
- Relative links only between docs files. Repo paths in backticks must exist.
