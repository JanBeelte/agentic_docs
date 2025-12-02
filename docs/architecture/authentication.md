# Authentication Architecture

This document describes the JWT-based authentication and role-based authorization architecture.

## Authentication Flow

### User Registration

1. User submits registration form (email, username, password)
2. Frontend validates input client-side
3. Frontend sends POST request to `/api/auth/register`
4. Backend validates input with Zod schema
5. Backend checks if email/username already exists
6. Backend hashes password with bcrypt (cost factor 10)
7. Backend creates user record in database
8. Backend generates JWT access token and refresh token
9. Backend returns tokens to frontend
10. Frontend stores tokens (access token in memory, refresh token in httpOnly cookie)

### User Login

1. User submits login form (email/username, password)
2. Frontend sends POST request to `/api/auth/login`
3. Backend finds user by email/username
4. Backend verifies password with bcrypt.compare
5. Backend generates JWT tokens
6. Backend returns tokens to frontend
7. Frontend stores tokens and redirects to dashboard

### Authenticated Request Flow

1. Frontend includes access token in Authorization header: `Bearer <token>`
2. Backend middleware extracts and validates token
3. Backend middleware verifies token signature and expiration
4. Backend middleware attaches user info to request object
5. Route handler processes request with user context

### Token Refresh Flow

1. Access token expires (15 minutes)
2. Frontend detects 401 response
3. Frontend sends refresh token to `/api/auth/refresh`
4. Backend validates refresh token
5. Backend generates new access token
6. Backend returns new access token
7. Frontend retries original request with new token

## Authentication Methods

### Primary Method: JWT (JSON Web Tokens)

- **Type**: Stateless JWT tokens
- **Implementation**: 
  - Access tokens: Short-lived (15 minutes), stored in memory/localStorage
  - Refresh tokens: Long-lived (7 days), stored in httpOnly cookie
  - Signed with HS256 algorithm using secret key
- **Security Considerations**:
  - Tokens contain user ID and role (minimal payload)
  - Never store sensitive data in tokens
  - Use HTTPS in production
  - Implement token rotation on refresh
  - Blacklist tokens on logout (optional, requires token store)

### Password Security

- Passwords hashed with bcrypt (cost factor 10)
- Minimum password length: 8 characters
- Enforce strong password policy (optional)
- Never log or expose passwords

## Authorization Model

### Roles and Permissions

#### USER (Default Role)
- **Permissions**:
  - Create and manage own posts
  - Comment on posts
  - Edit own profile
  - View public content
- **Restrictions**:
  - Cannot delete other users' content
  - Cannot access admin endpoints
  - Cannot moderate content

#### MODERATOR
- **Permissions**:
  - All USER permissions
  - Delete any comment
  - Hide/unhide posts
  - Warn users
- **Restrictions**:
  - Cannot delete users
  - Cannot change user roles
  - Cannot access admin settings

#### ADMIN
- **Permissions**:
  - All MODERATOR permissions
  - Delete any user
  - Change user roles
  - Access admin dashboard
  - Manage system settings
- **Restrictions**: None

### Access Control Implementation

#### Backend Middleware

```typescript
// Authentication middleware
export const authenticate = async (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  try {
    const token = extractTokenFromHeader(req);
    const payload = verifyToken(token);
    req.user = payload; // Attach user info
    next();
  } catch (error) {
    res.status(401).json({ error: 'Unauthorized' });
  }
};

// Authorization middleware
export const authorize = (...roles: UserRole[]) => {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!req.user || !roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Forbidden' });
    }
    next();
  };
};
```

#### Frontend Route Protection

```typescript
// Protected route component
const ProtectedRoute: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const { user, loading } = useAuth();
  
  if (loading) return <LoadingSpinner />;
  if (!user) return <Navigate to="/login" />;
  
  return <>{children}</>;
};

// Role-based route protection
const AdminRoute: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const { user } = useAuth();
  
  if (user?.role !== 'ADMIN') {
    return <Navigate to="/" />;
  }
  
  return <>{children}</>;
};
```

## Security Considerations

### Best Practices

1. **Password Hashing**: Always use bcrypt, never store plain text
2. **Token Storage**: 
   - Access tokens: Memory or localStorage (XSS risk)
   - Refresh tokens: httpOnly cookies (CSRF risk, but more secure)
3. **HTTPS Only**: Enforce HTTPS in production
4. **CORS**: Configure CORS properly, don't allow all origins
5. **Rate Limiting**: Implement rate limiting on auth endpoints
6. **Input Validation**: Validate all inputs with Zod schemas
7. **SQL Injection**: Use Prisma (parameterized queries) - never raw SQL
8. **XSS Prevention**: Sanitize user input, use React's built-in escaping
9. **CSRF Protection**: Use CSRF tokens for state-changing operations

### Token Management

- **Access Token Expiration**: 15 minutes
- **Refresh Token Expiration**: 7 days
- **Token Rotation**: Generate new refresh token on each refresh
- **Token Revocation**: Implement token blacklist for logout (optional)

### Session Handling

Since we use stateless JWT:
- No server-side session storage required
- Tokens validated on each request
- Logout handled by removing tokens client-side
- Optional: Maintain refresh token blacklist in Redis

## API Endpoints

### Authentication Endpoints

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user (invalidate refresh token)
- `POST /api/auth/refresh` - Refresh access token
- `GET /api/auth/me` - Get current user info

### Request/Response Examples

```typescript
// Register Request
POST /api/auth/register
Body: {
  email: "user@example.com",
  username: "johndoe",
  password: "securePassword123"
}

// Register Response
{
  user: {
    id: "clx...",
    email: "user@example.com",
    username: "johndoe"
  },
  accessToken: "eyJhbGc...",
  refreshToken: "eyJhbGc..." // Set as httpOnly cookie
}

// Authenticated Request
GET /api/posts
Headers: {
  Authorization: "Bearer eyJhbGc..."
}
```

## Frontend Auth Hook

```typescript
// useAuth hook example
export const useAuth = () => {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    // Check for stored token and validate
    const token = localStorage.getItem('accessToken');
    if (token) {
      // Verify token and fetch user
      fetchUser(token).then(setUser);
    }
    setLoading(false);
  }, []);
  
  const login = async (email: string, password: string) => {
    const response = await authService.login(email, password);
    localStorage.setItem('accessToken', response.accessToken);
    setUser(response.user);
  };
  
  const logout = () => {
    localStorage.removeItem('accessToken');
    setUser(null);
    authService.logout();
  };
  
  return { user, loading, login, logout };
};
```

## For AI Agents

When implementing authentication:
- Always hash passwords with bcrypt before storing
- Use JWT tokens for stateless authentication
- Implement proper token expiration and refresh
- Validate all inputs with Zod schemas
- Use middleware for authentication checks
- Implement role-based authorization with middleware
- Never expose sensitive data in JWT payload
- Handle token expiration gracefully in frontend
- Use httpOnly cookies for refresh tokens when possible
- Implement proper error handling for auth failures
- Add rate limiting to prevent brute force attacks
- Always use HTTPS in production
- Validate tokens on every protected route

