# Overview

This is an Image to PDF converter web application built with a modern full-stack architecture. The application allows users to upload multiple image files (JPG, PNG, JPEG, WebP), edit them with built-in image editing tools, and convert them into a single PDF document. It features a clean, responsive UI with drag-and-drop functionality, comprehensive image editing capabilities, PDF customization options, and conversion tracking capabilities.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The frontend is built using React with TypeScript and follows a component-based architecture:

- **UI Framework**: React with TypeScript for type safety
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent design
- **State Management**: React hooks for local state management
- **File Handling**: React Dropzone for drag-and-drop file uploads
- **Image Editing**: Canvas-based image editor with crop, rotate, resize, brightness/contrast controls
- **PDF Generation**: jsPDF library for client-side PDF creation
- **Routing**: Wouter for lightweight client-side routing
- **Data Fetching**: TanStack React Query for server state management

The frontend uses a monorepo structure with shared types and utilities. Components are organized using the shadcn/ui pattern with reusable UI components in the `/components/ui` directory.

## Backend Architecture
The backend follows a simple Express.js REST API pattern:

- **Server Framework**: Express.js with TypeScript
- **Development Setup**: Vite for development server and HMR
- **Session Management**: Basic in-memory storage (production would use database)
- **API Design**: RESTful endpoints for conversion tracking and health checks

The server includes middleware for request logging and error handling, with a clean separation between routes and business logic.

## Data Storage
The application uses a flexible storage architecture:

- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Schema**: Simple schema with users and conversions tables
- **Development**: In-memory storage implementation for development/testing
- **Production**: Neon Database serverless PostgreSQL for production deployments

The storage layer uses an interface-based design allowing easy switching between storage implementations.

## Build and Development
- **Build Tool**: Vite for fast development and optimized production builds
- **Package Management**: npm with workspace configuration
- **TypeScript**: Shared TypeScript configuration across frontend and backend
- **Development**: Hot module replacement and automatic server restart

## Security and Performance
- **File Validation**: Client-side file type and size validation (10MB limit)
- **CORS**: Configured for cross-origin requests
- **Error Handling**: Comprehensive error handling with user-friendly messages
- **Performance**: Optimized images with lazy loading and responsive design

# External Dependencies

## Core Dependencies
- **@neondatabase/serverless**: Serverless PostgreSQL driver for Neon Database
- **drizzle-orm**: Type-safe ORM for database operations
- **drizzle-kit**: Database migration and schema management tool

## Frontend Libraries
- **@radix-ui/***: Headless UI components for accessible design system
- **@tanstack/react-query**: Server state management and caching
- **react-dropzone**: File upload with drag-and-drop functionality
- **jspdf**: Client-side PDF generation
- **wouter**: Lightweight client-side routing
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Type-safe CSS class variant management

## Development Tools
- **vite**: Build tool and development server
- **@vitejs/plugin-react**: React support for Vite
- **@replit/vite-plugin-***: Replit-specific development tools
- **typescript**: Type checking and compilation
- **tsx**: TypeScript execution for development

## UI and Styling
- **shadcn/ui**: Pre-built component library based on Radix UI
- **tailwindcss**: CSS framework for styling
- **lucide-react**: Icon library for consistent iconography
- **embla-carousel-react**: Carousel/slider components

The application is designed to be easily deployable on platforms like Vercel or Replit, with environment-based configuration for different deployment targets.