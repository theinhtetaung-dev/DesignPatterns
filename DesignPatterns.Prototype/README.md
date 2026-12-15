# Prototype Design Pattern

## What Is It?

Prototype creates a new object by copying an existing object.

## When to Use

Use it when setup is costly or many objects start with the same values.

| Pros | Cons |
| --- | --- |
| Avoids repeated setup. | Copying nested data needs care. |

## System Architecture

```mermaid
classDiagram
    class TransferTemplate { +Clone() TransferTemplate }
    TransferTemplate ..> TransferTemplate : creates copy
    Program --> TransferTemplate
```

## Example Flow

The program clones a salary template. It changes the copy's name and tags without changing the original tags.

## Functional Flow

```mermaid
flowchart LR
    A[Create salary template] --> B[Call Clone]
    B --> C[Copy values and tags list]
    C --> D[Change the copy]
    D --> E[Print original and copy]
```
