# Abstract Factory Design Pattern

## What Is It?

Abstract Factory creates a group of related objects without naming their exact classes.

## When to Use

Use it when objects must belong to the same family, such as mobile or web screens.

| Pros | Cons |
| --- | --- |
| Keeps related objects together. | Adding a new object type changes every factory. |

## System Architecture

```mermaid
classDiagram
    class IBankingUiFactory
    class MobileBankingFactory
    class WebBankingFactory
    class ILoginView
    class ITransferView
    class BankingApplication
    IBankingUiFactory <|.. MobileBankingFactory
    IBankingUiFactory <|.. WebBankingFactory
    MobileBankingFactory ..> ILoginView : creates mobile view
    MobileBankingFactory ..> ITransferView : creates mobile view
    WebBankingFactory ..> ILoginView : creates web view
    WebBankingFactory ..> ITransferView : creates web view
    BankingApplication --> IBankingUiFactory
```

## Example Flow

The program creates one mobile application and one web application. Each factory gives the application a matching login view and transfer view.

## Functional Flow

```mermaid
flowchart LR
    A[Choose mobile or web factory] --> B[Create BankingApplication]
    B --> C[Create matching login view]
    B --> D[Create matching transfer view]
    C --> E[Render views]
    D --> E
```
