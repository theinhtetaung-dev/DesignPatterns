# Composite Design Pattern

## What Is It?

Composite puts single objects and groups into a tree. The client can use both in the same way.

## When to Use

Use it for tree data such as folders, menus, or account portfolios.

| Pros | Cons |
| --- | --- |
| Makes tree operations simple. | Some operations may not fit every object. |

## System Architecture

```mermaid
classDiagram
    IBankAccount <|.. SavingAccount
    IBankAccount <|.. CheckingAccount
    IBankAccount <|-- IAccountPortfolio
    IAccountPortfolio <|.. AccountPortfolio
    AccountPortfolio o-- IBankAccount : children
```

## Example Flow

The program puts saving and checking accounts into portfolios. A main portfolio contains the other portfolios and returns their total balance.

## Functional Flow

```mermaid
flowchart TD
    A[Create leaf accounts] --> B[Update leaf balances]
    B --> C[Add accounts to portfolios]
    C --> D[Add portfolios to main portfolio]
    D --> E[Call main GetBalance]
    E --> F[Get each child balance]
    F --> G[Return total balance]
```
