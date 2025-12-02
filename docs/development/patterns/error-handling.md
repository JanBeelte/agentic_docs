# Error Handling Pattern

This document describes the error handling patterns and conventions used throughout the TypeScript/React application.

## Error Types

### Application Errors (Backend)

#### ValidationError
- **When**: Input validation fails
- **HTTP Status**: 400 Bad Request
- **Usage**: When Zod schema validation fails or business rule validation fails

```typescript
export class ValidationError extends Error {
  constructor(
    message: string,
    public errors: Record<string, string[]> = {}
  ) {
    super(message);
    this.name = 'ValidationError';
  }
}

// Usage
if (!email.includes('@')) {
  throw new ValidationError('Invalid email format', {
    email: ['Email must be a valid email address'],
  });
}
```

#### NotFoundError
- **When**: Requested resource doesn't exist
- **HTTP Status**: 404 Not Found
- **Usage**: When entity is not found in database

```typescript
export class NotFoundError extends Error {
  constructor(resource: string, identifier: string) {
    super(`${resource} with id ${identifier} not found`);
    this.name = 'NotFoundError';
  }
}
```

#### UnauthorizedError
- **When**: User is not authenticated
- **HTTP Status**: 401 Unauthorized
- **Usage**: When JWT token is missing or invalid

```typescript
export class UnauthorizedError extends Error {
  constructor(message: string = 'Authentication required') {
    super(message);
    this.name = 'UnauthorizedError';
  }
}
```

#### ForbiddenError
- **When**: User lacks permission for action
- **HTTP Status**: 403 Forbidden
- **Usage**: When user doesn't have required role/permission

```typescript
export class ForbiddenError extends Error {
  constructor(message: string = 'Insufficient permissions') {
    super(message);
    this.name = 'ForbiddenError';
  }
}
```

### System Errors

#### NetworkError (Frontend)
- **When**: API request fails due to network issues
- **Usage**: Handle fetch/axios errors

```typescript
export class NetworkError extends Error {
  constructor(
    message: string,
    public statusCode?: number,
    public originalError?: Error
  ) {
    super(message);
    this.name = 'NetworkError';
  }
}
```

#### ServerError
- **When**: Unexpected server error occurs
- **HTTP Status**: 500 Internal Server Error
- **Usage**: Catch-all for unexpected errors

```typescript
export class ServerError extends Error {
  constructor(message: string = 'Internal server error', public originalError?: Error) {
    super(message);
    this.name = 'ServerError';
  }
}
```

## Error Handling Strategy

### Backend Error Handling

#### Express Error Middleware

```typescript
// Error middleware (must be last)
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  logger.error('Error occurred', {
    error: err.message,
    stack: err.stack,
    path: req.path,
    method: req.method,
  });

  if (err instanceof ValidationError) {
    return res.status(400).json({
      error: 'Validation failed',
      message: err.message,
      errors: err.errors,
    });
  }

  if (err instanceof NotFoundError) {
    return res.status(404).json({
      error: 'Not found',
      message: err.message,
    });
  }

  if (err instanceof UnauthorizedError) {
    return res.status(401).json({
      error: 'Unauthorized',
      message: err.message,
    });
  }

  if (err instanceof ForbiddenError) {
    return res.status(403).json({
      error: 'Forbidden',
      message: err.message,
    });
  }

  // Default to 500
  res.status(500).json({
    error: 'Internal server error',
    message: process.env.NODE_ENV === 'development' ? err.message : 'Something went wrong',
  });
});
```

#### Controller Error Handling

```typescript
export const getUserController = async (req: Request, res: Response, next: NextFunction) => {
  try {
    const { id } = req.params;
    const user = await userService.getUserById(id);
    
    if (!user) {
      throw new NotFoundError('User', id);
    }
    
    res.json(user);
  } catch (error) {
    next(error); // Pass to error middleware
  }
};
```

### Frontend Error Handling

#### API Client Error Handling

```typescript
// apiClient.ts
import axios, { AxiosError } from 'axios';

export class ApiError extends Error {
  constructor(
    message: string,
    public statusCode: number,
    public data?: any
  ) {
    super(message);
    this.name = 'ApiError';
  }
}

const apiClient = axios.create({
  baseURL: process.env.REACT_APP_API_URL,
});

// Response interceptor for error handling
apiClient.interceptors.response.use(
  (response) => response,
  (error: AxiosError) => {
    if (error.response) {
      // Server responded with error status
      throw new ApiError(
        error.response.data?.message || 'An error occurred',
        error.response.status,
        error.response.data
      );
    } else if (error.request) {
      // Request made but no response
      throw new NetworkError('Network error. Please check your connection.');
    } else {
      // Something else happened
      throw new Error('An unexpected error occurred');
    }
  }
);

export default apiClient;
```

#### React Error Boundaries

