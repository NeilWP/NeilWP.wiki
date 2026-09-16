# Standards: ILLUSTRATIONS

This document establishes the organizational standard for creating inline technical diagrams and architecture illustrations using **Mermaid**. All diagrams embedded within our Git repositories must adhere to these guidelines, syntax rules, and styling constraints.

---

## 1. Overview and Git Version Limitations

* **Preferred Method:** We have adopted Mermaid as our official standard for inline documentation illustrations. Mermaid allows diagrams to be maintained as plain text directly within Markdown files, ensuring version history is tracked seamlessly alongside code documentation.
* **Compatibility Notice:** Because rendering depends on the specific Mermaid parser version integrated into our Git hosting platform (e.g., GitHub, GitLab, or internal enterprise Git frontends), authors must restrict themselves to stable, universally supported diagram types and syntax features. Avoid bleeding-edge or experimental features to prevent rendering failures across older viewer versions.

---

## 3. Allowed Mermaid Diagram Types & Examples

Below are the approved Mermaid diagram types, complete with an explanation of their purpose and a compliant code example incorporating our standard color classes.

#### 3.1. Flowchart / Graph
* **Purpose:** Used for mapping out workflows, decision trees, architecture pipelines, and data movement steps.

```mermaid
graph TD
    Client[Client Request] --> API[API Gateway]:::app
    API --> Svc[Core Microservice]:::service
    Svc --> DB[(Primary Database)]:::db
    
    class API app;
    class Svc service;
    class DB db;
```

#### 3.2. Sequence Diagram
* **Purpose:** Illustrates how processes operate with one another and in what order (message exchanges between actors or systems over time).

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Client
    participant App as Web Application
    participant Svc as Backend Service
    
    User->>App: Submits Form Data
    App->>Svc: Invoke API Request
    Svc-->>App: Return JSON Response
    App-->>User: Render Confirmation View
```

#### 3.3. State Diagram
* **Purpose:** Displays the states that a component, workflow item, or object can transition through during its lifecycle.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> InReview: Submit for QA
    InReview --> Approved: Pass ISO9001
    InReview --> Draft: Changes Requested
    Approved --> Published: Automated Deploy
    Published --> [*]
```

#### 3.4. Class Diagram
* **Purpose:** Models object-oriented structures, defining classes, attributes, operations, and relationships between objects.

```mermaid
classDiagram
    class BatchManager {
        +String jobId
        +runTask()
        +checkCollision()
    }
    class DeploymentPipeline {
        +triggerRelease()
        +verifyEnvironment()
    }
    BatchManager --> DeploymentPipeline : triggers
```

#### 3.5. Entity-Relationship (ER) Diagram
* **Purpose:** Outlines database entities, attributes, and relationships for data modeling tasks.

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE-ITEM : contains
    CUSTOMER {
        string customerId
        string name
    }
    ORDER {
        string orderId
        date orderDate
    }
```

---

## 4. Summary Checklist for Illustrators

1. **Check Syntax:** Ensure your Mermaid code renders cleanly in standard Markdown previewers.
2. **Apply Styles:** Use the approved `classDef` definitions (`cloud`, `app`, `service`, `python`, `db`, `gov`) to color-code your nodes appropriately.
3. **Avoid Unsupported Features:** Stick to standard syntax elements supported by our baseline Git platform version.