# Repository Pattern

This document describes the repository pattern implementation for data access using Prisma.

## Pattern Overview

The repository pattern abstracts data access logic, providing a clean interface between business logic and database operations. This pattern:
- Centralizes data access code
- Makes testing easier (can mock repositories)
- Allows swapping data sources without changing business logic
- Provides type-safe database operations via Prisma

## Repository Structure

```
Controller → Service → Repository → Prisma Client → Database
```

- **Controller**: Handles HTTP requests/responses
- **Service**: Contains business logic
- **Repository**: Abstracts data access
- **Prisma Client**: Type-safe database client

## Base Repository Interface

```typescript
interface IRepository<T, TCreate, TUpdate> {
  findById(id: string): Promise<T | null>;
  findMany(options?: FindManyOptions): Promise<T[]>;
  create(data: TCreate): Promise<T>;
  update(id: string, data: TUpdate): Promise<T>;
  delete(id: string): Promise<void>;
  count(options?: CountOptions): Promise<number>;
}

interface FindManyOptions {
  where?: Record<string, any>;
  orderBy?: Record<string, 'asc' | 'desc'>;
  take?: number;
  skip?: number;
  include?: Record<string, boolean>;
}
```

## Implementation Example

### User Repository

```typescript
import { PrismaClient, User, Prisma } from '@prisma/client';

export class UserRepository implements IRepository<User, Prisma.UserCreateInput, Prisma.UserUpdateInput> {
  constructor(private prisma: PrismaClient) {}

  async findById(id: string): Promise<User | null> {
    return this.prisma.user.findUnique({
      where: { id },
    });
  }

  async findMany(options?: FindManyOptions): Promise<User[]> {
    return this.prisma.user.findMany({
      where: options?.where,
      orderBy: options?.orderBy,
      take: options?.take,
      skip: options?.skip,
      include: options?.include,
    });
  }

  async findByEmail(email: string): Promise<User | null> {
    return this.prisma.user.findUnique({
      where: { email },
    });
  }

  async create(data: Prisma.UserCreateInput): Promise<User> {
    return this.prisma.user.create({
      data,
    });
  }

  async update(id: string, data: Prisma.UserUpdateInput): Promise<User> {
    return this.prisma.user.update({
      where: { id },
      data,
    });
  }

  async delete(id: string): Promise<void> {
    await this.prisma.user.delete({
      where: { id },
    });
  }

  async count(options?: CountOptions): Promise<number> {
    return this.prisma.user.count({
      where: options?.where,
    });
  }

  // Domain-specific methods
  async findWithPosts(userId: string): Promise<UserWithPosts | null> {
    return this.prisma.user.findUnique({
      where: { id: userId },
      include: {
        posts: {
          orderBy: { createdAt: 'desc' },
        },
      },
    });
  }
}
```

### Post Repository

```typescript
export class PostRepository {
  constructor(private prisma: PrismaClient) {}

  async findById(id: string): Promise<Post | null> {
    return this.prisma.post.findUnique({
      where: { id },
      include: {
        author: true,
        comments: true,
      },
    });
  }

  async findPublished(options?: FindManyOptions): Promise<Post[]> {
    return this.prisma.post.findMany({
      where: {
        ...options?.where,
        published: true,
      },
      orderBy: options?.orderBy || { createdAt: 'desc' },
      take: options?.take,
      skip: options?.skip,
      include: {
        author: {
          select: {
            id: true,
            username: true,
            email: true,
          },
        },
        _count: {
          select: {
            comments: true,
          },
        },
      },
    });
  }

  async create(data: Prisma.PostCreateInput): Promise<Post> {
    return this.prisma.post.create({
      data,
      include: {
        author: true,
      },
    });
  }

  async update(id: string, data: Prisma.PostUpdateInput): Promise<Post> {
    return this.prisma.post.update({
      where: { id },
      data,
    });
  }

  async delete(id: string): Promise<void> {
    await this.prisma.post.delete({
      where: { id },
    });
  }
}
```

## Data Source Abstraction

Repositories abstract Prisma Client, allowing:
- Easy testing with mocked Prisma Client
- Future migration to different ORM if needed
- Consistent data access patterns across the application

### Dependency Injection

```typescript
// Repository factory
export class RepositoryFactory {
  constructor(private prisma: PrismaClient) {}

  createUserRepository(): UserRepository {
    return new UserRepository(this.prisma);
  }

  createPostRepository(): PostRepository {
    return new PostRepository(this.prisma);
  }
}

// Usage in services
export class UserService {
  constructor(private userRepository: UserRepository) {}

  async getUserById(id: string) {
    return this.userRepository.findById(id);
  }
}
```

