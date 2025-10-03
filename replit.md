# Cybaem Tech - Corporate Website

## Overview
This is the official corporate website for Cybaem Tech, a technology solutions company. The website is built with React, TypeScript, and Vite, featuring a modern UI with Tailwind CSS and shadcn/ui components.

## Project Structure
- **Frontend**: React 18 + TypeScript + Vite
- **UI Framework**: Tailwind CSS + shadcn/ui components
- **Routing**: React Router DOM
- **Forms**: React Hook Form with Zod validation
- **State Management**: TanStack Query (React Query)

## Recent Changes (October 3, 2025)
- **Fresh GitHub Clone Import**: Successfully set up fresh clone from GitHub repository
- **Dependencies**: Installed all npm dependencies (475 packages)
- **Vite Configuration**: Pre-configured to bind to 0.0.0.0:5000 with `allowedHosts: true` for Replit proxy compatibility
- **Backend Note**: contact-backend.js exists for email functionality but requires SMTP configuration via environment variables
- **Workflow**: "Frontend" workflow successfully configured and running `npm run dev` on port 5000
- **Deployment**: Configured autoscale deployment with build (`npm run build`) and run (`npx vite preview --host 0.0.0.0 --port 5000`) commands
- **Testing**: Verified website loads correctly through Replit proxy with full functionality - homepage displays properly with navigation, hero section, and all UI elements
- **UI Updates**:
  - Modified hero title "Innovate. Secure. Scale." to display "Secure" in white color
  - Reduced size of stats cards (100+ Projects, etc.) for less prominence
  - Redesigned "Why Choose Us" section: removed upward card movement, added icon scale/rotate animations on hover
  - Added professional Client Testimonials section with executive design, dark theme, star ratings
  - Added Latest Insights section after Client Testimonials showcasing blog posts with category badges, dates, and professional card design

## Development Setup
The project runs on port 5000 in development mode. The Vite dev server is configured to work with Replit's proxy system.

### Commands
- `npm run dev` - Start development server on port 5000
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Key Features
- Multi-page application with routing
- Contact form with captcha validation
- Blog section
- Service pages (Cloud Solutions, Cybersecurity, AI/Data Analytics, etc.)
- Industries section
- Careers and company information pages
- SEO optimized with React Helmet
- Responsive design

## Technical Details
- The contact form currently submits to an external PHP endpoint at cybaemtech.com
- Backend contact service (contact-backend.js) available but not currently used - configured with environment variables for security
- Uses Google Analytics integration
- Implements React Helmet for SEO
- Features animated backgrounds and modern UI components
- Dark theme with gradient backgrounds

## Deployment
The project is configured for Replit deployment using:
- Build command: `npm run build`
- Run command: `npx vite preview --host 0.0.0.0 --port 5000`
- Deployment target: autoscale (stateless web application)
