# Facade Design Pattern

## What Is It?

Facade gives one simple entry point to a group of services.

## When to Use

Use it when the client should not manage many subsystem calls itself.

| Pros | Cons |
| --- | --- |
| Makes complex work easy to call. | The facade can become too large. |

## System Architecture

```mermaid
classDiagram
    Program --> OrderFacade
    OrderFacade --> InventoryService
    OrderFacade --> PaymentService
    OrderFacade --> DeliveryService
```

## Example Flow

The program calls `PlaceOrder()` once. `OrderFacade` checks inventory, updates stock, takes payment, and starts delivery.

## Functional Flow

```mermaid
flowchart TD
    A[Place order] --> B[Check inventory]
    B --> C[Update inventory]
    C --> D[Process payment]
    D --> E{Payment successful?}
    E -- No --> F[Stop and roll back]
    E -- Yes --> G[Deliver product]
    G --> H[Complete transaction]
```
