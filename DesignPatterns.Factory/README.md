# Factory Design Pattern

## What Is It?

Factory creates the correct object from an input value. The client uses a common interface.

## When to Use

Use it when object creation depends on a type, option, or configuration.

| Pros | Cons |
| --- | --- |
| Keeps creation logic in one place. | A new type may require changing the factory. |

## System Architecture

```mermaid
classDiagram
    DiscountFactory ..> IDiscount : creates
    IDiscount <|.. RegularDiscount
    IDiscount <|.. PremiumDiscount
    IDiscount <|.. VIPDiscount
    DiscountFactory --> CustomerType
```

## Example Flow

The user enters an amount and customer type. The factory returns the matching discount object and the program calculates the final amount.

## Functional Flow

```mermaid
flowchart TD
    A[Enter amount] --> B[Choose customer type]
    B --> C[DiscountFactory.GetDiscount]
    C --> D{Customer type}
    D -- Regular --> E[RegularDiscount]
    D -- Premium --> F[PremiumDiscount]
    D -- VIP --> G[VIPDiscount]
    E --> H[Calculate final amount]
    F --> H
    G --> H
```
