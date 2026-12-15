# Proxy Design Pattern

## What Is It?

Proxy controls access to another object while using the same interface.

## When to Use

Use it for access checks, logging, caching, or lazy loading.

| Pros | Cons |
| --- | --- |
| Adds access control without changing the real service. | Adds another call layer. |

## System Architecture

```mermaid
classDiagram
    IBankAccount <|.. BankAccount
    IBankAccount <|.. BankAccountProxy
    BankAccountProxy --> BankAccount : controls access
    Program --> BankAccountProxy
```

## Example Flow

The program sends deposit and withdrawal requests through `BankAccountProxy`. The proxy checks the OTP before calling the real bank account.

## Functional Flow

```mermaid
flowchart TD
    A[Call proxy operation] --> B{OTP is valid?}
    B -- No --> C[Deny operation]
    B -- Yes --> D[Call real BankAccount]
    D --> E[Update balance]
```
