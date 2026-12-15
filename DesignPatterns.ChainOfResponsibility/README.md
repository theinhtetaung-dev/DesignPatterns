# Chain of Responsibility Design Pattern

## What Is It?

Chain of Responsibility sends a request through a list of handlers until one handles it.

## When to Use

Use it for approval, validation, middleware, or support levels.

| Pros | Cons |
| --- | --- |
| The sender does not need to know the final handler. | A request may reach the end without being handled. |

## System Architecture

```mermaid
classDiagram
    Approver <|-- TellerApprover
    Approver <|-- ManagerApprover
    Approver <|-- DirectorApprover
    TellerApprover --> ManagerApprover : next
    ManagerApprover --> DirectorApprover : next
```

## Example Flow

The program sends three withdrawal amounts through teller, manager, and director approval levels.

## Functional Flow

```mermaid
flowchart TD
    A[Send amount to Teller] --> B{Within teller limit?}
    B -- Yes --> C[Teller approves]
    B -- No --> D{Within manager limit?}
    D -- Yes --> E[Manager approves]
    D -- No --> F{Within director limit?}
    F -- Yes --> G[Director approves]
    F -- No --> H[Board approval required]
```
