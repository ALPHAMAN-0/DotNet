# C4 model

The C4 model shows a software architecture as maps at different zoom levels, from the whole system down to its code. Each level answers a different question for a different reader. The pages in this folder are the single source for the diagrams: [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Diagram | Page | Shows | Audience |
|-------|---------|------|-------|----------|
| 1 | System Context | [01-system-context.md](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | Container | [02-container.md](02-container.md) | The runnable or data-storing parts and how they talk | Technical people |
| 3 | Component | [03-component.md](03-component.md) | The main parts inside one container | Developers |
| 4 | Code | [04-code.md](04-code.md) | The classes of the core domain model | Developers, where it helps |
| + | Deployment | [05-deployment.md](05-deployment.md) | Where the containers run | Developers, operators |

A container in C4 is anything that runs or stores data separately. Here that means a web app, a console program, a database or a file. It is not the same as a Docker container.

This repository is a collection of independent exercises and samples, so the Level 1 box is the set of samples as a whole. Each runnable group is one container.

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. Each diagram has at most about 15 to 20 elements.
5. The same name is used in every level, in arc42, in the ADRs and in the RTM. The names are listed in the [container page](02-container.md).
6. Only what exists in the code, its configuration or its documentation is drawn. The Windows Forms folder has no code, so it is not drawn.
