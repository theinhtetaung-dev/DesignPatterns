<div align="center">

# Design Patterns in C#

Simple, practical examples of common design patterns.

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
![C#](https://img.shields.io/badge/C%23-Console_Apps-239120?logo=csharp)
![Patterns](https://img.shields.io/badge/Patterns-23-0A7EA4)

[Explore Patterns](#pattern-list) · [Build](#quick-start) · [Run an Example](#run-an-example)

</div>

---

## About

This repository has 23 design pattern examples written in C#.

Each pattern is a separate .NET console project. Each project has:

- A small working example
- A simple explanation
- A system architecture diagram
- A functional flowchart

## Pattern List

### 🏗️ Creational

Patterns that help create objects.

| Pattern | Simple Idea |
| --- | --- |
| [Abstract Factory](DesignPatterns.AbstractFactory/README.md) | Create related objects as one family. |
| [Builder](DesignPatterns.Builder/README.md) | Build an object step by step. |
| [Factory](DesignPatterns.Factory/README.md) | Create an object from an input type. |
| [Prototype](DesignPatterns.Prototype/README.md) | Create an object by copying another object. |
| [Singleton](DesignPatterns.Singleton/README.md) | Use one shared instance. |

### 🧩 Structural

Patterns that help connect classes and objects.

| Pattern | Simple Idea |
| --- | --- |
| [Adapter](DesignPatterns.Adapter/README.md) | Make two different interfaces work together. |
| [Bridge](DesignPatterns.Bridge/README.md) | Separate an abstraction from its implementation. |
| [Composite](DesignPatterns.Composite/README.md) | Use single objects and groups in the same way. |
| [Decorator](DesignPatterns.Decorator/README.md) | Add behavior by wrapping an object. |
| [Facade](DesignPatterns.Facade/README.md) | Give a simple entry point to many services. |
| [Flyweight](DesignPatterns.Flyweight/README.md) | Share repeated data to save memory. |
| [Proxy](DesignPatterns.Proxy/README.md) | Control access to another object. |

### 🔄 Behavioral

Patterns that help objects communicate and share work.

| Pattern | Simple Idea |
| --- | --- |
| [Chain of Responsibility](DesignPatterns.ChainOfResponsibility/README.md) | Pass a request through many handlers. |
| [Command](DesignPatterns.Command/README.md) | Store a request inside an object. |
| [Interpreter](DesignPatterns.Interpreter/README.md) | Read and run simple rules. |
| [Iterator](DesignPatterns.Iterator/README.md) | Read a collection in a clear order. |
| [Mediator](DesignPatterns.Mediator/README.md) | Let objects talk through one central object. |
| [Memento](DesignPatterns.Memento/README.md) | Save and restore an object's state. |
| [Observer](DesignPatterns.Observer/README.md) | Notify subscribers when an object changes. |
| [State](DesignPatterns.State/README.md) | Change behavior when state changes. |
| [Strategy](DesignPatterns.Strategy/README.md) | Change an algorithm at runtime. |
| [Template Method](DesignPatterns.TemplateMethod/README.md) | Keep a fixed process with changeable steps. |
| [Visitor](DesignPatterns.Visitor/README.md) | Add operations without changing object classes. |

## Quick Start

### Requirements

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

### Build

```bash
git clone https://github.com/theinhtetaung-dev/DesignPatterns.git
cd DesignPatterns
dotnet build DesignPatterns.slnx
```

## Run an Example

Choose a project and run it:

```bash
dotnet run --project DesignPatterns.Strategy
```

Replace `DesignPatterns.Strategy` with another project name.

---

<div align="center">

Made for learning one pattern at a time.

</div>
