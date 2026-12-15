# Visitor Design Pattern

## What Is It?

Visitor adds an operation to existing object types without putting that operation inside them.

## When to Use

Use it when object types rarely change but new operations are added often.

| Pros | Cons |
| --- | --- |
| Adds new operations without changing account classes. | A new account type changes every visitor. |

## System Architecture

```mermaid
classDiagram
    IAccount <|.. SavingAccount
    IAccount <|.. BusinessAccount
    IAccountVisitor <|.. MonthlyFeeVisitor
    SavingAccount --> IAccountVisitor : Accept
    BusinessAccount --> IAccountVisitor : Accept
```

## Example Flow

Saving and business accounts accept the same monthly fee visitor. The visitor runs a different fee calculation for each account type.

## Functional Flow

```mermaid
flowchart TD
    A[Loop through accounts] --> B[Account accepts visitor]
    B --> C{Account type}
    C -- Saving --> D[Visit SavingAccount]
    C -- Business --> E[Visit BusinessAccount]
    D --> F[Calculate and print fee]
    E --> F
```
