# SWE301 – Assignment 3: System Models and Software Architecture

- **Project:** Subscription & Storage Manager
- **Group:** GROUP E
- **Team Members:**
  - Saleh Alhajri
  - Mohammad Aljahli
  - Mohamed Alaaeldin Daoud

---

## 1. System Context Diagram

```mermaid
flowchart LR
    Subscriber["Subscriber"]
    Admin["System Administrator"]
    System["Subscription & Storage Manager"]
    PaymentGW["Payment & Billing Service"]
    CloudStorage["Cloud Storage Provider"]
    NotifSvc["Notification Service"]

    Subscriber -->|"Manage subscriptions & view storage"| System
    System -->|"Subscription status, usage & alerts"| Subscriber
    Admin -->|"Configure plans, quotas & monitor system"| System
    System -->|"System & usage summary"| Admin
    System <-->|"Verify billing & renewal status"| PaymentGW
    System <-->|"Fetch & sync allocated/used storage"| CloudStorage
    System -->|"Send expiry & quota alerts"| NotifSvc
```

**Explanation:** This diagram defines the system boundary of the **Subscription & Storage Manager** as a single central system and illustrates its external actors (`Subscriber` and `System Administrator`), external services (`Payment & Billing Service`, `Cloud Storage Provider`, and `Notification Service`), and major information flows without exposing internal components. It covers the overall context of all three workflows and core system requirements. It assumes reliable external APIs are available for payment verification, storage synchronization, and alert delivery.

---

## 2. Use-Case Diagram

```mermaid
flowchart LR
    Subscriber["Subscriber"]
    Admin["System Administrator"]

    subgraph SystemBoundary["Subscription & Storage Manager"]
        UC1(["Subscribe or Renew Plan"])
        UC2(["Cancel or Change Subscription"])
        UC3(["Monitor Storage Quota & Usage"])
        UC4(["Adjust Storage Allocation"])
        UC5(["Receive Expiry & Quota Alerts"])
        UC6(["Manage Plans & System Policies"])
    end

    Subscriber --- UC1
    Subscriber --- UC2
    Subscriber --- UC3
    Subscriber --- UC5
    Admin --- UC4
    Admin --- UC5
    Admin --- UC6
```

**Explanation:** This use-case diagram shows the primary actors (`Subscriber` and `System Administrator`) and six goal-oriented use cases covering all three project workflows: subscription management (`Subscribe or Renew Plan`, `Cancel or Change Subscription`), storage tracking (`Monitor Storage Quota & Usage`, `Adjust Storage Allocation`), and alert/policy handling (`Receive Expiry & Quota Alerts`, `Manage Plans & System Policies`). It assumes users are authenticated and authorized according to their assigned roles.

---

## 3. Sequence Diagrams

### Workflow 1: Subscription & Renewal Management

```mermaid
sequenceDiagram
    actor Subscriber
    participant WebUI as Web Interface
    participant SubSvc as Subscription Service
    participant PayGW as Payment & Billing Service
    participant DB as Database

    Subscriber->>WebUI: Request subscribe or renew plan
    WebUI->>SubSvc: processSubscription(userId, planId)
    SubSvc->>PayGW: authorizePayment(userId, planId)
    alt Payment approved
        PayGW-->>SubSvc: Payment confirmed
        SubSvc->>DB: Save or update Subscription record
        DB-->>SubSvc: Saved successfully
        SubSvc-->>WebUI: Subscription active
        WebUI-->>Subscriber: Show confirmation & active status
    else Payment declined or failed
        PayGW-->>SubSvc: Payment failed
        SubSvc-->>WebUI: Return payment error
        WebUI-->>Subscriber: Show failure & retry option
    end
```

**Explanation:** This sequence diagram models **Workflow 1 (Subscription & Renewal Management)** step by step, showing how a `Subscriber` initiates a plan subscription or renewal through the `Web Interface` and `Subscription Service`, verifies billing via the `Payment & Billing Service`, and persists the record in the `Database`, including an alternative error path when payment fails. It assumes valid subscription plans exist in the catalog prior to checkout.

---

### Workflow 2: Storage Quota Tracking & Allocation

```mermaid
sequenceDiagram
    actor Subscriber
    participant WebUI as Web Interface
    participant StorSvc as Storage Service
    participant Cloud as Cloud Storage Provider
    participant DB as Database

    Subscriber->>WebUI: Request storage usage or quota update
    WebUI->>StorSvc: syncAndCheckQuota(accountId, requestedBytes)
    StorSvc->>Cloud: fetchStorageUsage(accountId)
    Cloud-->>StorSvc: Current used & total capacity
    alt Within available quota
        StorSvc->>DB: Update StorageAccount usage/quota
        DB-->>StorSvc: Updated
        StorSvc-->>WebUI: Quota valid
        WebUI-->>Subscriber: Display updated storage status
    else Exceeds storage quota
        StorSvc-->>WebUI: Quota exceeded error
        WebUI-->>Subscriber: Show over-limit warning & upgrade prompt
    end
```

**Explanation:** This sequence diagram represents **Workflow 2 (Storage Quota Tracking & Allocation)**, illustrating the interactions between the `Subscriber`, `Web Interface`, `Storage Service`, `Cloud Storage Provider`, and `Database` when syncing usage and validating quota limits, including the rejection path when storage exceeds the allowed quota. It assumes the external cloud provider returns accurate real-time usage metrics.

---

### Workflow 3: Expiry & Quota Alert Notification

