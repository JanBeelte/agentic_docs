# Testing Strategy

This document outlines the testing strategy for the TypeScript/React fullstack application.

## Testing Pyramid

```
        /\
       /  \  E2E Tests (5-10%)
      /____\
     /      \  Integration Tests (20-30%)
    /________\
   /          \  Unit Tests (60-70%)
  /____________\
```

## Test Types

### Unit Tests

- **Purpose**: Test individual functions, components, and utilities in isolation
- **Coverage Goal**: 80%+ for business logic, 70%+ overall
- **Tools**: 
  - Jest for test runner and assertions
  - React Testing Library for component testing
  - @testing-library/jest-dom for DOM matchers
- **Location**: 
  - `__tests__/` directories next to source files
  - `*.test.ts` or `*.test.tsx` files
  - `*.spec.ts` or `*.spec.tsx` files

#### Example Unit Test

```typescript
// utils/formatDate.test.ts
import { formatDate } from './formatDate';

describe('formatDate', () => {
  it('should format date correctly', () => {
    const date = new Date('2024-01-15');
    expect(formatDate(date)).toBe('Jan 15, 2024');
  });

  it('should handle invalid dates', () => {
    expect(() => formatDate(new Date('invalid'))).toThrow();
  });
});
```

#### Component Unit Test

```typescript
// components/Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('should render with text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('should call onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('should be disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>);
    expect(screen.getByText('Click me')).toBeDisabled();
  });
});
```

### Integration Tests

- **Purpose**: Test component interactions, API integration, and data flow
- **Coverage Goal**: 60%+ for critical flows
- **Tools**: 
  - Jest + React Testing Library
  - MSW (Mock Service Worker) for API mocking
  - Testing Library User Event for user interactions
- **Location**: `__tests__/integration/` or `*.integration.test.ts`

#### Example Integration Test

```typescript
// __tests__/integration/PostCreation.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { PostForm } from '../components/PostForm';
import { server } from '../mocks/server';
import { rest } from 'msw';

describe('Post Creation Flow', () => {
  it('should create a post successfully', async () => {
    server.use(
      rest.post('/api/posts', (req, res, ctx) => {
        return res(ctx.json({ id: '1', title: 'Test Post' }));
      })
    );

    render(<PostForm />);
    
    await userEvent.type(screen.getByLabelText('Title'), 'Test Post');
    await userEvent.type(screen.getByLabelText('Content'), 'Test content');
    await userEvent.click(screen.getByRole('button', { name: 'Submit' }));

    await waitFor(() => {
      expect(screen.getByText('Post created successfully')).toBeInTheDocument();
    });
  });
});
```

### End-to-End Tests

- **Purpose**: Test complete user flows across the entire application
- **Coverage Goal**: Critical user journeys only
- **Tools**: 
  - Playwright or Cypress
  - Test against staging environment
- **Location**: `e2e/` directory

#### Example E2E Test

```typescript
// e2e/post-creation.spec.ts
import { test, expect } from '@playwright/test';

test('user can create a post', async ({ page }) => {
  // Login
  await page.goto('/login');
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');

  // Navigate to create post
  await page.click('text=New Post');
  
  // Fill form
  await page.fill('[name="title"]', 'My First Post');
  await page.fill('[name="content"]', 'This is my first post content');
  
  // Submit
  await page.click('button[type="submit"]');

  // Verify success
  await expect(page.locator('text=Post created successfully')).toBeVisible();
  await expect(page).toHaveURL(/\/posts\/\d+/);
});
```

## Testing Practices

### AAA Pattern (Arrange-Act-Assert)

```typescript
it('should calculate total correctly', () => {
  // Arrange
  const items = [
    { price: 10, quantity: 2 },
    { price: 5, quantity: 3 },
  ];

  // Act
  const total = calculateTotal(items);

  // Assert
  expect(total).toBe(35);
});
```

### Test Isolation

- Each test should be independent
- Use `beforeEach`/`afterEach` for setup/teardown
- Don't rely on test execution order
- Clean up side effects

### Descriptive Test Names

```typescript
// Good
it('should return error when email is invalid', () => {});
it('should redirect to dashboard after successful login', () => {});

// Bad
it('should work', () => {});
it('test 1', () => {});
```

### Mocking Strategy

```typescript
// Mock external dependencies
jest.mock('../services/apiClient', () => ({
  apiClient: {
    get: jest.fn(),
    post: jest.fn(),
  },
}));

// Mock React hooks
jest.mock('../hooks/useAuth', () => ({
  useAuth: () => ({
    user: { id: '1', email: 'test@example.com' },
    login: jest.fn(),
    logout: jest.fn(),
  }),
}));
```

## Test Data Management

### Test Fixtures

```typescript
// __fixtures__/users.ts
export const mockUser: User = {
  id: '1',
  email: 'test@example.com',
  username: 'testuser',
  role: 'USER',
  createdAt: new Date('2024-01-01'),
  updatedAt: new Date('2024-01-01'),
};

export const mockAdmin: User = {
  ...mockUser,
  id: '2',
  role: 'ADMIN',
};
```

### MSW for API Mocking

```typescript
// mocks/handlers.ts
import { rest } from 'msw';

export const handlers = [
  rest.get('/api/users', (req, res, ctx) => {
    return res(ctx.json([mockUser, mockAdmin]));
  }),
  
  rest.post('/api/users', (req, res, ctx) => {
    return res(ctx.json({ ...mockUser, id: '3' }));
  }),
];
```

## Continuous Testing

### CI/CD Integration

Tests run automatically on:
- Every pull request
- Every push to main branch
- Before deployment

### Test Scripts

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:e2e": "playwright test",
    "test:ci": "jest --ci --coverage --maxWorkers=2"
  }
}
```

### Coverage Reporting

- Minimum coverage: 70%
- Critical paths: 90%+
- Coverage reports generated in CI
- Coverage badges in README

## Testing Best Practices

1. **Write tests first** (TDD) for complex logic
2. **Test behavior, not implementation**
3. **Use descriptive test names**
4. **Keep tests simple and focused**
5. **Mock external dependencies**
6. **Test edge cases and error scenarios**
7. **Maintain test data separately**
8. **Run tests frequently during development**

## For AI Agents

When writing tests:
- Follow the testing pyramid (more unit tests, fewer E2E tests)
- Use Jest + React Testing Library for component tests
- Use MSW for API mocking in integration tests
- Write tests that test behavior, not implementation details
- Use descriptive test names that explain what is being tested
- Mock external dependencies (APIs, services, hooks)
- Test error cases and edge cases
- Keep tests isolated and independent
- Use AAA pattern (Arrange-Act-Assert)
- Maintain test coverage above 70%
- Write tests before fixing bugs (regression tests)

