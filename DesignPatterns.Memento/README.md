# Memento Design Pattern

## What Is It?

Memento saves an object's state so the state can be restored later.

## When to Use

Use it for undo, drafts, checkpoints, or rollback.

| Pros | Cons |
| --- | --- |
| Restores state without exposing internal fields. | Many saved states can use more memory. |

## System Architecture

```mermaid
classDiagram
    TransferDraft ..> TransferMemento : creates and restores
    DraftHistory o-- TransferMemento : stores
    Program --> TransferDraft
    Program --> DraftHistory
```

## Example Flow

The program saves a correct transfer draft, makes a wrong change, and restores the saved values.

## Functional Flow

```mermaid
flowchart LR
    A[Set draft values] --> B[Create memento]
    B --> C[Save in history]
    C --> D[Change draft by mistake]
    D --> E[Undo from history]
    E --> F[Restore draft]
```
