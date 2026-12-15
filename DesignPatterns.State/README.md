# State Design Pattern

## What Is It?

State changes an object's behavior when its current state changes.

## When to Use

Use it when behavior depends on a lifecycle state and large condition blocks are growing.

| Pros | Cons |
| --- | --- |
| Keeps each state's behavior in one class. | A small flow may not need many state classes. |

## System Architecture

```mermaid
classDiagram
    MoneyTransfer --> ITransferState : current state
    ITransferState <|.. PendingState
    ITransferState <|.. ProcessingState
    ITransferState <|.. CompletedState
    PendingState ..> ProcessingState : changes to
    ProcessingState ..> CompletedState : changes to
```

## Example Flow

The program calls `Process()` three times. The transfer moves from pending to processing to completed.

## Functional Flow

```mermaid
flowchart LR
    A[Pending] -->|Process| B[Processing]
    B -->|Process| C[Completed]
    C -->|Process| C
```
