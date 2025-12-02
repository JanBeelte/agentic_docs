# Monitoring and Observability

This document describes the monitoring, logging, and observability strategy for the TypeScript/React application.

## Monitoring Tools

- **Application Monitoring**: Datadog or New Relic
- **Error Tracking**: Sentry
- **Performance Monitoring**: Lighthouse CI, Web Vitals
- **Logging**: Winston (backend), console + Sentry (frontend)
- **Uptime Monitoring**: Pingdom or UptimeRobot

## Key Metrics

### Application Metrics (Backend)

- **Response Time**: P50 < 200ms, P95 < 500ms, P99 < 1000ms
- **Error Rate**: < 0.1% of requests
- **Request Rate**: Requests per second
- **Database Query Time**: < 100ms average
- **Memory Usage**: < 80% of allocated
- **CPU Usage**: < 70% average

### Application Metrics (Frontend)

- **First Contentful Paint (FCP)**: < 1.8s
- **Largest Contentful Paint (LCP)**: < 2.5s
- **Time to Interactive (TTI)**: < 3.8s
- **Cumulative Layout Shift (CLS)**: < 0.1
- **First Input Delay (FID)**: < 100ms
- **Error Rate**: < 0.1% of page loads

### Business Metrics

- **User Registrations**: Daily active registrations
- **Active Users**: Daily/Monthly active users
- **API Usage**: Requests per user
- **Feature Adoption**: Usage of new features
- **Conversion Rate**: Sign-up to paid conversion

## Logging Strategy

### Log Levels

- **ERROR**: Unexpected errors that require attention
  ```typescript
  logger.error('Failed to create user', {
    error: err.message,
    userId: user.id,
    stack: err.stack,
  });
  ```

- **WARN**: Warning conditions that don't stop execution
  ```typescript
  logger.warn('Rate limit approaching', {
    userId: user.id,
    requests: requestCount,
  });
  ```

- **INFO**: Informational messages about application flow
  ```typescript
  logger.info('User logged in', {
    userId: user.id,
    email: user.email,
  });
  ```

- **DEBUG**: Detailed information for debugging (development only)
  ```typescript
  logger.debug('Processing request', {
    method: req.method,
    path: req.path,
    body: req.body,
  });
  ```

### Log Format

Structured JSON logging:

```typescript
// Backend logging with Winston
import winston from 'winston';

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: { service: 'api' },
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
});

// Log example
logger.info('Request processed', {
  method: 'POST',
  path: '/api/users',
  statusCode: 201,
  duration: 45,
  userId: '123',
  timestamp: new Date().toISOString(),
});
```

### Frontend Logging

```typescript
// Frontend logging utility
export const logger = {
  error: (message: string, context?: Record<string, any>) => {
    console.error(message, context);
    // Send to Sentry in production
    if (process.env.NODE_ENV === 'production') {
      Sentry.captureException(new Error(message), { extra: context });
    }
  },
  
  warn: (message: string, context?: Record<string, any>) => {
    console.warn(message, context);
  },
  
  info: (message: string, context?: Record<string, any>) => {
    console.log(message, context);
  },
  
  debug: (message: string, context?: Record<string, any>) => {
    if (process.env.NODE_ENV === 'development') {
      console.debug(message, context);
    }
  },
};
```

## Error Tracking

### Sentry Integration

```typescript
// Backend error tracking
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1, // 10% of transactions
});

// Capture exception
try {
  // Risky operation
} catch (error) {
  Sentry.captureException(error, {
    tags: { component: 'user-service' },
    extra: { userId: user.id },
  });
  throw error;
}
```

```typescript
// Frontend error tracking
import * as Sentry from '@sentry/react';

Sentry.init({
  dsn: process.env.REACT_APP_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  integrations: [
    new Sentry.BrowserTracing(),
  ],
  tracesSampleRate: 0.1,
});

// Capture React errors
<Sentry.ErrorBoundary fallback={ErrorFallback}>
  <App />
</Sentry.ErrorBoundary>
```

