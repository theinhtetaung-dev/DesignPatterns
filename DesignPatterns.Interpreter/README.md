# Interpreter Design Pattern

## What Is It?

Interpreter stores small language or rule parts as objects and evaluates them.

## When to Use

Use it for small and stable rules. Use a parser for a large language.

| Pros | Cons |
| --- | --- |
| Small rules are easy to combine. | A large grammar needs many classes. |

## System Architecture

```mermaid
classDiagram
    IExpression <|.. CustomerTypeExpression
    IExpression <|.. MinimumAmountExpression
    IExpression <|.. AndExpression
    AndExpression o-- IExpression : left and right
    IExpression --> TransactionContext : reads
```

## Example Flow

The program checks whether a transaction is from a VIP customer and has an amount of at least 100,000.

## Functional Flow

```mermaid
flowchart LR
    A[Create TransactionContext] --> B[Check customer type]
    A --> C[Check minimum amount]
    B --> D[AND both results]
    C --> D
    D --> E[Return fee waiver result]
```
