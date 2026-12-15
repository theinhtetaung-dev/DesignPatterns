# Singleton Design Pattern

## What Is It?

Singleton keeps one instance of a class and gives the program one shared access point.

## When to Use

Use it when exactly one shared object is needed, such as a configuration manager.

| Pros | Cons |
| --- | --- |
| Gives controlled access to one shared instance. | Global state can make testing harder. |

## System Architecture

```mermaid
classDiagram
    class ConfigSetting
    class ConfigSettingV2
    Program --> ConfigSetting
    Program --> ConfigSettingV2
```

## Example Flow

The program requests each configuration twice. Both variables receive the same instance and share the same connection string.

## Functional Flow

```mermaid
flowchart TD
    A[Call GetInstance] --> B{Instance exists?}
    B -- No --> C[Create instance]
    B -- Yes --> D[Return existing instance]
    C --> D
    D --> E[Use shared settings]
```