## Caching Strategy

### Implementation

```typescript
import NodeCache from 'node-cache';

export class CachedUserRepository extends UserRepository {
  private cache: NodeCache;

  constructor(prisma: PrismaClient) {
    super(prisma);
    this.cache = new NodeCache({ stdTTL: 300 }); // 5 minutes
  }

  async findById(id: string): Promise<User | null> {
    const cacheKey = `user:${id}`;
    const cached = this.cache.get<User>(cacheKey);
    
    if (cached) {
      return cached;
    }

    const user = await super.findById(id);
    if (user) {
      this.cache.set(cacheKey, user);
    }
    
    return user;
  }

  async update(id: string, data: Prisma.UserUpdateInput): Promise<User> {
    const user = await super.update(id, data);
    this.cache.del(`user:${id}`);
    return user;
  }

  async delete(id: string): Promise<void> {
    await super.delete(id);
    this.cache.del(`user:${id}`);
  }
}
```

### Cache Invalidation

- Invalidate on update/delete operations
- Use TTL for automatic expiration
- Consider cache warming for frequently accessed data

## Error Handling

### Custom Repository Errors

```typescript
export class RepositoryError extends Error {
  constructor(
    message: string,
    public code: string,
    public statusCode: number = 500
  ) {
    super(message);
    this.name = 'RepositoryError';
  }
}

export class NotFoundError extends RepositoryError {
  constructor(resource: string, id: string) {
    super(`${resource} with id ${id} not found`, 'NOT_FOUND', 404);
  }
}

// Usage in repository
async findById(id: string): Promise<User> {
  const user = await this.prisma.user.findUnique({
    where: { id },
  });

  if (!user) {
    throw new NotFoundError('User', id);
  }

  return user;
}
```

### Error Handling in Services

```typescript
export class UserService {
  constructor(private userRepository: UserRepository) {}

  async getUserById(id: string): Promise<User> {
    try {
      return await this.userRepository.findById(id);
    } catch (error) {
      if (error instanceof NotFoundError) {
        throw error; // Re-throw known errors
      }
      // Log unexpected errors
      logger.error('Unexpected error in getUserById', { error, id });
      throw new Error('Failed to fetch user');
    }
  }
}
```

## Testing

### Mocking Repository

```typescript
// Mock repository for testing
export class MockUserRepository implements IRepository<User, any, any> {
  private users: User[] = [];

  async findById(id: string): Promise<User | null> {
    return this.users.find(u => u.id === id) || null;
  }

  async findMany(): Promise<User[]> {
    return this.users;
  }

  async create(data: any): Promise<User> {
    const user = { ...data, id: cuid(), createdAt: new Date() };
    this.users.push(user);
    return user;
  }

  async update(id: string, data: any): Promise<User> {
    const index = this.users.findIndex(u => u.id === id);
    if (index === -1) throw new NotFoundError('User', id);
    this.users[index] = { ...this.users[index], ...data };
    return this.users[index];
  }

  async delete(id: string): Promise<void> {
    const index = this.users.findIndex(u => u.id === id);
    if (index === -1) throw new NotFoundError('User', id);
    this.users.splice(index, 1);
  }

  async count(): Promise<number> {
    return this.users.length;
  }
}
```

### Testing Services with Mock Repository

```typescript
describe('UserService', () => {
  let service: UserService;
  let repository: MockUserRepository;

  beforeEach(() => {
    repository = new MockUserRepository();
    service = new UserService(repository);
  });

  it('should get user by id', async () => {
    const user = await repository.create({
      email: 'test@example.com',
      username: 'testuser',
    });

    const result = await service.getUserById(user.id);
    expect(result).toEqual(user);
  });
});
```

## Best Practices

1. **One Repository Per Entity**: Each entity has its own repository
2. **Domain-Specific Methods**: Add methods specific to entity needs
3. **Type Safety**: Use Prisma-generated types
4. **Error Handling**: Throw domain-specific errors
5. **Transactions**: Use Prisma transactions for multi-step operations
6. **Pagination**: Implement pagination for list operations
7. **Selective Fields**: Use `select` to fetch only needed fields

## For AI Agents

When implementing repositories:
- Follow the repository interface pattern
- Use Prisma Client for all database operations
- Implement domain-specific query methods
- Throw appropriate errors (NotFoundError, etc.)
- Use TypeScript types from Prisma
- Write testable code with dependency injection
- Consider caching for frequently accessed data
- Implement pagination for list methods
- Use transactions for related operations
- Add proper error handling and logging

