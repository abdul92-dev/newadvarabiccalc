# Overview

This project is an Arabic Age Calculator web application that provides accurate age calculations using both Gregorian and Hijri calendar systems. Built specifically for Arabic-speaking users, the application features a modern, RTL-optimized interface with comprehensive age calculation tools, milestone tracking, and upcoming birthday predictions. The app is designed as a Progressive Web App (PWA) with offline capabilities and supports multiple accuracy modes for Hijri calendar calculations including Umm al-Qura (Saudi Arabia's official calendar).

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The application uses a modern React-based frontend architecture:
- **Framework**: React 18 with TypeScript and Vite for fast development and building
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: Custom hooks (useCalculatorState) for calculator logic and React Query for server state management
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent design system
- **Internationalization**: Custom translation system supporting Arabic (default) and English
- **Animation**: Framer Motion for micro-interactions and transitions
- **Date Handling**: Day.js with timezone and duration plugins for accurate date calculations

## Component Structure
- **Layout Components**: Header with language/numeral toggles, sticky action bar for mobile
- **Calculator Components**: Step-by-step wizard interface with Gregorian/Hijri date pickers
- **Display Components**: Age result cards, milestones section, upcoming birthdays list
- **UI Components**: Complete shadcn/ui component library with Arabic typography support

## PWA Features
- **Manifest**: Complete PWA manifest with Arabic metadata and app icons
- **Service Worker**: Caching strategy for offline functionality and static asset caching
- **Installability**: Native app-like experience on mobile and desktop platforms

## Calendar System Integration
- **Gregorian Calendar**: Native JavaScript Date API with Day.js enhancements
- **Hijri Calendar**: Custom converter with three accuracy modes:
  - Umm al-Qura (Saudi official calendar)
  - Islamic Civil (algorithmic calculation)
  - Local Sighting (±1 day adjustment)

## Accessibility & Localization
- **RTL Support**: Full right-to-left layout support with CSS logical properties
- **Numeral Systems**: Toggle between Western (123) and Arabic-Indic (١٢٣) numerals
- **Typography**: Custom Arabic font integration (Cairo) with Latin fallbacks
- **SEO Optimization**: Complete meta tags, structured data, and Open Graph support

## Backend Architecture
The backend uses a minimal Express.js setup:
- **Framework**: Express.js with TypeScript
- **Development**: Vite integration for hot module replacement during development
- **Routing**: Placeholder API routes structure (currently unused as app is frontend-only)
- **Storage**: In-memory storage interface with database schema ready for future expansion

## Data Storage
- **Schema**: Drizzle ORM with PostgreSQL schema definition for user management
- **Configuration**: Production-ready Drizzle configuration pointing to PostgreSQL
- **Current State**: App operates as frontend-only with localStorage for user preferences

# External Dependencies

## Core Framework Dependencies
- **@tanstack/react-query**: Server state management and data fetching
- **wouter**: Lightweight routing library for React applications
- **dayjs**: Modern date manipulation library with timezone support

## UI and Design Dependencies
- **@radix-ui/react-***: Comprehensive accessible UI primitives for all interactive components
- **tailwindcss**: Utility-first CSS framework with custom Arabic design tokens
- **lucide-react**: Consistent icon library with Arabic-appropriate icons
- **class-variance-authority**: Type-safe CSS class composition utility
- **framer-motion**: Animation library for smooth micro-interactions

## Development and Build Dependencies
- **vite**: Fast build tool and development server
- **typescript**: Type safety and enhanced development experience
- **@replit/vite-plugin-***: Replit-specific plugins for error handling and debugging

## Database and Schema Dependencies
- **drizzle-orm**: Type-safe ORM for PostgreSQL integration
- **@neondatabase/serverless**: Serverless PostgreSQL client for production deployment
- **drizzle-zod**: Schema validation integration with Zod

## Potential Future Integrations
- **PostgreSQL Database**: For user accounts, saved calculations, and sharing features
- **Calendar Export**: ICS file generation for birthday reminders
- **Social Sharing**: PNG/PDF generation for shareable age calculation results
- **Analytics**: Privacy-focused usage tracking for feature optimization