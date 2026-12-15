# Builder Design Pattern

## What Is It?

Builder creates an object step by step. It avoids a constructor with many parameters.

## When to Use

Use it when an object has many optional values or needs a clear build process.

| Pros | Cons |
| --- | --- |
| Makes object creation easy to read. | Needs a separate builder class. |

## System Architecture

```mermaid
classDiagram
    class TransactionBuilder { +Build() Transaction }
    class Transaction { +Execute() }
    TransactionBuilder --> Transaction : builds
```

## Example Flow

The program builds one MMK transfer with default values and one USD transfer with a custom fee. It then executes both transactions.

## Functional Flow

```mermaid
flowchart LR
    A[Create TransactionBuilder] --> B[Set required values]
    B --> C[Set optional values]
    C --> D[Call Build]
    D --> E[Return Transaction]
    E --> F[Execute transaction]
```
