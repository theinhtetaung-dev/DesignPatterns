# Decorator Design Pattern

## What Is It?

Decorator adds behavior to an object by wrapping it with another object.

## When to Use

Use it when features must be added at runtime without making many subclasses.

| Pros | Cons |
| --- | --- |
| Features can be mixed at runtime. | Many wrappers can be hard to follow. |

## System Architecture

```mermaid
classDiagram
    IDataPlan <|.. DataPlan
    IDataPlan <|.. DataPlanDecorator
    DataPlanDecorator o-- IDataPlan : wraps
    DataPlanDecorator <|-- FaceBookPlan
    DataPlanDecorator <|-- TikTokPlan
    DataPlanDecorator <|-- AWaThonePlan
```

## Example Flow

The program starts with a basic data plan. It wraps the plan with Facebook, TikTok, and A Wa Thone options to change its name and cost.

## Functional Flow

```mermaid
flowchart LR
    A[Create basic DataPlan] --> B[Wrap with an option]
    B --> C{Add another option?}
    C -- Yes --> B
    C -- No --> D[Get final plan name]
    D --> E[Get final cost]
```
