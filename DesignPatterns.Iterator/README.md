# Iterator Design Pattern

## What Is It?

Iterator reads items from a collection without showing how the collection stores them.

## When to Use

Use it when a collection needs a clear or custom reading order.

| Pros | Cons |
| --- | --- |
| Hides collection details. | A simple list may not need it. |

## System Architecture

```mermaid
classDiagram
    IEnumerable~Transaction~ <|.. TransactionHistory
    TransactionHistory o-- Transaction
    Program --> TransactionHistory : foreach
```

## Example Flow

The program adds two transactions. A `foreach` loop reads them from newest to oldest.

## Functional Flow

```mermaid
flowchart LR
    A[Add transactions] --> B[Start foreach]
    B --> C[Get iterator]
    C --> D[Read last item first]
    D --> E{More items?}
    E -- Yes --> D
    E -- No --> F[End]
```
