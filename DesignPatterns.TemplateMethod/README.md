# Template Method Design Pattern

## What Is It?

Template Method defines the fixed order of a process. Subclasses change selected steps.

## When to Use

Use it when several workflows share the same steps but implement some steps differently.

| Pros | Cons |
| --- | --- |
| Reuses the common process order. | Subclasses are tied to the base class. |

## System Architecture

```mermaid
classDiagram
    TransferProcess <|-- LocalTransfer
    TransferProcess <|-- InternationalTransfer
```

## Example Flow

The program runs local and international transfers. Both use the same step order, while the international transfer adds a KYC check.

## Functional Flow

```mermaid
flowchart LR
    A[Execute transfer] --> B[Validate]
    B --> C[Calculate fee]
    C --> D[Send money]
    D --> E[Notify customer]
```