## Alerting

### Critical Alerts

Triggered when:
- Error rate > 1% for 5 minutes
- Response time P95 > 2000ms for 5 minutes
- Database connection failures
- Application crashes
- 5xx errors > 10/minute

**Alert Channels**: 
- PagerDuty (on-call rotation)
- Slack #alerts channel
- Email to team

### Warning Alerts

Triggered when:
- Error rate > 0.5% for 10 minutes
- Response time P95 > 1000ms for 10 minutes
- Memory usage > 85%
- Disk usage > 80%

**Alert Channels**:
- Slack #alerts channel
- Email to team

### Alert Examples

```yaml
# Datadog alert configuration
- name: High Error Rate
  type: error_rate
  threshold: 1%
  duration: 5m
  notify:
    - pagerduty
    - slack

- name: Slow Response Time
  type: response_time
  threshold: 2000ms (P95)
  duration: 5m
  notify:
    - slack
```

## Dashboards

### Application Dashboard

- **Request Rate**: Requests per second over time
- **Error Rate**: Percentage of failed requests
- **Response Time**: P50, P95, P99 percentiles
- **Active Users**: Current active sessions
- **Database Performance**: Query time, connection pool usage
- **Server Resources**: CPU, memory, disk usage

### Frontend Dashboard

- **Web Vitals**: LCP, FID, CLS scores
- **Page Load Times**: By route
- **Error Rate**: JavaScript errors per page
- **API Error Rate**: Failed API calls
- **Bundle Size**: Over time

### Business Dashboard

- **User Growth**: Daily/Monthly active users
- **Feature Usage**: Adoption of new features
- **Conversion Funnel**: Sign-up to paid conversion
- **Retention**: User retention rates

## Performance Monitoring

### Backend Performance

```typescript
// Request timing middleware
export const timingMiddleware = (req: Request, res: Response, next: NextFunction) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    logger.info('Request completed', {
      method: req.method,
      path: req.path,
      statusCode: res.statusCode,
      duration,
    });
    
    // Send to monitoring service
    metrics.timing('http.request.duration', duration, {
      method: req.method,
      path: req.path,
      status: res.statusCode,
    });
  });
  
  next();
};
```

### Frontend Performance

```typescript
// Web Vitals tracking
import { onCLS, onFID, onLCP } from 'web-vitals';

function sendToAnalytics(metric: any) {
  // Send to analytics service
  analytics.track('web_vital', {
    name: metric.name,
    value: metric.value,
    id: metric.id,
  });
}

onCLS(sendToAnalytics);
onFID(sendToAnalytics);
onLCP(sendToAnalytics);
```

## Health Checks

### Backend Health Endpoint

```typescript
// GET /health
export const healthCheck = async (req: Request, res: Response) => {
  const checks = {
    status: 'ok',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    database: await checkDatabase(),
    memory: process.memoryUsage(),
  };

  const isHealthy = checks.database === 'connected';
  
  res.status(isHealthy ? 200 : 503).json(checks);
};
```

### Frontend Health Check

```typescript
// Check API health on app load
const checkHealth = async () => {
  try {
    const response = await fetch('/api/health');
    if (!response.ok) {
      // Show maintenance message
    }
  } catch (error) {
    // Handle offline state
  }
};
```

## For AI Agents

When implementing features:
- Add structured logging with appropriate log levels
- Include relevant context in log messages (userId, requestId, etc.)
- Use error tracking (Sentry) for exceptions
- Add performance metrics for critical operations
- Implement health checks for new services
- Follow logging format (structured JSON)
- Don't log sensitive information (passwords, tokens)
- Use correlation IDs to track requests across services
- Add monitoring for new API endpoints
- Track business metrics for new features
- Set up alerts for critical errors
- Document any custom metrics or dashboards

