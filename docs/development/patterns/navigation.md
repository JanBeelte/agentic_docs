# Navigation Pattern

This document describes the navigation patterns and routing conventions using React Router.

## Navigation Structure

```
/ (Home)
├── /login (Public)
├── /register (Public)
├── /dashboard (Protected)
│   ├── /dashboard/posts
│   ├── /dashboard/settings
│   └── /dashboard/profile
├── /posts (Public)
│   └── /posts/:id (Public)
├── /admin (Admin only)
│   ├── /admin/users
│   └── /admin/settings
└── /404 (Not Found)
```

## Route Definitions

### Route Naming

- **Format**: kebab-case (e.g., `/user-profile`, `/post-detail`)
- **Nested Routes**: Use forward slashes (e.g., `/dashboard/settings`)
- **Dynamic Segments**: Use colons (e.g., `/posts/:id`, `/users/:userId/posts/:postId`)

### Route Examples

```typescript
// Public routes
/login
/register
/posts
/posts/:id
/about
/contact

// Protected routes
/dashboard
/dashboard/posts
/dashboard/settings
/dashboard/profile

// Admin routes
/admin
/admin/users
/admin/settings
```

### Route Parameters

```typescript
// Route definition
<Route path="/posts/:id" element={<PostDetail />} />

// Accessing params
import { useParams } from 'react-router-dom';

const PostDetail = () => {
  const { id } = useParams<{ id: string }>();
  // Use id to fetch post
};

// Multiple params
<Route path="/users/:userId/posts/:postId" element={<UserPostDetail />} />

const UserPostDetail = () => {
  const { userId, postId } = useParams<{ userId: string; postId: string }>();
};
```

### Parameter Validation

```typescript
// Validate route params
const PostDetail = () => {
  const { id } = useParams<{ id: string }>();
  
  if (!id || !isValidId(id)) {
    return <Navigate to="/404" />;
  }
  
  // ... rest of component
};

// Type-safe params
interface PostParams {
  id: string;
}

const PostDetail = () => {
  const params = useParams<PostParams>();
  // params.id is typed as string | undefined
};
```

## Navigation Implementation

### React Router Setup

```typescript
// App.tsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import { ProtectedRoute } from './components/ProtectedRoute';
import { AdminRoute } from './components/AdminRoute';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/login" element={<Login />} />
        <Route path="/register" element={<Register />} />
        <Route path="/posts" element={<PostList />} />
        <Route path="/posts/:id" element={<PostDetail />} />
        
        <Route
          path="/dashboard/*"
          element={
            <ProtectedRoute>
              <DashboardRoutes />
            </ProtectedRoute>
          }
        />
        
        <Route
          path="/admin/*"
          element={
            <AdminRoute>
              <AdminRoutes />
            </AdminRoute>
          }
        />
        
        <Route path="/404" element={<NotFound />} />
        <Route path="*" element={<Navigate to="/404" />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### Navigation Methods

#### Programmatic Navigation

```typescript
import { useNavigate } from 'react-router-dom';

const MyComponent = () => {
  const navigate = useNavigate();

  // Navigate to route
  const handleClick = () => {
    navigate('/dashboard');
  };

  // Navigate with state
  const handleClickWithState = () => {
    navigate('/posts', { state: { filter: 'recent' } });
  };

  // Navigate with replace (no history entry)
  const handleReplace = () => {
    navigate('/login', { replace: true });
  };

  // Navigate back
  const handleBack = () => {
    navigate(-1);
  };

  // Navigate forward
  const handleForward = () => {
    navigate(1);
  };
};
```

#### Link Component

```typescript
import { Link, NavLink } from 'react-router-dom';

// Basic link
<Link to="/dashboard">Dashboard</Link>

// Link with state
<Link to="/posts" state={{ filter: 'recent' }}>Recent Posts</Link>

// Active link (NavLink)
<NavLink
  to="/dashboard"
  className={({ isActive }) => isActive ? 'active' : ''}
>
  Dashboard
