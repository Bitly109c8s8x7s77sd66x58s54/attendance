# Weekly Attendance Management System

## Overview

This is a full-stack web application for managing student attendance on a weekly basis. The system allows educators to track student attendance across multiple subjects, maintain historical records, manage deleted records in a trash system, and customize the user interface. Built with React, TypeScript, Express.js, and PostgreSQL, it provides a responsive interface with comprehensive attendance tracking capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- React with TypeScript for type-safe component development
- Vite as the build tool and development server
- Wouter for client-side routing (lightweight alternative to React Router)
- TanStack Query (React Query) for server state management and data fetching
- Tailwind CSS for utility-first styling
- Shadcn UI component library built on Radix UI primitives

**Design Patterns:**
- Component-based architecture with reusable UI components in `client/src/components/ui/`
- Custom hooks for shared logic (`useAuth`, `useToast`, `useIsMobile`)
- Theme provider pattern for dark/light mode support
- Protected routes with authentication checks
- Query-based data fetching with automatic caching and invalidation

**Key Features:**
- Responsive sidebar navigation with mobile drawer support
- Real-time clock display with 12/24-hour format preference
- Toast notifications for user feedback
- Modal dialogs for creating and editing records
- Custom theme provider for light/dark mode switching

### Backend Architecture

**Technology Stack:**
- Express.js server running on Node.js
- TypeScript for type safety across the stack
- Drizzle ORM for database interactions
- Neon serverless PostgreSQL database
- OpenID Connect (OIDC) for authentication via Replit

**Design Patterns:**
- RESTful API architecture with route handlers in `server/routes.ts`
- Storage abstraction layer (`server/storage.ts`) separating business logic from data access
- Middleware-based authentication using Passport.js with OIDC strategy
- Session management with PostgreSQL session store
- Request/response logging middleware for debugging

**Authentication Flow:**
- OIDC integration with Replit for secure user authentication
- Session-based authentication with HTTP-only secure cookies
- Session persistence in PostgreSQL for scalability
- Protected API endpoints requiring authentication via `isAuthenticated` middleware

### Data Storage

**Database Schema (PostgreSQL via Drizzle ORM):**

1. **Sessions Table:** Stores user session data for authentication persistence
2. **Users Table:** Stores user profile information (id, email, name, profile image)
3. **Students Table:** Student records linked to users
4. **Subjects Table:** Subject/course information linked to users
5. **Attendance Records Table:** Weekly attendance records with soft delete support
6. **Attendance Entries Table:** Individual attendance entries linking students, subjects, and records
7. **User Settings Table:** Stores user preferences (UI customization, clock format, notifications)

**Key Design Decisions:**
- Soft delete pattern for attendance records (deletedAt timestamp) allowing recovery from trash
- Automatic cleanup of old deleted records (30-day retention)
- User-scoped data isolation using foreign key relationships
- Timestamps for creation and update tracking
- JSONB fields for flexible settings storage

### External Dependencies

**Third-Party Services:**
- **Neon Database:** Serverless PostgreSQL hosting with WebSocket support
- **Replit Auth (OIDC):** Authentication provider for secure user login
- **Replit Development Tools:** Cartographer and dev banner plugins for Replit environment

**Key Libraries:**
- **Drizzle ORM:** Type-safe database queries and migrations
- **Passport.js:** Authentication middleware framework
- **Connect-pg-simple:** PostgreSQL session store for Express
- **React Hook Form + Zod:** Form validation and schema validation
- **date-fns:** Date manipulation and formatting
- **Radix UI:** Accessible component primitives
- **Tailwind CSS:** Utility-first CSS framework

**Build & Development:**
- **esbuild:** Fast bundling for production server code
- **tsx:** TypeScript execution for development
- **Vite:** Frontend build tool with HMR support
- **PostCSS & Autoprefixer:** CSS processing

**API Structure:**
- `/api/auth/*` - Authentication endpoints (login, logout, user info)
- `/api/students` - Student CRUD operations
- `/api/subjects` - Subject CRUD operations
- `/api/attendance-records` - Attendance record management
- `/api/attendance-records/:id/entries` - Attendance entry operations
- `/api/trash/*` - Soft-deleted record management
- `/api/user-settings` - User preferences management