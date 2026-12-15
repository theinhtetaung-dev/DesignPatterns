# Adapter Design Pattern

## What Is It?

Adapter changes one interface into another interface that the client can use.

## When to Use

Use it when an old or third-party class does not match your application interface.

| Pros | Cons |
| --- | --- |
| Reuses an incompatible class without changing it. | Adds one more class. |

## System Architecture

```mermaid
classDiagram
    class IPayment { +Pay(phoneNo, amount) }
    class SystemPayment
    class PaymemtAdapter
    class ThirdPartyPayment { +Pay(phoneNo, amount, currency, note) }
    IPayment <|.. SystemPayment
    IPayment <|.. PaymemtAdapter
    PaymemtAdapter --> ThirdPartyPayment : wraps
```

## Example Flow

The client can use `SystemPayment` directly. It can also use `ThirdPartyPayment` through `PaymemtAdapter` with the same `IPayment` interface.

## Functional Flow

```mermaid
flowchart LR
    A[Client calls IPayment.Pay] --> B[PaymemtAdapter]
    B --> C[Convert decimal amount to float]
    C --> D[Add MMK and Payment values]
    D --> E[Call ThirdPartyPayment.Pay]
```
