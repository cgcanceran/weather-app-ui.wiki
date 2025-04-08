# DSVS Portal - Developer Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Development Setup](#development-setup)
3. [Architecture](#architecture)
4. [Core Features](#core-features)
5. [Implementation Guide](#implementation-guide)
6. [Testing & Quality Assurance](#testing--quality-assurance)
7. [Deployment](#deployment)
8. [Maintenance](#maintenance)

## Project Overview

### Technology Stack
- **Frontend Framework**: Next.js 14
- **UI Framework**: Refine 4.x
- **Component Library**: Mantine UI 5.x
- **Styling**: TailwindCSS + SASS
- **State Management**: React Context
- **Authentication**: NextAuth.js + Keycloak
- **Data Visualization**: Recharts + Chart.js
- **Type Safety**: TypeScript 5.x

### Project Structure
src/
├── app/ # Next.js app directory
│ ├── (authenticated)/ # Protected routes
│ │ ├── dashboard/ # Dashboard views
│ │ ├── manage/ # Management interfaces
│ │ ├── reports/ # Reporting features
│ │ └── account/ # User management
│ ├── api/ # API routes
│ └── login/ # Auth pages
├── components/ # Reusable UI components
├── containers/ # Complex component compositions
├── contexts/ # State management
├── hooks/ # Custom React hooks
└── utils/ # Utility functions

## Development Setup

### Prerequisites
- Node.js >= 20.0.0
- Yarn package manager
- Docker (for containerized development)
- Git

### Local Development Setup
1. **Clone Repository**
   ```bash
   git clone [repository-url]
   cd dsvs-portal
   ```

2. **Install Dependencies**
   ```bash
   yarn install
   ```

3. **Environment Configuration**
   ```bash
   cp .env.example .env.local
   ```
   Required environment variables:
   ```env
   KEYCLOAK_CLIENT_ID=dsvs
   KEYCLOAK_CLIENT_SECRET=your-secret
   KEYCLOAK_AUTH_BASE_URL=https://deviam.sec.gov.ph:8443
   KEYCLOAK_REALM_NAME=SEC-Employees
   NEXTAUTH_SECRET=your-secret
   NEXT_PUBLIC_KEYCLOAK_ISSUER=https://deviam.sec.gov.ph:8443/realms/SEC-Employees
   NODE_TLS_REJECT_UNAUTHORIZED=0
   NEXTAUTH_URL=http://localhost:3000
   APP_SERVER_BASE_URL=http://localhost:8444/v1/admin
   TOKEN_REFRESH_BUFFER=180
   ```

4. **Start Development Server**
   ```bash
   yarn dev
   ```

### Available Scripts
- `yarn dev` - Start development server
- `yarn build` - Build for production
- `yarn start` - Start production server
- `yarn lint` - Run linting and type checking
- `yarn format` - Format code using Prettier

## Architecture

### Component Architecture
```mermaid
graph TB
    subgraph Pages["Application Pages"]
        Dashboard[Dashboard]
        Reports[Reports]
        Admin[Admin Panel]
        Account[Account Management]
    end

    subgraph Components["UI Components"]
        UI[Base Components]
        Tables[Data Tables]
        Charts[Charts]
        Forms[Forms]
    end

    subgraph State["State Management"]
        Context[React Context]
        Hooks[Custom Hooks]
        API[API Client]
    end

    Pages --> Components
    Components --> State
    State --> API
```

### Data Flow
```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Auth
    participant API
    participant Services

    User->>UI: Access Portal
    UI->>Auth: Check Authentication
    Auth->>Keycloak: Validate Session
    Keycloak-->>Auth: Session Valid
    Auth-->>UI: Authorized
    UI->>API: Request Data
    API->>Services: Process Request
    Services-->>API: Service Response
    API-->>UI: Formatted Response
    UI-->>User: Display Data
```

## Core Features

### 1. Dashboard Implementation
```typescript
// src/app/(authenticated)/dashboard/page.tsx
'use client';
import WelcomeBanner from '@components/WelcomeBanner';
import DashboardTabs from '@containers/Tabs/DashboardTabs';
import { withFiltersProvider, useRecordFilters } from '@contexts/RecordFilterContext';

const DEFAULT_DATE_FILTER = {
  startDate: new Date(new Date().getFullYear(), new Date().getMonth(), 1),
  endDate: new Date(),
};

function DashboardPage() {
  const { filters, setFilters } = useRecordFilters();

  useEffect(() => {
    setFilters({
      ...DEFAULT_DATE_FILTER,
      showAs: filters.showAs || 'daily',
    });
  }, [setFilters]);

  return (
    <Container fluid>
      <WelcomeBanner />
      <DashboardTabs />
    </Container>
  );
}
```

### 2. Dashboard Tabs
```typescript
// src/containers/Tabs/DashboardTabs/index.tsx
const DashboardTabs: React.FC = () => {
  const theme = useMantineTheme();
  const isMobile = useMediaQuery(`(max-width: ${theme.breakpoints.md}px)`);

  const tabs: TabsProps['tabs'] = [
    {
      value: 'Transactions',
      label: 'Transactions',
      icon: <IconArrowsExchange size={16} />,
      content: <DSVSTransactions />,
    },
    {
      value: 'users',
      label: 'Users',
      icon: <IconUser size={16} />,
      content: <DSVSUsers />,
    },
  ];

  return (
    <Tabs
      tabs={tabs}
      tabListProps={{
        className: `sticky top-0 ${isMobile ? 'mb-8' : 'mr-8'}`,
      }}
      tabsProps={{
        orientation: isMobile ? 'horizontal' : 'vertical',
        className: 'pt-6',
        defaultValue: tabs[0].value,
      }}
    />
  );
};
```

### 3. State Management
```typescript
// src/contexts/RecordFilterContext/index.tsx
export const RecordFilterContext = createContext<RecordFilterContextType>({
  filters: {},
  setFilters: () => {},
});

export const withFiltersProvider = (Component: React.ComponentType) => {
  return function WrappedComponent(props: any) {
    const [filters, setFilters] = useState({});
    return (
      <RecordFilterContext.Provider value={{ filters, setFilters }}>
        <Component {...props} />
      </RecordFilterContext.Provider>
    );
  };
};
```

## Implementation Guide

### 1. Creating New Components
```typescript
// Template for new component
interface ComponentProps {
  // Props interface
}

const Component: React.FC<ComponentProps> = ({ prop1, prop2 }) => {
  // Component implementation
  return (
    // JSX
  );
};

export default Component;
```

### 2. Adding New Routes
```typescript
// src/app/(authenticated)/new-feature/page.tsx
'use client';

import { Container } from '@mantine/core';

export default function NewFeaturePage() {
  return (
    <Container fluid>
      {/* Page content */}
    </Container>
  );
}
```

### 3. API Integration
```typescript
// src/utils/api-client.ts
import axios from 'axios';

export const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Custom hook for data fetching
export const useData = <T>(resource: string, params?: any) => {
  const { data, isLoading, error } = useQuery({
    queryKey: [resource, params],
    queryFn: () => apiClient.get(`/${resource}`, { params }),
  });

  return {
    data: data?.data,
    isLoading,
    error,
  };
};
```

## Testing & Quality Assurance

### 1. Unit Testing
```typescript
// src/components/__tests__/Component.test.tsx
import { render, screen } from '@testing-library/react';
import Component from '../Component';

describe('Component', () => {
  it('renders correctly', () => {
    render(<Component prop1="value" />);
    expect(screen.getByText('Expected Text')).toBeInTheDocument();
  });
});
```

### 2. Code Quality Tools
- ESLint for code linting
- Prettier for code formatting
- TypeScript for type checking
- Husky for pre-commit hooks

## Deployment

### 1. Docker Deployment
```dockerfile
# Dockerfile
FROM node:20-alpine AS base
WORKDIR /app/refine

# Dependencies
FROM base AS deps
COPY package.json yarn.lock ./
RUN yarn --frozen-lockfile

# Builder
FROM base AS builder
COPY --from=deps /app/refine/node_modules ./node_modules
COPY . .
RUN yarn build

# Runner
FROM base AS runner
COPY --from=builder /app/refine/.next/standalone ./
COPY --from=builder /app/refine/.next/static ./.next/static
EXPOSE 443
CMD ["node", "server.js"]
```

### 2. Environment Configuration
```env
# .env.production
NEXT_PUBLIC_API_URL=https://api.production.com
KEYCLOAK_CLIENT_ID=your-client-id
KEYCLOAK_CLIENT_SECRET=your-client-secret
KEYCLOAK_ISSUER=https://auth.production.com/realms/your-realm
```

## Maintenance

### 1. Regular Tasks
- Update dependencies weekly
- Monitor security alerts
- Review performance metrics
- Update documentation

### 2. Troubleshooting Guide
```bash
# Memory Issues
NODE_OPTIONS=--max_old_space_size=4096 yarn dev

# Build Failures
rm -rf .next
rm -rf node_modules
yarn cache clean
yarn install

# Type Errors
yarn type-check
```