# DSVS Portal Documentation

Welcome to the DSVS Portal documentation. This wiki provides comprehensive information about the application's architecture, features, and development guidelines.

### Key Highlights
- 🔐 Secure authentication with Keycloak integration
- 📊 Advanced reporting and analytics
- 👥 User management and activity tracking
- 🔄 Real-time data visualization
- 🛠 Modern tech stack with TypeScript

## Technology Stack
- **Frontend Framework**: Next.js 14 with React 18
- **UI Framework**: Mantine UI (v5)
- **State Management**: Refine framework
- **Styling**: Tailwind CSS with SASS
- **Authentication**: NextAuth.js with Keycloak integration
- **TypeScript** for type safety

## Application Architecture
- Built using the Refine framework for admin panels and B2B applications
- Follows modern Next.js app directory structure
- Component-based architecture with clear separation of concerns

### System Architecture Diagram
<img src="https://github.com/user-attachments/assets/f3e6a10a-0e95-4d06-81e3-c23a3906ca11" width="400" />

### Component Structure Diagram
<img src="https://github.com/user-attachments/assets/8cfae9af-f367-435b-9f63-54f8dff14f0c" width="400" />

### Authentication Flow Diagram
<img src="https://github.com/user-attachments/assets/cf518fc4-d664-416e-9fb2-2e7e8dbd2394" width="600" />

## Core Features

### 1. Authentication & Authorization
- Keycloak integration
- Role-based access control
- Secure session management

### 2. Reporting System
- User reports
- Blockchain reports
- ESAP reports
- User activity tracking

### 3. Administrative Features
- User management
- Role management

### 4. Data Visualization
- Interactive charts
- Real-time updates
- Custom dashboards

## Module Details

### User Management
- User creation and management
- Role assignment
- Permission control

### Reporting
- Custom report generation
- Data export
- Analytics dashboard

### Activity Tracking
- User activity logs
- System audit trails
- Performance metrics

## Project Structure

<pre> ``` 
src/
├── app/ # Next.js app router pages and API routes
├── components/ # Reusable UI components
├── api/ # API integration layer
├── hooks/ # Custom React hooks
├── utils/ # Utility functions
├── contexts/ # React context providers
├── interfaces/ # TypeScript interfaces
├── providers/ # Service providers
├── styles/ # Global styles
└── themes/ # Theme configuration
 ``` </pre>

## Development Setup
- Uses Yarn as package manager
- Development tools:
  - ESLint for code linting
  - Prettier for code formatting
  - Husky for git hooks
  - TypeScript for type checking
- Docker support for containerization

## Environment Configuration
- Uses environment variables for configuration
- Supports different environments (local, production)
- Includes Docker configuration for containerized deployment

## Security Features
- Keycloak integration for authentication
- Role-based access control
- Secure API endpoints
- Environment variable management

## Development Workflow
- Development server: `yarn dev`
- Production build: `yarn build`
- Production server: `yarn start`
- Code quality tools: ESLint, Prettier, TypeScript
- Git hooks for code quality checks