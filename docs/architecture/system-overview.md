# System Overview

This document provides a high-level overview of the system architecture for our TypeScript/React fullstack web application.

## Architecture Principles

- **Type Safety First**: Leverage TypeScript's type system to catch errors at compile time, avoid `any` types, use strict mode
- **Component-Based Architecture**: Build reusable, composable React components following single responsibility principle
- **Separation of Concerns**: Clear separation between presentation (React), business logic (services), and data access (repositories)
- **API-First Design**: Backend APIs are designed independently of frontend, enabling future mobile apps or third-party integrations
- **Progressive Enhancement**: Core functionality works without JavaScript, enhanced with React for better UX
- **Security by Default**: Authentication required for protected routes, input validation, SQL injection prevention via Prisma

## System Components

### Frontend (React Application)

- **UI Components**: Reusable React components in `src/components/`
- **Pages/Views**: Route-level components in `src/pages/`
- **State Management**: React Context API for global state, local state with hooks
- **API Client**: Axios-based service layer for backend communication
- **Routing**: React Router for client-side navigation
- **Build System**: Vite for fast development and optimized production builds

### Backend (Express.js API)

- **API Routes**: RESTful endpoints organized by domain in `src/routes/`
- **Controllers**: Request handlers that validate input and orchestrate business logic
- **Services**: Business logic layer containing domain-specific operations
- **Repositories**: Data access layer abstracting Prisma queries
- **Middleware**: Authentication, error handling, logging, CORS
- **Validation**: Input validation using Zod schemas

### Database Layer

- **PostgreSQL**: Relational database for structured data
- **Prisma ORM**: Type-safe database client with migrations
- **Migrations**: Version-controlled schema changes

### Infrastructure

- **Docker**: Containerization for consistent deployments
- **CI/CD**: Automated testing and deployment pipeline
- **Environment Management**: Configuration via environment variables

## Technology Stack

- **Frontend**:
  - React 18+ with TypeScript
  - Vite for build tooling
  - React Router for routing
  - Axios for HTTP client
  - Tailwind CSS (or CSS Modules) for styling
  - React Testing Library for component testing

- **Backend**:
  - Node.js 18+ with TypeScript
  - Express.js for web framework
  - Prisma for ORM
  - Zod for schema validation
  - jsonwebtoken for JWT handling
  - Jest for testing

- **Database**:
  - PostgreSQL 14+
  - Prisma Migrate for schema management

- **Infrastructure**:
  - Docker & Docker Compose
  - Cloud hosting (AWS/GCP/Azure)
  - Nginx as reverse proxy

## High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    Client Browser                        │
│  ┌──────────────────────────────────────────────────┐   │
│  │         React Application (SPA)                  │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐      │   │
│  │  │Components│  │  Pages   │  │  Hooks   │      │   │
│  │  └──────────┘  └──────────┘  └──────────┘      │   │
│  └───────────────────┬──────────────────────────────┘   │
└──────────────────────┼──────────────────────────────────┘
                       │ HTTPS
                       │ REST API
┌──────────────────────┼──────────────────────────────────┐
│              Express.js API Server                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │  Routes  │→ │Controllers│→ │ Services │             │
│  └──────────┘  └──────────┘  └────┬─────┘             │
│                                    │                    │
│  ┌──────────┐  ┌──────────┐       │                    │
│  │Middleware│  │   Auth   │       │                    │
│  └──────────┘  └──────────┘       │                    │
└──────────────────────┼──────────────┼───────────────────┘
                       │              │
                       │              │ Prisma Client
                       │              │
┌──────────────────────┼──────────────┼───────────────────┐
│              PostgreSQL Database                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │   Users  │  │  Posts   │  │ Comments │             │
│  └──────────┘  └──────────┘  └──────────┘             │
└─────────────────────────────────────────────────────────┘
```

## Key Design Decisions

- **TypeScript Everywhere**: Both frontend and backend use TypeScript for type safety and better developer experience
- **RESTful API**: Standard REST conventions for API design, enabling easy integration and documentation
- **Prisma ORM**: Chosen over raw SQL or other ORMs for excellent TypeScript support and type-safe queries
- **Functional React Components**: Use hooks instead of class components for simpler, more maintainable code
- **Repository Pattern**: Abstracts data access, making it easier to test and swap implementations
- **JWT Authentication**: Stateless authentication suitable for scalable distributed systems

## Project Structure

```
project-root/
├── frontend/              # React application
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Route-level components
│   │   ├── hooks/         # Custom React hooks
│   │   ├── services/      # API client services
│   │   ├── contexts/      # React Context providers
│   │   ├── types/         # TypeScript type definitions
│   │   └── utils/         # Utility functions
│   └── package.json
├── backend/               # Express.js API
│   ├── src/
│   │   ├── routes/        # API route definitions
│   │   ├── controllers/   # Request handlers
│   │   ├── services/      # Business logic
│   │   ├── repositories/  # Data access layer
│   │   ├── middleware/    # Express middleware
│   │   ├── types/         # TypeScript types
│   │   └── utils/         # Utility functions
│   └── package.json
├── prisma/                # Database schema and migrations
│   ├── schema.prisma
│   └── migrations/
└── docker-compose.yml     # Local development setup
```

## Related Documents

- [Data Model](./data-model.md) - Database schema and entity relationships
- [Authentication](./authentication.md) - Authentication and authorization flow
- [Subscription Model](./subscription-model.md) - Subscription and billing architecture

## For AI Agents

When generating code:
- Follow the architectural principles outlined here
- Ensure components align with the system architecture
- Use TypeScript types consistently across frontend and backend
- Follow the project structure - place files in appropriate directories
- Reference related architecture documents for specific domains
- Maintain consistency with established patterns
- Keep components small and focused (single responsibility)
- Use the repository pattern for all data access
- Implement proper error handling at each layer