```mermaid
sequenceDiagram
    actor Admin as System Administrator
    participant Sched as Alert & Policy Service
    participant DB as Database
    participant Notif as Notification Service
    actor Subscriber

    Admin->>Sched: Trigger or review alert policy
    Sched->>DB: Query expiring subscriptions & high usage
    DB-->>Sched: Matching accounts list
    alt Accounts need alert
        Sched->>Notif: sendAlert(recipient, alertDetails)
        Notif-->>Sched: Delivery status (sent)
        Sched->>DB: Log AlertRecord
        Sched-->>Admin: Report alerts dispatched
        Notif-->>Subscriber: Deliver expiry/quota alert
    else No accounts match threshold
        Sched-->>Admin: Report no alerts required
    end
```

**Explanation:** This sequence diagram illustrates **Workflow 3 (Expiry & Quota Alert Notification)**, showing how the `Alert & Policy Service` queries the `Database` for upcoming subscription expirations or high storage consumption, dispatches alerts through the `Notification Service` to the `Subscriber`, and logs the outcome for the `System Administrator`, along with an alternative path when no accounts meet the alert threshold. It assumes threshold rules are preconfigured by the administrator.

---

## 4. Class / Domain Model

```mermaid
classDiagram
    class User {
        +String userId
        +String name
        +String email
        +String role
    }
    class SubscriptionPlan {
        +String planId
        +String planName
        +Decimal price
        +Int durationDays
        +Int storageQuotaGB
    }
    class Subscription {
        +String subscriptionId
        +Date startDate
        +Date endDate
        +String status
    }
    class StorageAccount {
        +String storageId
        +Int allocatedGB
        +Int usedGB
        +String syncStatus
    }
    class AlertNotification {
        +String alertId
        +String alertType
        +String message
        +DateTime sentAt
    }
    class BillingRecord {
        +String billingId
        +Decimal amount
        +Date billingDate
        +String paymentStatus
    }

    User "1" --> "0..*" Subscription : owns
    SubscriptionPlan "1" --> "0..*" Subscription : defines
    User "1" --> "0..1" StorageAccount : uses
    Subscription "1" --> "0..1" StorageAccount : provisions
    Subscription "1" --> "0..*" BillingRecord : generates
    User "1" --> "0..*" AlertNotification : receives
```

**Explanation:** This domain model defines six core concepts (`User`, `SubscriptionPlan`, `Subscription`, `StorageAccount`, `AlertNotification`, and `BillingRecord`), their key attributes, relationships, and multiplicities (`1`, `0..1`, `0..*`). It captures the structural data requirements supporting all three workflows without unnecessary inheritance. It assumes each subscription is linked to a single plan and optionally provisions one storage account.

---

## 5. Architecture Diagram & Decision

```mermaid
flowchart TB
    subgraph PresLayer["Presentation Layer"]
        UI["Web Client / Dashboard"]
    end

    subgraph AppLayer["Application Layer"]
        SubSvc["Subscription Service"]
        StorSvc["Storage Service"]
        AlertSvc["Alert & Policy Service"]
    end

    subgraph DomLayer["Domain / Business Logic Layer"]
        Rules["Subscription, Quota & Alert Rules"]
    end

    subgraph DataLayer["Data Layer"]
        Repo["Data Access / Repositories"]
        DB[("Relational Database")]
    end

    ExtPay["Payment & Billing Service"]
    ExtCloud["Cloud Storage Provider"]
    ExtNotif["Notification Service"]

    UI --> SubSvc
    UI --> StorSvc
    UI --> AlertSvc

    SubSvc --> Rules
    StorSvc --> Rules
    AlertSvc --> Rules

    Rules --> Repo
    Repo --> DB

    SubSvc --> ExtPay
    StorSvc --> ExtCloud
    AlertSvc --> ExtNotif
```

**Explanation:** This architecture diagram models the system using a **Layered Architecture**, organizing components into Presentation, Application, Domain/Business Logic, and Data layers alongside external services and the relational database. It explicitly maps where each workflow is handled: `Subscription Service` handles Workflow 1, `Storage Service` handles Workflow 2, and `Alert & Policy Service` handles Workflow 3. It assumes synchronous service-to-layer communication over standard internal interfaces.

### Architectural Pattern Justification (Layered Architecture)

A **Layered Architecture** fits the **Subscription & Storage Manager** because the system naturally separates user dashboard interactions, workflow orchestration, subscription/quota business rules, and database persistence, making responsibilities clear and easy for our team to divide without distributed-system overhead. Within this structure, the `Web Client / Dashboard` forms the Presentation Layer, `Subscription Service`, `Storage Service`, and `Alert & Policy Service` form the Application Layer handling the three workflows, core validation rules reside in the Domain Layer, and repositories with the relational database form the Data Layer.

The primary benefit of this pattern is strong separation of concerns and maintainability, allowing changes to billing rules or storage providers without affecting the user interface. Its main limitation is potential performance overhead and boilerplate pass-through across layers for simple read operations, which we mitigate by keeping the layer hierarchy concise at four layers.

---

## Workflow Coverage Table

| Workflow | Related use case | Sequence diagram | Main architecture component |
| :--- | :--- | :--- | :--- |
| **Workflow 1:** Subscription & Renewal Management | Subscribe or Renew Plan; Cancel or Change Subscription | Workflow 1: Subscription & Renewal Management | Subscription Service |
| **Workflow 2:** Storage Quota Tracking & Allocation | Monitor Storage Quota & Usage; Adjust Storage Allocation | Workflow 2: Storage Quota Tracking & Allocation | Storage Service |
| **Workflow 3:** Expiry & Quota Alert Notification | Receive Expiry & Quota Alerts; Manage Plans & System Policies | Workflow 3: Expiry & Quota Alert Notification | Alert & Policy Service |
