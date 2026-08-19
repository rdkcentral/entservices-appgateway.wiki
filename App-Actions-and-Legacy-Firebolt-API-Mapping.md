
# App Actions Developer Guide

## Overview

App Actions provides a modern intent-based interface between applications and the platform.

From an application perspective, there are two primary use cases:

1. Receiving intents or deep links from the platform
2. Triggering new actions or requests to the platform

For teams familiar with legacy Firebolt APIs, App Actions is largely an evolution of existing Discovery-based workflows.

---

# Legacy Firebolt API Mapping

| App Use Case | Legacy Firebolt API | App Actions API | Mapping |
|-------------|-------------------|----------------|---------|
| Receive startup intent | `parameters.initialization` | `Actions.intent` | Similar |
| Receive runtime intent notification | `discovery.onNavigateTo` | `Actions.onIntent` | 1:1 |
| Trigger platform action | `discovery.launch` | `Actions.start` | 1:1 |

---

# Conceptual Model

```mermaid
flowchart LR

    Platform["Platform"]
    App["Application"]

    Platform -->|"Intent / Deep Link"| App
    App -->|"Action Request"| Platform
```

---

# Receiving Initial Intents

## Legacy Firebolt

### API

```text
parameters.initialization
```

### Documentation

- [Parameters.initialization](https://rdkcentral.github.io/firebolt/apis/latest/core/Parameters/#initialization)

### Purpose

Returns initialization data during application startup.

Example response:

```json
{
  "lmt": 0,
  "us_privacy": "1-Y-",
  "discovery": {
    "navigateTo": {
      "action": "entity",
      "data": {
        "entityId": "abc"
      }
    }
  }
}
```

The startup intent is embedded within:

```text
discovery.navigateTo
```

---

## App Actions

### API

```text
Actions.intent
```

### Purpose

Returns the startup intent associated with the current application launch.

Unlike `parameters.initialization`, this API is focused solely on intent handling.

---

## Key Difference

### Legacy Initialization Payload

```mermaid
flowchart LR

    Init["parameters.initialization"]

    Init --> Intent["Intent"]
    Init --> Privacy["Privacy Data"]
    Init --> Ad["Advertising Data"]
```

### App Actions Intent Payload

```mermaid
flowchart LR

    Intent["Actions.intent"]

    Intent --> Action["Intent Only"]
```

### Comparison

| Feature | parameters.initialization | Actions.intent |
|----------|--------------------------|----------------|
| Startup intent | ✅ | ✅ |
| Privacy information | ✅ | ❌ |
| Advertising information | ✅ | ❌ |
| Intent focused | ❌ | ✅ |

---

# Startup Intent Flow

```mermaid
sequenceDiagram

    participant Platform
    participant App

    Platform->>App: Launch Application

    App->>App: Actions.intent()

    App->>App: Parse Intent

    App->>App: Route User
```

---

# Receiving Runtime Intents

## Legacy Firebolt

### API

```text
discovery.onNavigateTo
```

### Documentation

- [Discovery.onNavigateTo](https://rdkcentral.github.io/firebolt/apis/latest/core/Discovery/#navigateto)

### Purpose

Delivers navigation requests to an application that is already running.

Common scenarios:

- Voice navigation
- Deep linking
- Resume playback
- Content navigation

---

## App Actions

### API

```text
Actions.onIntent
```

### Purpose

Receives intent notifications while the application is already running.

---

## API Mapping

```mermaid
flowchart LR

    Legacy["discovery.onNavigateTo"]
    New["Actions.onIntent"]

    Legacy -->|"1:1 Mapping"| New
```

---

## Runtime Intent Flow

```mermaid
sequenceDiagram

    participant Platform
    participant App

    Platform->>App: Intent Event

    App->>App: Actions.onIntent()

    App->>App: Evaluate Intent

    App->>App: Navigate
```

---

# Triggering Platform Actions

Applications can also initiate actions towards the platform.

Examples:

- Launch another application
- Open a destination
- Trigger a platform workflow
- Request navigation

---

## Legacy Firebolt

### API

```text
discovery.launch
```

### Documentation

- [Discovery.launch](https://rdkcentral.github.io/firebolt/apis/latest/core/Discovery/#launch)

---

## App Actions

### API

```text
Actions.start
```

---

## API Mapping

```mermaid
flowchart LR

    Legacy["discovery.launch"]
    New["Actions.start"]

    Legacy -->|"1:1 Mapping"| New
```

---

## Platform Action Flow

```mermaid
sequenceDiagram

    participant App
    participant Platform

    App->>Platform: Actions.start(intent)

    Platform-->>App: Result
```

---

# End-to-End Mapping

```mermaid
flowchart TB

    subgraph Legacy Firebolt
        A["parameters.initialization"]
        B["discovery.onNavigateTo"]
        C["discovery.launch"]
    end

    subgraph App Actions
        D["Actions.intent"]
        E["Actions.onIntent"]
        F["Actions.start"]
    end

    A -->|"Startup Intent"| D
    B -->|"Runtime Intent"| E
    C -->|"Platform Request"| F
```

---

# Recommended Application Architecture

A common pattern is to route all intents through a shared handler.

```mermaid
flowchart TB

    Startup["Actions.intent"]
    Runtime["Actions.onIntent"]

    Startup --> Handler["Common Intent Handler"]
    Runtime --> Handler

    Handler --> Router["Application Router"]

    Router --> Home["Home"]
    Router --> Entity["Entity"]
    Router --> Playback["Playback"]
    Router --> Search["Search"]
```

---

# Migration Guidance

## Startup Intents

### Legacy

```text
parameters.initialization
  └── discovery.navigateTo
```

### New

```text
Actions.intent
```

### Notes

- Startup intent handling remains the same conceptually.
- The new API intentionally excludes privacy and advertising information.
- Applications that only consume `discovery.navigateTo` should migrate with minimal changes.

---

## Runtime Intents

### Legacy

```text
discovery.onNavigateTo
```

### New

```text
Actions.onIntent
```

### Notes

- Direct 1:1 migration.
- Existing navigation handling logic can typically be reused.

---

## Platform Requests

### Legacy

```text
discovery.launch
```

### New

```text
Actions.start
```

### Notes

- Direct 1:1 migration.
- Existing action generation logic can typically be reused.

---

# QA Validation Matrix

| Scenario | Legacy API | App Actions API |
|-----------|------------|----------------|
| Startup deep link | parameters.initialization | Actions.intent |
| Runtime deep link | discovery.onNavigateTo | Actions.onIntent |
| Playback request | discovery.launch | Actions.start |
| Content navigation | discovery.onNavigateTo | Actions.onIntent |
| Platform action request | discovery.launch | Actions.start |

---

# Key Takeaways

- `Actions.intent` replaces the startup intent use case of `parameters.initialization`.
- `Actions.intent` intentionally excludes privacy and advertising information.
- `Actions.onIntent` is a direct replacement for `discovery.onNavigateTo`.
- `Actions.start` is a direct replacement for `discovery.launch`.
- Startup and runtime intents should ideally be processed through a common application intent handler.
- Most Discovery-based intent workflows map directly to App Actions with minimal application changes.

---

# References

- [Parameters.initialization](https://rdkcentral.github.io/firebolt/apis/latest/core/Parameters/#initialization)
- [Discovery.onNavigateTo](https://rdkcentral.github.io/firebolt/apis/latest/core/Discovery/#navigateto)
- [Discovery.launch](https://rdkcentral.github.io/firebolt/apis/latest/core/Discovery/#launch)