# Overview

This is a full-stack esports tournament management platform called "Marine World Esports." The application allows users to create teams, register for tournaments, view leaderboards, and manage competitive gaming events. It's built with a modern React frontend using shadcn/ui components and an Express.js backend with PostgreSQL database integration.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **UI Library**: shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom gaming-themed design system
- **State Management**: TanStack Query (React Query) for server state management
- **Routing**: Wouter for client-side routing
- **Authentication Flow**: Session-based authentication with protected routes

The frontend follows a component-based architecture with separate pages for landing, tournaments, leaderboards, dashboard, and admin functionality. Components are organized into reusable UI components and feature-specific components.

## Backend Architecture
- **Framework**: Express.js with TypeScript
- **Database ORM**: Drizzle ORM for type-safe database operations
- **API Design**: RESTful API with consistent error handling and logging middleware
- **Session Management**: Express sessions with PostgreSQL session store
- **File Structure**: Modular design with separate files for routes, database operations, and authentication

The backend implements a storage abstraction layer that handles all database operations, making it easy to swap implementations while maintaining the same interface.

## Database Design
- **Primary Database**: PostgreSQL with Neon serverless driver
- **Schema Management**: Drizzle migrations with shared schema definitions
- **Key Tables**: 
  - Users (with role-based access control)
  - Teams (user-created competitive teams)
  - Tournaments (gaming competitions with prize pools)
  - Registrations (team tournament entries)
  - Sessions (authentication session storage)

The schema uses UUIDs for primary keys and includes proper foreign key relationships with timestamps for audit trails.

## Authentication System
- **Method**: Replit-specific OIDC authentication
- **Session Storage**: PostgreSQL-backed session store with configurable TTL
- **Authorization**: Role-based access control (player/admin roles)
- **Security**: HTTP-only cookies with secure flags in production

The authentication system integrates specifically with Replit's identity provider and includes middleware for protecting routes and validating user permissions.

# External Dependencies

## Core Technologies
- **Neon Database**: Serverless PostgreSQL database hosting
- **Replit Authentication**: OIDC authentication provider for user management
- **Vite**: Frontend build tool and development server
- **Node.js**: Runtime environment for the backend server

## Major Libraries
- **UI Components**: Radix UI primitives for accessible component foundation
- **Database**: Drizzle ORM with PostgreSQL driver for type-safe database operations
- **HTTP Client**: Native fetch API with custom wrapper for API requests
- **Session Management**: connect-pg-simple for PostgreSQL session storage
- **Validation**: Zod for runtime type validation and schema validation

## Development Tools
- **TypeScript**: Type safety across frontend and backend
- **Tailwind CSS**: Utility-first CSS framework for styling
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS processing with Tailwind and Autoprefixer

The application is designed to run in the Replit environment with specific integrations for their authentication and development tooling.