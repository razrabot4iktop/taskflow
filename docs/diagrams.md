# TaskFlow Diagrams

## 1. Architecture Diagram

```mermaid
flowchart TD
    A[User] --> B[Vue 3 Application]
    B --> C[App.vue]
    C --> D[Task Management Logic]
    D --> E[Reactive State]
    E --> F[LocalStorage]
    D --> G[Filters and Statistics]
    C --> H[UI and CSS]
    H --> I[Bootstrap]
```

## 2. ERD / Data Structure

```mermaid
erDiagram
    TASK {
        number id PK
        string text
        boolean completed
    }
```

The application does not use a server database. Tasks are stored in the browser's LocalStorage.

## 3. Use Case Diagram

```mermaid
flowchart LR
    U((User))

    U --> A[Add task]
    U --> B[Edit task]
    U --> C[Delete task]
    U --> D[Complete task]
    U --> E[Filter tasks]
    U --> F[View statistics]
    U --> G[Clear completed tasks]
    U --> H[Save tasks locally]
```
