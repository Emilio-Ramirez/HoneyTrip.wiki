# User Flow Documentation

<!--toc:start-->

## Planning Flows

- [Climbing Trip Meal Planner - User Flow Documentation](#climbing-trip-meal-planner-user-flow-documentation)
  - [Planning Flows](#planning-flows)
  - [Pre-Trip Planning Flow Needs More Detail](#pre-trip-planning-flow-needs-more-detail)
  - [Recipe Management Flow](#recipe-management-flow)
  - [Offline Data Sync Flow](#offline-data-sync-flow)
    [User Settings & Preferences Flow](#user-settings--preferences-flow)
  - [Main Navigation Flow](#main-navigation-flow)
  - [Local Storage Management Flow](#local-storage-management-flow)
  - [Conflict Resolution Flow](#conflict-resolution-flow)
  - [Group Collaboration Flow](#group-collaboration-flow)
  - [Image Handling Flow](#image-handling-flow)
  - [Offline Cache Management Flow](#offline-cache-management-flow)
  <!--toc:end-->

## Pre-Trip Planning Flow Needs More Detail

```mermaid
graph TD
    A[Start: Open App] --> B[Create New Trip]
    B --> C[Input Trip Details]
    C --> |Required Fields| D[Name/Location/Dates]
    C --> |Optional Fields| E[Description/Notes]

    D --> F[Save to Local Storage]
    E --> F
    F --> G[Select Trip Type]

    G --> H[Local Trip]
    G --> I[Travel Trip]

    H & I --> J[Set Kitchen Access]
    J --> K[Choose Kitchen Type]
    K --> L[Full Kitchen]
    K --> M[Basic Kitchen]
    K --> N[Camping Setup]

    L & M & N --> O[Recipe Library]
    O --> P[Filter Recipes]
    P --> |By Kitchen Type| Q[View Compatible Recipes]
    Q --> R[Add to Trip Plan]
    R --> S[Save to Local Storage]
    S --> T[Generate Shopping List]
    T --> U[Stored Offline]
```

## Recipe Management Flow

```mermaid
graph TD
    A[Open Recipe Library] --> B[View Categories]
    B --> C{Add New Recipe?}

    C --> |Yes| D[Create Recipe]
    C --> |No| E[Browse Existing]

    D --> F[Input Basic Info]
    F --> G[Add Ingredients]
    G --> H[Add Instructions]
    H --> I[Set Kitchen Requirements]
    I --> J[Save Locally]

    E --> K[Filter Options]
    K --> L[By Kitchen Type]
    K --> M[By Meal Type]
    K --> N[By Ingredients]

    L & M & N --> O[View Results]
    O --> P[Select Recipe]
    P --> Q[Add to Trip]
```

## Offline Data Sync Flow

```mermaid
graph TD
    A[Local Storage] --> B{Changes Made?}
    B --> |Yes| C[Mark for Sync]
    B --> |No| D[No Action]

    C --> E[Store Change Type]
    E --> F[Store Timestamp]
    F --> G[Add to Sync Queue]

    G --> H{Internet Available?}
    H --> |Yes| I[Process Sync Queue]
    H --> |No| J[Keep in Queue]

    I --> K[Send to Server]
    K --> L[Receive Confirmation]
    L --> M[Clear from Queue]
```

## User Settings & Preferences Flow

```mermaid
graph TD
    A[Open Settings] --> B[View Options]
    B --> C[Default Kitchen Type]
    B --> D[Units Preference]
    B --> E[Group Settings]

    C & D & E --> F[Save to Local Storage]
    F --> G[Apply Settings]

    G --> H{Internet Available?}
    H --> |Yes| I[Sync to Server]
    H --> |No| J[Queue for Later Sync]
```

## Main Navigation Flow

```mermaid
graph TD
    A[Open Web App] --> B[Show Dashboard]
    B --> C{Select Section}
    C --> D[My Trips]
    C --> E[Recipe Library]
    C --> F[Shopping Lists]
    C --> G[Profile/Settings]

    D --> H[Trips Dashboard]
    E --> I[Recipe Dashboard]
    F --> J[Lists Dashboard]
    G --> K[Settings Dashboard]

    H & I & J & K --> L[Save View State]
    L --> M[Store in Local Cache]
```

## Local Storage Management Flow

```mermaid
graph TD
    A[App Data] --> B{Data Type}
    B --> C[User Data]
    B --> D[Trip Data]
    B --> E[Recipe Data]
    B --> F[Shopping Lists]

    C --> G[Store in LocalStorage]
    D --> H[Store in IndexedDB]
    E --> I[Store in IndexedDB]
    F --> J[Store in LocalStorage]

    G & H & I & J --> K[Set Last Modified]
    K --> L[Add to Sync Queue]
```

## Conflict Resolution Flow

```mermaid
graph TD
    A[Detect Conflict] --> B{Conflict Type}
    B --> C[Trip Changes]
    B --> D[Recipe Changes]
    B --> E[Shopping List]

    C --> F[Compare Timestamps]
    D --> F
    E --> F

    F --> G{Which is Newer?}
    G --> |Local| H[Keep Local]
    G --> |Server| I[Use Server]
    G --> |Both Changed| J[Show Merge UI]

    H & I & J --> K[Update Local Storage]
    K --> L[Mark as Resolved]
```

## Group Collaboration Flow

```mermaid
graph TD
    A[Group Feature] --> B{Action Type}
    B --> C[Share Trip]
    B --> D[Share Shopping List]
    B --> E[Share Recipe]

    C & D & E --> F[Generate Share ID]
    F --> G[Store Locally]
    G --> H{Internet Available?}

    H --> |Yes| I[Send Invites]
    H --> |No| J[Queue Invites]

    I & J --> K[Track Sharing Status]
    K --> L[Update Local Storage]
```

## Image Handling Flow

```mermaid
graph TD
    A[Image Action] --> B{Action Type}
    B --> C[Upload Image]
    B --> D[View Image]

    C --> E[Compress Image]
    E --> F[Store Local Copy]
    F --> G[Add to Sync Queue]

    D --> H[Check Local Cache]
    H --> |Exists| I[Load from Cache]
    H --> |Missing| J[Show Placeholder]

    I & J --> K[Update UI]
```

## Offline Cache Management Flow

```mermaid
graph TD
    A[Cache Management] --> B{Resource Type}
    B --> C[Static Assets]
    B --> D[User Data]
    B --> E[Images]

    C --> F[Service Worker Cache]
    D --> G[IndexedDB Storage]
    E --> H[Cache Storage API]

    F & G & H --> I[Set Cache Limits]
    I --> J[Monitor Storage Use]
    J --> K[Clean Old Data]
    K --> L[Update Cache Status]
```
