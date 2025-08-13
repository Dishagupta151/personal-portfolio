# Personal Portfolio Website

## Overview

This is a full-stack personal portfolio website for Disha Gupta, a Fresher. The application showcases a professional online presence with sections for personal information, projects, skills, and a contact form. Built as a single-page application with a modern tech stack, it features a clean, responsive design with smooth animations and professional styling.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript for type safety and modern development
- **Routing**: Wouter for lightweight client-side routing
- **UI Components**: Shadcn/ui component library built on Radix UI primitives for accessible, customizable components
- **Styling**: Tailwind CSS with custom design tokens and CSS variables for consistent theming
- **State Management**: TanStack React Query for server state management and API calls
- **Form Handling**: React Hook Form with Zod validation for type-safe form management
- **Animations**: CSS transitions and Intersection Observer API for scroll-based animations

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript for full-stack type safety
- **API Design**: RESTful API endpoints with structured error handling
- **Data Validation**: Zod schemas for request/response validation
- **Storage Layer**: Abstracted storage interface supporting both in-memory and database implementations
- **Middleware**: Custom logging, JSON parsing, and error handling middleware

### Data Storage
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Schema Management**: Drizzle migrations for database version control
- **Connection**: Neon serverless PostgreSQL for cloud deployment
- **Fallback Storage**: In-memory storage implementation for development/testing

### Build System & Development
- **Bundler**: Vite for fast development and optimized production builds
- **Development Server**: Custom Express server with Vite integration for SSR-ready development
- **TypeScript**: Strict configuration with path mapping for clean imports
- **Code Quality**: ESBuild for fast production builds

## External Dependencies

### Database & Storage
- **Neon Database**: Serverless PostgreSQL hosting
- **Drizzle ORM**: Type-safe database toolkit with PostgreSQL dialect
- **Connect-pg-simple**: PostgreSQL session store (configured but not actively used)

### UI & Styling
- **Radix UI**: Comprehensive set of accessible, unstyled UI primitives
- **Tailwind CSS**: Utility-first CSS framework with custom configuration
- **Lucide React**: Modern icon library for consistent iconography
- **React Icons**: Additional icon sets including social media icons
- **Embla Carousel**: Touch-friendly carousel component

### Development & Build Tools
- **Replit Integration**: Development environment integration with error overlay and cartographer
- **PostCSS**: CSS processing with autoprefixer
- **Date-fns**: Modern date utility library
- **Class Variance Authority**: Utility for creating variant-based component APIs

### Validation & Forms
- **Zod**: TypeScript-first schema validation
- **React Hook Form**: Performant forms with minimal re-renders
- **Hookform Resolvers**: Integration between React Hook Form and Zod

The architecture follows modern full-stack development patterns with clear separation between frontend and backend concerns, type safety throughout the application, and a scalable component-based structure.