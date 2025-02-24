# System Overview - HoneyTrip

## Core Architecture

```mermaid
graph TD
    Client[Client Browser] --> CF[Cloudflare]
    Client -- "Offline Data" --> IDB[(IndexedDB)]
    CF --> Web[Web Server/Remix]
    Web --> API[API Layer]
    API --> DB[(Database)]
    API --> R2[Cloudflare R2]

    subgraph Client Storage
    IDB --> Queue[Sync Queue]
    end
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
    A[User Makes Change] --> B{Online?}
    B -->|Yes| C[Direct API Update]
    B -->|No| D[Store in Queue]
    D --> E[Wait for Connection]
    E --> F[Process Queue]
    F --> G[Sync with Server]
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
    A[Git Push] --> B[GitHub Actions]
    B --> C[Run Tests]
    C --> D[Build Docker]
    D --> E[Deploy to Cloudflare]
```

## Initial Monitoring

- Basic error logging
- Performance metrics collection
- Request tracking
