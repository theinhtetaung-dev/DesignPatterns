# Flyweight Design Pattern

## What Is It?

Flyweight saves memory by sharing data that many objects use.

## When to Use

Use it when the program creates many similar objects with repeated, fixed data.

| Pros | Cons |
| --- | --- |
| Reduces repeated memory use. | Shared and unique data must stay separate. |

## System Architecture

```mermaid
classDiagram
    Program --> CurrencyFormatterFactory
    CurrencyFormatterFactory o-- CurrencyFormatter : caches
```

## Example Flow

Three amounts use MMK and USD formatters. The second MMK request reuses the formatter already in the cache.

## Functional Flow

```mermaid
flowchart TD
    A[Request currency formatter] --> B{In cache?}
    B -- Yes --> C[Return shared formatter]
    B -- No --> D[Create and cache formatter]
    D --> C
    C --> E[Print amount and branch]
```
