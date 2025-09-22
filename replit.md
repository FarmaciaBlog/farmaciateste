# FarmaCare Blog

## Overview

FarmaCare is a modern healthcare blog application built as a full-stack web application. It serves as an informational platform for a pharmacy, providing articles about medications, health, wellness, and pharmacy-related news. The application features a clean, professional design with a focus on accessibility and user experience.

The system is designed to help users find reliable health information through categorized articles, search functionality, and featured content. It includes sections for recent posts, categories like medications and health topics, pharmacy information, and contact features.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript for type safety and modern development
- **Routing**: Wouter for lightweight client-side routing
- **UI Components**: Shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **State Management**: TanStack Query (React Query) for server state management
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript for both client and server
- **API Design**: RESTful API endpoints for categories, posts, and pharmacy information
- **Storage**: In-memory storage implementation with seeded data (ready for database integration)
- **Development Server**: Custom Vite middleware integration for development

### Data Management
- **ORM**: Drizzle ORM configured for PostgreSQL
- **Schema**: Centralized schema definitions in shared directory
- **Validation**: Zod schemas for runtime type validation
- **Migration**: Drizzle Kit for database migrations and schema management

### Project Structure
- **Monorepo Design**: Single repository with client, server, and shared code
- **Shared Types**: Common TypeScript interfaces and schemas between frontend and backend
- **Asset Management**: Centralized asset handling with Vite
- **Path Aliases**: Configured import paths for cleaner code organization

### Development Architecture
- **Hot Reload**: Vite HMR for fast development iteration
- **Type Checking**: Strict TypeScript configuration across all modules
- **Code Organization**: Feature-based component structure with reusable UI components
- **Error Handling**: Custom error boundaries and toast notifications

## External Dependencies

### Database
- **PostgreSQL**: Primary database using Neon Database serverless driver
- **Connection**: Environment-based DATABASE_URL configuration
- **ORM**: Drizzle ORM for type-safe database operations

### UI and Styling
- **Radix UI**: Accessible component primitives for complex UI elements
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Lucide Icons**: Modern icon library for consistent iconography
- **PostCSS**: CSS processing with Autoprefixer

### Development Tools
- **Vite**: Build tool and development server
- **TypeScript**: Type checking and enhanced developer experience
- **ESBuild**: Fast bundling for production builds
- **Replit Integration**: Development environment integration and error handling

### Runtime Libraries
- **React Query**: Server state management and caching
- **React Hook Form**: Form handling with validation
- **Date-fns**: Date manipulation and formatting
- **Wouter**: Lightweight routing solution
- **Class Variance Authority**: Type-safe component variants