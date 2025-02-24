# System Overview

## Core Architecture

```mermaid
graph TD
    Client[Client Browser<br/>Progressive Web App] --> |"HTTPS/WSS"| CF[Cloudflare<br/>DDoS Protection + CDN]
    Client -- "Offline Data<br/>Recipes, Trips, Lists" --> IDB[(IndexedDB<br/>Local Storage)]
    CF --> |"Load Balanced"| Web[Web Server/Remix<br/>Server-Side Rendering]
    Web --> |"RESTful/GraphQL"| API[API Layer<br/>Authentication + Business Logic]
    API --> |"Prisma ORM"| DB[(PostgreSQL<br/>Main Database)]
    API --> |"Binary Data"| R2[Cloudflare R2<br/>Image Storage]

    subgraph Client Storage [Browser Storage Layer]
        IDB --> |"Pending Changes"| Queue[Sync Queue<br/>Offline Actions]
    end

    style Client fill:#f9f,stroke:#333,stroke-width:2px,color:#000
    style CF fill:#bbf,stroke:#333,stroke-width:2px,color:#000
    style DB fill:#dfd,stroke:#333,stroke-width:2px,color:#000
    style R2 fill:#dfd,stroke:#333,stroke-width:2px,color:#000
```

## Technology Stack

### Frontend

- **Web Platform**:

  - **Framework**: Remix
  - **Testing**: Vitest
  - **Offline Storage**: IndexedDB
    - Local data persistence
    - Sync queue for offline changes
    - Trip/Recipe local caching

- **Mobile App** (Future Phase):
  - TBD after web platform stabilization
  - Will need to consider:
    - React Native vs Native development
    - Mobile-specific storage solutions
    - Push notification requirements

### Backend

- **Runtime**: Node.js
- **Framework**: Remix
- **Database ORM**: Prisma
- **Authentication**: Authentik
- **Storage**: Cloudflare R2 (for images)

### Infrastructure

- **Containerization**: Docker
- **Deployment**: Cloudflare Pages
- \*\*Databased development environment ensures:
- Easy migration path to other cloud providers
- Consistent testing environment
- Infrastructure as code for all components
- Minimal vendor lock-in despite using Cloudflare servicese\*\*: PostgreSQL

## Development Environment

The project uses Docker for local development to ensure consistency across environments and maintain portability for potential future hosting changes. While production deploys to Cloudflare Pages, the containerized development environment allows for easy migration to other providers if needed.

### Local Development Setup

- Docker and Docker Compose for development environment
- Hot reloading enabled for development
- Consistent database and storage setup across team members
- Environment parity with production configuration

### Production Environment

- Cloudflare Pages for frontend hosting
- Cloudflare Workers for backend services
- Cloudflare D1for database
- R2 for asset storage

### Provider Flexibility

The containeriz

## Key Features & Implementation

### Offline Functionality

- IndexedDB stores:
  - Active trips
  - Selected recipes
  - Shopping lists
  - Pending changes queue

### Data Synchronization

```mermaid
graph TD
    A[User Makes Change<br/>Local Data Modification] --> B{Internet<br/>Connection?}
    B -->|Yes| C[Direct API Update<br/>Immediate Server Sync]
    B -->|No| D[Store in Queue<br/>Local Persistence]
    D --> E[Wait for Connection<br/>Background Monitor]
    E --> F[Process Queue<br/>Sequential Updates]
    F --> G[Sync with Server<br/>Conflict Resolution]
    
    C --> H[Update Local Cache<br/>Confirmation]
    G --> H
    
    subgraph Offline Handling
        D
        E
        F
    end
    
    style B fill:#ff9,stroke:#333,stroke-width:2px,color:#000
    style C fill:#9f9,stroke:#333,stroke-width:2px,color:#000
    style D fill:#f99,stroke:#333,stroke-width:2px,color:#000
```

### Image Handling

- Direct upload to Cloudflare R2
- Basic image compression
- Cache common images locally

## Development Environment

```dockerfile
# Development stage
FROM node:18-alpine as dev
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
CMD ["npm", "run", "dev"]

# Production stage
FROM node:18-alpine as prod
WORKDIR /app
COPY --from=dev /app ./
RUN npm run build
CMD ["npm", "start"]
```

## CI/CD Pipeline

```mermaid
graph LR
    A[Git Push<br/>Feature Branch] --> B[GitHub Actions<br/>CI Pipeline Trigger]
    B --> C[Run Tests<br/>Unit/Integration/E2E]
    C --> |"Pass"| D[Build Docker<br/>Multi-stage Build]
    D --> E[Deploy to Cloudflare<br/>Pages + Workers]
    
    C --> |"Fail"| F[Notify Team<br/>Slack + Email]
    E --> G[Post-Deploy Tests<br/>Smoke Tests]
    G --> |"Pass"| H[Monitor<br/>Performance + Errors]
    G --> |"Fail"| I[Auto-Rollback<br/>Previous Version]
    
    style C fill:#ff9,stroke:#333,stroke-width:2px,color:#000
    style E fill:#9f9,stroke:#333,stroke-width:2px,color:#000
    style F fill:#f99,stroke:#333,stroke-width:2px,color:#000
    style I fill:#f99,stroke:#333,stroke-width:2px,color:#000
```

## Initial Monitoring

- Basic error logging
- Performance metrics collection
- Request tracking
