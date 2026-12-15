# Bridge Design Pattern

## What Is It?

Bridge separates a main abstraction from the object that does the work. Both sides can change separately.

## When to Use

Use it when two parts, such as alert type and delivery channel, can have many combinations.

| Pros | Cons |
| --- | --- |
| Both sides can grow separately. | Adds another abstraction. |

## System Architecture

```mermaid
classDiagram
    Notification <|-- TransactionAlert
    Notification <|-- SecurityAlert
    Notification --> IMessageSender
    IMessageSender <|.. SmsSender
    IMessageSender <|.. EmailSender
```

## Example Flow

The program sends a transaction alert by SMS and a security alert by email.

## Functional Flow

```mermaid
flowchart LR
    A[Create alert] --> B[Give it a message sender]
    B --> C[Call alert Send]
    C --> D[Add the alert title]
    D --> E[Sender sends the message]
```