</NavLink>
```

### Deep Linking

Deep links are handled automatically by React Router. URLs are preserved and can be bookmarked/shared.

```typescript
// URL: /posts/123?view=full&highlight=true
const PostDetail = () => {
  const { id } = useParams();
  const [searchParams] = useSearchParams();
  
  const view = searchParams.get('view'); // 'full'
  const highlight = searchParams.get('highlight'); // 'true'
  
  // Use params to render component
};
```

## Navigation Guards

### Authentication Guard

```typescript
// ProtectedRoute.tsx
import { Navigate, useLocation } from 'react-router-dom';
import { useAuth } from '../hooks/useAuth';

interface ProtectedRouteProps {
  children: React.ReactNode;
}

export const ProtectedRoute: React.FC<ProtectedRouteProps> = ({ children }) => {
  const { user, loading } = useAuth();
  const location = useLocation();

  if (loading) {
    return <LoadingSpinner />;
  }

  if (!user) {
    // Redirect to login, saving the attempted location
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return <>{children}</>;
};

// Redirect after login
const Login = () => {
  const navigate = useNavigate();
  const location = useLocation();
  const { login } = useAuth();

  const from = (location.state as any)?.from?.pathname || '/dashboard';

  const handleLogin = async () => {
    await login(credentials);
    navigate(from, { replace: true });
  };
};
```

### Role-Based Guard

```typescript
// AdminRoute.tsx
import { Navigate } from 'react-router-dom';
import { useAuth } from '../hooks/useAuth';

interface AdminRouteProps {
  children: React.ReactNode;
}

export const AdminRoute: React.FC<AdminRouteProps> = ({ children }) => {
  const { user } = useAuth();

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  if (user.role !== 'ADMIN') {
    return <Navigate to="/dashboard" replace />;
  }

  return <>{children}</>;
};
```

### Permission-Based Guard

```typescript
// usePermission.ts
export const usePermission = (permission: string): boolean => {
  const { user } = useAuth();
  return user?.permissions?.includes(permission) ?? false;
};

// Component with permission check
const AdminPanel = () => {
  const hasPermission = usePermission('admin.access');

  if (!hasPermission) {
    return <Navigate to="/dashboard" replace />;
  }

  return <div>Admin Panel</div>;
};
```

## Navigation State

### Location State

```typescript
// Pass state when navigating
navigate('/posts', {
  state: {
    filter: 'recent',
    sortBy: 'date',
  },
});

// Access state in destination component
import { useLocation } from 'react-router-dom';

const PostList = () => {
  const location = useLocation();
  const state = location.state as { filter?: string; sortBy?: string };
  
  // Use state for filtering/sorting
};
```

### URL State (Query Parameters)

```typescript
// Update query params
import { useSearchParams } from 'react-router-dom';

const PostList = () => {
  const [searchParams, setSearchParams] = useSearchParams();

  const handleFilterChange = (filter: string) => {
    setSearchParams({ filter });
  };

  const currentFilter = searchParams.get('filter') || 'all';
};
```

### State Persistence

For complex state, consider:
- URL query parameters (for shareable/bookmarkable state)
- localStorage/sessionStorage (for user preferences)
- Global state management (Context API, Redux) (for app-wide state)

## Code Examples

### Complete Route Setup

```typescript
// routes.tsx
export const AppRoutes = () => {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/login" element={<Login />} />
      <Route path="/register" element={<Register />} />
      
      <Route element={<ProtectedRoute />}>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/dashboard/posts" element={<UserPosts />} />
        <Route path="/dashboard/settings" element={<Settings />} />
      </Route>
      
      <Route element={<AdminRoute />}>
        <Route path="/admin" element={<AdminDashboard />} />
        <Route path="/admin/users" element={<UserManagement />} />
      </Route>
      
      <Route path="/posts" element={<PostList />} />
      <Route path="/posts/:id" element={<PostDetail />} />
      <Route path="/404" element={<NotFound />} />
      <Route path="*" element={<Navigate to="/404" />} />
    </Routes>
  );
};
```

## For AI Agents

When implementing navigation:
- Use React Router v6+ patterns
- Define routes in a centralized routes file
- Use ProtectedRoute for authenticated routes
- Use AdminRoute for admin-only routes
- Validate route parameters
- Handle loading states during navigation
- Use Link/NavLink for declarative navigation
- Use useNavigate for programmatic navigation
- Preserve navigation state when redirecting to login
- Handle deep links correctly
- Use query parameters for filterable/sortable lists
- Implement proper 404 handling
- Use type-safe route parameters

