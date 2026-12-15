# Mediator Design Pattern

## What Is It?

Mediator lets objects talk through one central object instead of talking directly.

## When to Use

Use it when many objects have complex connections with each other.

| Pros | Cons |
| --- | --- |
| Reduces direct links between objects. | The mediator can become too large. |

## System Architecture

```mermaid
classDiagram
    ITransferMediator <|.. TransferMediator
    TransferMediator o-- Account : registered accounts
    Account --> ITransferMediator : sends through
```

## Example Flow

The sender account asks `TransferMediator` to send money. The mediator finds the receiver and notifies it.

## Functional Flow

```mermaid
flowchart TD
    A[Register accounts] --> B[Sender requests transfer]
    B --> C[Mediator searches for receiver]
    C --> D{Receiver found?}
    D -- Yes --> E[Receiver gets transfer notice]
    D -- No --> F[Show not found message]
```
