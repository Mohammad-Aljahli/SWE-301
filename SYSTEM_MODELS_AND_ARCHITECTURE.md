# System Models and Software Architecture

**SWE301 — Assignment 3**  
**Project:** Subscription & Storage Manager  
**Group:** GROUP E  
**Team:** Saleh Alhajri, Mohammad Aljahli, Mohamed Alaaeldin Daoud  
**Repository:** [SWE-301](https://github.com/Mohammad-Aljahli/SWE-301)

## 1. System context diagram

```mermaid
flowchart LR
    U[User] -->|Subscription and storage details| S[Subscription & Storage Manager]
    S -->|Saved records, renewals, monthly costs and usage| U
    A[Administrator] -->|Demo accounts and sample data| S
    S -->|Maintenance results| A
```

The diagram shows the system boundary and the two actors from Assignment 1. It covers Workflows 1–3 and FR-01–FR-08. No external service is connected: subscription and storage information is entered manually, and only simulated data is used. Bank, payment and live cloud-provider integrations are outside the scope.

## 2. Use-case diagram

```mermaid
flowchart LR
    U[User]
    A[Administrator]
    subgraph S[Subscription & Storage Manager]
        C([Create subscription])
        V([View subscriptions])
        E([Edit subscription])
        D([Delete subscription])
        R([Review upcoming renewals])
        M([Review monthly costs])
        T([Create or update storage record])
        P([View storage usage percentage])
        X([Maintain demo accounts and sample data])
    end
    U --- C & V & E & D & R & M & T & P
    A --- X
```

The diagram represents user goals and administrator maintenance. Create, view, edit and delete cover Workflow 1 (FR-01–FR-04); renewals and monthly costs cover Workflow 2 (FR-05–FR-06); storage management and usage cover Workflow 3 (FR-07–FR-08). Administrator maintenance is limited to demonstration accounts and sample data, as defined in Assignment 1.

## 3. Sequence diagram — Workflow 1: Manage a subscription

```mermaid
sequenceDiagram
    actor U as User
    participant W as Web Interface
    participant S as Subscription Service
    participant B as Domain Rules
    participant R as Repository
    participant D as Project Database
    U->>W: Enter or edit subscription details
    W->>S: saveSubscription(userId, details)
    S->>B: validateSubscription(details)
    B-->>S: Validation result
    alt Valid details
        S->>R: Save new or updated subscription
        R->>D: Insert or update user record
        D-->>R: Saved record
        R-->>S: Saved record
        S->>R: List user subscriptions
        R->>D: Read user subscriptions
        D-->>R: Records
        R-->>S: Records
        S-->>W: Updated subscription list
        W-->>U: Show confirmation and saved records
    else Invalid details
        S-->>W: Validation errors
        W-->>U: Show errors without saving
    end
```

This diagram models the create/update and view path of Workflow 1 (FR-01–FR-03). The Subscription Service also handles deletion (FR-04), shown in the use-case and architecture models. The assumed user context identifies the demo account; no external authentication or payment service is required. Invalid records are not saved.

## 4. Sequence diagram — Workflow 2: Review renewals and costs

```mermaid
sequenceDiagram
    actor U as User
    participant W as Web Interface
    participant S as Dashboard Service
    participant R as Repository
    participant D as Project Database
    participant B as Domain Rules
    U->>W: Open subscription dashboard
    W->>S: getDashboard(userId)
    S->>R: List user subscriptions
    R->>D: Read user subscriptions
    D-->>R: Records
    R-->>S: Records
    alt Records exist
        S->>B: Sort by renewal date and calculate monthly total
        B-->>S: Ordered records and estimated total
        S-->>W: Renewal list and monthly total
        W-->>U: Display dashboard
    else No subscriptions
        S-->>W: Empty list and zero monthly total
        W-->>U: Show empty state and zero total
    end
```

This diagram represents Workflow 2 (FR-05 and FR-06). Saved subscriptions are ordered by next renewal date and prices are converted to monthly equivalents. Monthly prices are unchanged and annual prices are divided by 12; supported intervals must have a defined conversion rule. Totals are estimates based on manually entered prices, not actual bank transactions.

## 5. Sequence diagram — Workflow 3: Track cloud-storage usage

```mermaid
sequenceDiagram
    actor U as User
    participant W as Web Interface
    participant S as Storage Service
    participant B as Domain Rules
    participant R as Repository
    participant D as Project Database
    U->>W: Enter or update storage details
    W->>S: saveStorage(userId, details)
    S->>B: Validate used and total capacity
    B-->>S: Validation result
    alt Valid capacities
        S->>R: Save storage record
        R->>D: Insert or update user record
        D-->>R: Saved record
        R-->>S: Saved record
        S->>B: Calculate usage percentage
        B-->>S: Usage percentage
        S-->>W: Saved record and percentage
        W-->>U: Display updated storage usage
    else Invalid capacities
        S-->>W: Validation errors
        W-->>U: Show errors without saving
    end
```

This diagram represents Workflow 3 (FR-07, FR-08 and NFR-03). Used and total capacity must use the same unit. Used capacity must be nonnegative, total capacity must be positive, and used capacity cannot exceed total capacity. Usage is calculated as used capacity divided by total capacity multiplied by 100. NFR-03 requires rejection of all ten predefined invalid storage inputs.

## 6. Class or domain model

```mermaid
classDiagram
    class User {
        userId: String
        displayName: String
    }
    class Administrator {
        adminId: String
        displayName: String
    }
    class Subscription {
        subscriptionId: String
        serviceName: String
        price: Decimal
        nextRenewalDate: Date
    }
    class BillingInterval {
        intervalName: String
        monthsPerCycle: Decimal
    }
    class StorageRecord {
        storageId: String
        serviceName: String
        usedCapacity: Decimal
        totalCapacity: Decimal
        capacityUnit: String
    }
    class DashboardSummary {
        estimatedMonthlyTotal: Decimal
        generatedAt: DateTime
    }
    User "1" -- "0..*" Subscription : owns
    User "1" -- "0..*" StorageRecord : owns
    Subscription "0..*" --> "1" BillingInterval : uses
    User "1" -- "0..1" DashboardSummary : views
    DashboardSummary ..> Subscription : summarizes
    Administrator "0..*" -- "0..*" User : maintains demo accounts
```

The six domain concepts support all three workflows and FR-01–FR-08. Each subscription and storage record belongs to one demo user. BillingInterval defines the conversion factor for monthly cost. DashboardSummary is a derived view rather than a required stored table; storage usage percentage is also derived. Administrator maintenance concerns demo accounts and their sample records only. No inheritance is assumed.

## 7. Architecture diagram and decision

```mermaid
flowchart TD
    U[User]
    A[Administrator]
    subgraph P[Presentation layer]
        W[Web Interface]
    end
    subgraph L[Application layer]
        S[Subscription Service - Workflow 1]
        H[Dashboard Service - Workflow 2]
        T[Storage Service - Workflow 3]
        M[Demo Administration Service]
    end
    subgraph B[Business or domain layer]
        R[Domain Rules]
    end
    subgraph D[Data layer]
        Q[Repository]
        DB[(Project Database)]
    end
    U --> W
    A --> W
    W --> S & H & T & M
    S --> R & Q
    H --> R & Q
    T --> R & Q
    M --> Q
    Q --> DB
```

The diagram shows the components responsible for Workflows 1–3 and demo maintenance. The Domain Rules component handles validation, renewal ordering, monthly cost conversion and storage percentage calculations. The Repository handles access to the local project database. No external services are integrated, consistent with the project scope. The design supports NFR-01 through focused data retrieval, NFR-02 through a single web interface, and NFR-03 through storage validation; these requirements still need to be tested.

### Architecture decision: Layered architecture

Layered architecture fits this small web application because presentation, workflow coordination, business rules and persistence can be separated. The Web Interface forms the presentation layer; Subscription Service, Dashboard Service, Storage Service and Demo Administration Service form the application layer; Domain Rules contains business logic; Repository and Project Database form the data layer.

A benefit is that validation and calculation rules can be tested and modified independently of the interface. A limitation is the additional coordination and interfaces between layers, which may add complexity for a small team. The design therefore uses a single application and local database rather than separate deployed services.

## 8. Workflow coverage table

| Workflow | Related use case | Sequence diagram | Main architecture component |
|---|---|---|---|
| Workflow 1 — Manage a subscription | Create subscription, View subscriptions, Edit subscription, Delete subscription (FR-01–FR-04) | Diagram 3 — Manage a subscription | Subscription Service |
| Workflow 2 — Review renewals and costs | Review upcoming renewals, Review monthly costs (FR-05–FR-06) | Diagram 4 — Review renewals and costs | Dashboard Service |
| Workflow 3 — Track cloud-storage usage | Create or update storage record, View storage usage percentage (FR-07–FR-08, NFR-03) | Diagram 5 — Track cloud-storage usage | Storage Service |

## Sources and AI disclosure

- [PROJECT_PROPOSAL.md](PROJECT_PROPOSAL.md), Assignment 1 project requirements and scope.
- SWE301 Assignment 3 — System Models and Software Architecture v1.1, instructor handout.
- ChatGPT was used to draft the diagrams, explanations and architecture decision. The team must review, verify and understand the models before submission and disclose AI use according to the course policy.
