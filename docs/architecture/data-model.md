# Data Model

This document describes the data models, entities, and relationships used in the system, defined using Prisma schema.

## Prisma Schema Location

The data model is defined in `prisma/schema.prisma`. All changes to the data model must be made there and migrated using Prisma Migrate.

## Core Entities

### User

**Description**: Represents a user account in the system

**Prisma Model**:
```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  username  String   @unique
  passwordHash String
  firstName String?
  lastName  String?
  role      UserRole @default(USER)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  posts     Post[]
  comments  Comment[]
  profile   UserProfile?
}
```

**Fields**:
- `id` (String): Unique identifier using CUID
- `email` (String): User's email address, must be unique
- `username` (String): Unique username
- `passwordHash` (String): Hashed password (never store plain text)
- `firstName` (String?): Optional first name
- `lastName` (String?): Optional last name
- `role` (UserRole): User role enum (USER, ADMIN, MODERATOR)
- `createdAt` (DateTime): Account creation timestamp
- `updatedAt` (DateTime): Last update timestamp

**Relationships**:
- One-to-many with Post (user can have many posts)
- One-to-many with Comment (user can have many comments)
- One-to-one with UserProfile (optional profile)

### Post

**Description**: Represents a blog post or article

**Prisma Model**:
```prisma
model Post {
  id        String   @id @default(cuid())
  title     String
  content   String
  slug      String   @unique
  published Boolean  @default(false)
  authorId  String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  author    User      @relation(fields: [authorId], references: [id], onDelete: Cascade)
  comments  Comment[]
  tags      Tag[]
}
```

**Relationships**:
- Many-to-one with User (author)
- One-to-many with Comment
- Many-to-many with Tag

### Comment

**Description**: Represents a comment on a post

**Prisma Model**:
```prisma
model Comment {
  id        String   @id @default(cuid())
  content   String
  postId    String
  authorId  String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  post      Post     @relation(fields: [postId], references: [id], onDelete: Cascade)
  author    User     @relation(fields: [authorId], references: [id], onDelete: Cascade)
}
```

### UserProfile

**Description**: Extended user profile information

**Prisma Model**:
```prisma
model UserProfile {
  id        String   @id @default(cuid())
  userId    String   @unique
  bio       String?
  avatarUrl String?
  website   String?
  location  String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

## Enums

```prisma
enum UserRole {
  USER
  ADMIN
  MODERATOR
}
```

## Data Relationships

```
User ──┬──< Post (one-to-many)
       │
       ├──< Comment (one-to-many)
       │
       └─── UserProfile (one-to-one)

Post ──┬──< Comment (one-to-many)
       │
       └─── Tag (many-to-many)
```

## Data Validation Rules

### User
- Email must be valid format and unique
- Username must be 3-30 characters, alphanumeric + underscores, unique
- Password must be hashed using bcrypt (minimum 8 characters)
- Role defaults to USER if not specified

### Post
- Title is required, max 200 characters
- Content is required
- Slug must be unique, auto-generated from title if not provided
- Author must exist (foreign key constraint)

### Comment
- Content is required, max 5000 characters
- Post and author must exist (foreign key constraints)

## TypeScript Types

Prisma automatically generates TypeScript types. Use them in your code:

```typescript
import { User, Post, Comment, Prisma } from '@prisma/client';

// Use generated types
type UserWithPosts = Prisma.UserGetPayload<{
  include: { posts: true }
}>;

// Create input types
type CreateUserInput = Prisma.UserCreateInput;
type UpdatePostInput = Prisma.PostUpdateInput;
```

## Data Access Patterns

### Read Pattern

Use repositories for all data access:

```typescript
// Example: UserRepository
class UserRepository {
  async findById(id: string): Promise<User | null> {
    return prisma.user.findUnique({ where: { id } });
  }
  
  async findByEmail(email: string): Promise<User | null> {
    return prisma.user.findUnique({ where: { email } });
  }
  
  async findWithPosts(userId: string): Promise<UserWithPosts | null> {
    return prisma.user.findUnique({
      where: { id: userId },
      include: { posts: true }
    });
  }
}
```

### Write Pattern

Always validate input before writing:

```typescript
// Validate with Zod schema first
const userData = userSchema.parse(requestBody);

// Then create via repository
const user = await userRepository.create(userData);
```

### Query Pattern

- Use `findUnique` for single records by unique fields
- Use `findMany` with filters for multiple records
- Use `include` or `select` to control returned fields
- Use pagination for large result sets
- Use transactions for multi-step operations

## Migration Strategy

1. **Modify Schema**: Update `prisma/schema.prisma`
2. **Create Migration**: Run `npx prisma migrate dev --name migration_name`
3. **Review Migration**: Check generated SQL in `prisma/migrations/`
4. **Test Locally**: Verify migration works in development
5. **Deploy**: Run `npx prisma migrate deploy` in production

### Migration Best Practices

- Always backup database before migrations in production
- Test migrations on staging first
- Keep migrations small and focused
- Never edit existing migration files
- Use descriptive migration names
- Consider data migration scripts for complex changes

## Indexes

Define indexes in Prisma schema for performance:

```prisma
model Post {
  // ... fields
  @@index([authorId])
  @@index([slug])
  @@index([published, createdAt])
}
```

## For AI Agents

When working with data:
- Always use Prisma Client, never raw SQL queries
- Use the repository pattern for all data access
- Validate input with Zod schemas before database operations
- Use TypeScript types generated by Prisma
- Include proper error handling for database operations
- Use transactions for operations that must succeed together
- Add indexes for frequently queried fields
- Consider cascade delete behavior when defining relationships
- Never expose Prisma models directly to API responses - use DTOs
- Always use parameterized queries (Prisma handles this automatically)

