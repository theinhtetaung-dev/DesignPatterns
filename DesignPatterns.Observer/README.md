# Observer Design Pattern

## What Is It?

Observer notifies many subscribed objects when one object changes.

## When to Use

Use it for events, notifications, or UI updates.

| Pros | Cons |
| --- | --- |
| Subscribers can be added without changing the publisher. | Old subscriptions can cause memory problems. |

## System Architecture

```mermaid
classDiagram
    BankAccount o-- IAccountObserver : subscribers
    IAccountObserver <|.. SmsNotifier
    IAccountObserver <|.. EmailNotifier
```

## Example Flow

SMS and email observers subscribe to a bank account. A deposit or withdrawal sends the same update to both observers.

## Functional Flow

```mermaid
flowchart TD
    A[Subscribe SMS and email] --> B[Change account balance]
    B --> C{Withdrawal has enough balance?}
    C -- No --> D[Create failure message]
    C -- Yes --> E[Create balance message]
    D --> F[Notify every observer]
    E --> F
```
