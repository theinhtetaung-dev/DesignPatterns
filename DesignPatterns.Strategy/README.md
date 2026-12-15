# Strategy Design Pattern

## What Is It?

Strategy puts different algorithms behind one interface so they can be changed at runtime.

## When to Use

Use it when one task has several ways to calculate or process a result.

| Pros | Cons |
| --- | --- |
| Removes large algorithm condition blocks. | The client must choose a strategy. |

## System Architecture

```mermaid
classDiagram
    TransferFeeCalculator --> ITransferFeeStrategy : uses
    ITransferFeeStrategy <|.. LocalTransferFee
    ITransferFeeStrategy <|.. InternationalTransferFee
```

## Example Flow

The calculator first uses the local fee strategy. The program then changes it to the international fee strategy and calculates again.

## Functional Flow

```mermaid
flowchart LR
    A[Create calculator] --> B[Set local strategy]
    B --> C[Calculate local fee]
    C --> D[Set international strategy]
    D --> E[Calculate international fee]
```
