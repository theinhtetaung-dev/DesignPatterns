# Command Design Pattern

## What Is It?

Command puts a request inside an object. The request can be run, stored, or undone later.

## When to Use

Use it for undo, task queues, history, or audit logs.

| Pros | Cons |
| --- | --- |
| Separates the caller from the object that does the work. | Each action usually needs a command class. |

## System Architecture

```mermaid
classDiagram
    ICommand <|.. DepositCommand
    ICommand <|.. WithdrawCommand
    TransactionTerminal --> ICommand : runs and stores
    DepositCommand --> BankAccount
    WithdrawCommand --> BankAccount
```

## Example Flow

The terminal deposits money, withdraws money, and then undoes the last withdrawal.

## Functional Flow

```mermaid
flowchart LR
    A[Create command] --> B[Terminal executes command]
    B --> C[Command updates BankAccount]
    C --> D[Terminal stores command]
    D --> E[Undo last command]
    E --> F[Command reverses the update]
```