```typescript
// ErrorBoundary.tsx
import React, { Component, ErrorInfo, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<Props, State> {
  public state: State = {
    hasError: false,
    error: null,
  };

  public static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  public componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('ErrorBoundary caught an error:', error, errorInfo);
    // Log to error tracking service
  }

  public render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="error-boundary">
          <h2>Something went wrong</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false, error: null })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

#### Custom Hook for Error Handling

```typescript
// useErrorHandler.ts
import { useState, useCallback } from 'react';

export const useErrorHandler = () => {
  const [error, setError] = useState<Error | null>(null);

  const handleError = useCallback((err: Error) => {
    setError(err);
    // Log error
    console.error('Error:', err);
  }, []);

  const clearError = useCallback(() => {
    setError(null);
  }, []);

  return { error, handleError, clearError };
};

// Usage in component
const MyComponent = () => {
  const { error, handleError, clearError } = useErrorHandler();

  const fetchData = async () => {
    try {
      await apiClient.get('/data');
    } catch (err) {
      handleError(err as Error);
    }
  };

  if (error) {
    return (
      <div>
        <p>Error: {error.message}</p>
        <button onClick={clearError}>Dismiss</button>
      </div>
    );
  }

  return <div>Content</div>;
};
```

## Error Recovery

### Retry Logic

```typescript
// retry.ts
export async function retry<T>(
  fn: () => Promise<T>,
  maxAttempts: number = 3,
  delay: number = 1000
): Promise<T> {
  let lastError: Error;

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error as Error;
      if (attempt < maxAttempts) {
        await new Promise(resolve => setTimeout(resolve, delay * attempt));
      }
    }
  }

  throw lastError!;
}

// Usage
const data = await retry(() => apiClient.get('/data'));
```

### Fallback Values

```typescript
const fetchUser = async (id: string): Promise<User | null> => {
  try {
    return await userService.getUserById(id);
  } catch (error) {
    if (error instanceof NotFoundError) {
      return null; // Return null instead of throwing
    }
    throw error; // Re-throw unexpected errors
  }
};
```

## User-Facing Error Messages

### Message Guidelines

- **Be Clear**: Use plain language, avoid technical jargon
- **Be Helpful**: Suggest what the user can do
- **Be Concise**: Keep messages short and to the point
- **Be Consistent**: Use consistent tone and format

### Error Message Mapping

```typescript
// errorMessages.ts
export const getErrorMessage = (error: Error): string => {
  if (error instanceof ValidationError) {
    return 'Please check your input and try again.';
  }

  if (error instanceof NotFoundError) {
    return 'The requested item could not be found.';
  }

  if (error instanceof UnauthorizedError) {
    return 'Please log in to continue.';
  }

  if (error instanceof ForbiddenError) {
    return 'You do not have permission to perform this action.';
  }

  if (error instanceof NetworkError) {
    return 'Network error. Please check your connection and try again.';
  }

  return 'An unexpected error occurred. Please try again later.';
};
```

### Error Display Component

```typescript
// ErrorMessage.tsx
interface ErrorMessageProps {
  error: Error | null;
  onDismiss?: () => void;
}

export const ErrorMessage: React.FC<ErrorMessageProps> = ({ error, onDismiss }) => {
  if (!error) return null;

  return (
    <div className="error-message" role="alert">
      <p>{getErrorMessage(error)}</p>
      {onDismiss && (
        <button onClick={onDismiss} aria-label="Dismiss error">
          ×
        </button>
      )}
    </div>
  );
};
```

## Logging Errors

### Backend Logging

```typescript
import winston from 'winston';

const logger = winston.createLogger({
  level: 'error',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log' }),
  ],
});

// Log error with context
logger.error('Error occurred', {
  error: err.message,
  stack: err.stack,
  userId: req.user?.id,
  path: req.path,
  method: req.method,
  body: req.body,
});
```

### Frontend Error Tracking

```typescript
// errorTracking.ts
export const trackError = (error: Error, context?: Record<string, any>) => {
  // Send to error tracking service (e.g., Sentry)
  console.error('Error tracked:', error, context);
  
  // In production, send to error tracking service
  if (process.env.NODE_ENV === 'production') {
    // Sentry.captureException(error, { extra: context });
  }
};
```

## For AI Agents

When handling errors:
- Use appropriate error types (ValidationError, NotFoundError, etc.)
- Create custom error classes that extend Error
- Provide clear, user-friendly error messages
- Log errors with sufficient context (user ID, request path, etc.)
- Implement error boundaries in React for component errors
- Use try-catch blocks appropriately (don't catch errors you can't handle)
- Re-throw errors that should be handled at a higher level
- Map backend errors to user-friendly frontend messages
- Implement retry logic for transient errors
- Use error tracking services in production
- Never expose sensitive information in error messages
- Handle async errors properly (use async/await or .catch())

