# State Management with Zustand

This document describes state management patterns using Zustand, a lightweight state management library for React.

## Pattern Overview

We use Zustand for global state management. Zustand provides:
- Simple, unopinionated API
- No providers needed (no Context API boilerplate)
- Small bundle size (~1KB)
- TypeScript support out of the box
- Easy to test
- Supports middleware (persist, devtools, etc.)

## Architecture

```
Component → useStore Hook → Zustand Store → State & Actions
```

- **Component**: UI that consumes state via `useStore` hook
- **Store**: Centralized state container with actions
- **Actions**: Functions that update state
- **Selectors**: Functions to select specific parts of state

## Installation

```bash
npm install zustand
```

## Basic Store Pattern

### Simple Store

```typescript
// stores/counterStore.ts
import { create } from 'zustand';

interface CounterState {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}));
```

### Usage in Component

```typescript
// Counter.tsx
import { useCounterStore } from '@/stores/counterStore';

const Counter = () => {
  const { count, increment, decrement, reset } = useCounterStore();

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>Increment</button>
      <button onClick={decrement}>Decrement</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
};
```

## Complex State Management

### Post Store with Async Actions

```typescript
// stores/postStore.ts
import { create } from 'zustand';
import { postService } from '@/services/postService';

interface PostState {
  posts: Post[];
  selectedPost: Post | null;
  isLoading: boolean;
  error: string | null;
  
  // Actions
  fetchPosts: () => Promise<void>;
  selectPost: (post: Post) => void;
  createPost: (data: CreatePostInput) => Promise<Post>;
  updatePost: (id: string, data: UpdatePostInput) => Promise<Post>;
  deletePost: (id: string) => Promise<void>;
  reset: () => void;
}

const initialState = {
  posts: [],
  selectedPost: null,
  isLoading: false,
  error: null,
};

export const usePostStore = create<PostState>((set, get) => ({
  ...initialState,

  fetchPosts: async () => {
    set({ isLoading: true, error: null });
    try {
      const posts = await postService.getAll();
      set({ posts, isLoading: false });
    } catch (error) {
      set({
        error: (error as Error).message,
        isLoading: false,
      });
    }
  },

  selectPost: (post: Post) => {
    set({ selectedPost: post });
  },

  createPost: async (data: CreatePostInput) => {
    try {
      const post = await postService.create(data);
      set((state) => ({
        posts: [...state.posts, post],
      }));
      return post;
    } catch (error) {
      set({ error: (error as Error).message });
      throw error;
    }
  },

  updatePost: async (id: string, data: UpdatePostInput) => {
    try {
      const post = await postService.update(id, data);
      set((state) => ({
        posts: state.posts.map((p) => (p.id === id ? post : p)),
        selectedPost:
          state.selectedPost?.id === id ? post : state.selectedPost,
      }));
      return post;
    } catch (error) {
      set({ error: (error as Error).message });
      throw error;
    }
  },

  deletePost: async (id: string) => {
    try {
      await postService.delete(id);
      set((state) => ({
        posts: state.posts.filter((p) => p.id !== id),
        selectedPost:
          state.selectedPost?.id === id ? null : state.selectedPost,
      }));
    } catch (error) {
      set({ error: (error as Error).message });
      throw error;
    }
  },

  reset: () => set(initialState),
}));
```

## Selectors for Performance

Use selectors to prevent unnecessary re-renders:

```typescript
// Only re-render when posts change, not when other state changes
const PostList = () => {
  const posts = usePostStore((state) => state.posts);
  const fetchPosts = usePostStore((state) => state.fetchPosts);

  useEffect(() => {
    fetchPosts();
  }, [fetchPosts]);

  return (
    <div>
      {posts.map((post) => (
        <PostCard key={post.id} post={post} />
      ))}
    </div>
  );
};

// Select multiple values with shallow comparison
const PostHeader = () => {
  const { isLoading, error } = usePostStore(
    (state) => ({
      isLoading: state.isLoading,
      error: state.error,
    }),
    shallow // Prevents re-render if other values change
  );

  if (isLoading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;
  return null;
};
```

## Middleware

### Persist Middleware

Persist state to localStorage:

```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface UserPreferencesState {
  theme: 'light' | 'dark';
  language: string;
  setTheme: (theme: 'light' | 'dark') => void;
  setLanguage: (language: string) => void;
}

export const usePreferencesStore = create<UserPreferencesState>()(
  persist(
    (set) => ({
      theme: 'light',
      language: 'en',
      setTheme: (theme) => set({ theme }),
      setLanguage: (language) => set({ language }),
    }),
    {
      name: 'user-preferences', // localStorage key
    }
  )
);
```

### DevTools Middleware

Enable Redux DevTools:

```typescript
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';

export const usePostStore = create<PostState>()(
  devtools(
    (set, get) => ({
      // ... store implementation
    }),
    {
      name: 'PostStore', // Name in DevTools
    }
  )
);
```

### Combine Middleware

```typescript
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

export const usePostStore = create<PostState>()(
  devtools(
    persist(
      (set, get) => ({
        // ... store implementation
      }),
      {
        name: 'post-store',
      }
    ),
    {
      name: 'PostStore',
    }
  )
);
```

## Slicing Pattern

Split large stores into smaller slices:

```typescript
// stores/postSlice.ts
interface PostSlice {
  posts: Post[];
  selectedPost: Post | null;
  setPosts: (posts: Post[]) => void;
  selectPost: (post: Post) => void;
}

export const createPostSlice = (set: any): PostSlice => ({
  posts: [],
  selectedPost: null,
  setPosts: (posts) => set({ posts }),
  selectPost: (post) => set({ selectedPost: post }),
});

// stores/uiSlice.ts
interface UISlice {
  isLoading: boolean;
  error: string | null;
  setLoading: (loading: boolean) => void;
  setError: (error: string | null) => void;
}

export const createUISlice = (set: any): UISlice => ({
  isLoading: false,
  error: null,
  setLoading: (loading) => set({ isLoading: loading }),
  setError: (error) => set({ error }),
});

// stores/postStore.ts - Combine slices
import { create } from 'zustand';
import { createPostSlice, PostSlice } from './postSlice';
import { createUISlice, UISlice } from './uiSlice';

type PostStore = PostSlice & UISlice;

export const usePostStore = create<PostStore>((set) => ({
  ...createPostSlice(set),
  ...createUISlice(set),
}));
```

## Component Usage Examples

### Basic Usage

```typescript
// PostList.tsx
import { usePostStore } from '@/stores/postStore';

const PostList = () => {
  const posts = usePostStore((state) => state.posts);
  const isLoading = usePostStore((state) => state.isLoading);
  const error = usePostStore((state) => state.error);
  const fetchPosts = usePostStore((state) => state.fetchPosts);

  useEffect(() => {
    fetchPosts();
  }, [fetchPosts]);

  if (isLoading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;

  return (
    <div>
      {posts.map((post) => (
        <PostCard key={post.id} post={post} />
      ))}
    </div>
  );
};
```

### Using Actions

```typescript
// PostEditor.tsx
import { usePostStore } from '@/stores/postStore';

const PostEditor = () => {
  const createPost = usePostStore((state) => state.createPost);
  const updatePost = usePostStore((state) => state.updatePost);

  const handleSubmit = async (data: PostFormData) => {
    try {
      if (data.id) {
        await updatePost(data.id, data);
      } else {
        await createPost(data);
      }
      // Show success message
    } catch (error) {
      // Handle error
    }
  };

  return <PostForm onSubmit={handleSubmit} />;
};
```

### Custom Hook Wrapper

```typescript
// hooks/usePosts.ts
import { usePostStore } from '@/stores/postStore';

export const usePosts = () => {
  const posts = usePostStore((state) => state.posts);
  const isLoading = usePostStore((state) => state.isLoading);
  const error = usePostStore((state) => state.error);
  const fetchPosts = usePostStore((state) => state.fetchPosts);
  const createPost = usePostStore((state) => state.createPost);
  const updatePost = usePostStore((state) => state.updatePost);
  const deletePost = usePostStore((state) => state.deletePost);

  return {
    posts,
    isLoading,
    error,
    fetchPosts,
    createPost,
    updatePost,
    deletePost,
  };
};

// Usage
const PostList = () => {
  const { posts, isLoading, fetchPosts } = usePosts();
  // ...
};
```

## Best Practices

1. **Store Organization**: One store per domain (posts, users, auth, etc.)
2. **Selectors**: Use selectors to prevent unnecessary re-renders
3. **Actions**: Keep actions pure and focused
4. **TypeScript**: Define interfaces for store state
5. **Middleware**: Use persist for user preferences, devtools for development
6. **Slicing**: Split large stores into smaller slices
7. **Async Actions**: Handle loading and error states in async actions
8. **Immutability**: Zustand handles immutability, but be careful with nested updates

## Testing

```typescript
// postStore.test.ts
import { renderHook, act } from '@testing-library/react';
import { usePostStore } from '@/stores/postStore';

describe('usePostStore', () => {
  beforeEach(() => {
    // Reset store before each test
    usePostStore.setState({
      posts: [],
      selectedPost: null,
      isLoading: false,
      error: null,
    });
  });

  it('should fetch posts', async () => {
    const { result } = renderHook(() => usePostStore());

    await act(async () => {
      await result.current.fetchPosts();
    });

    expect(result.current.posts).toHaveLength(2);
    expect(result.current.isLoading).toBe(false);
  });

  it('should handle errors', async () => {
    jest.spyOn(postService, 'getAll').mockRejectedValue(new Error('Failed'));

    const { result } = renderHook(() => usePostStore());

    await act(async () => {
      await result.current.fetchPosts();
    });

    expect(result.current.error).toBe('Failed');
    expect(result.current.isLoading).toBe(false);
  });

  it('should select post', () => {
    const { result } = renderHook(() => usePostStore());
    const post = { id: '1', title: 'Test' } as Post;

    act(() => {
      result.current.selectPost(post);
    });

    expect(result.current.selectedPost).toEqual(post);
  });
});
```

## Advanced Patterns

### Computed Values

```typescript
// Use selectors for computed values
const PostStats = () => {
  const postCount = usePostStore((state) => state.posts.length);
  const publishedCount = usePostStore((state) =>
    state.posts.filter((p) => p.published).length
  );

  return (
    <div>
      <p>Total: {postCount}</p>
      <p>Published: {publishedCount}</p>
    </div>
  );
};
```

### Subscribing Outside React

```typescript
// Subscribe to store changes outside React components
const unsubscribe = usePostStore.subscribe(
  (state) => state.posts,
  (posts) => {
    console.log('Posts changed:', posts);
  }
);

// Unsubscribe when done
unsubscribe();
```

### Getting State Without Subscription

```typescript
// Get current state without subscribing
const currentPosts = usePostStore.getState().posts;

// Call actions without hook
usePostStore.getState().fetchPosts();
```

## For AI Agents

When implementing state management with Zustand:
- Use Zustand for global state management
- Create stores using `create()` function
- Define TypeScript interfaces for store state
- Use selectors to prevent unnecessary re-renders
- Keep actions focused and pure
- Handle async operations with try/catch and loading states
- Use persist middleware for user preferences
- Use devtools middleware in development
- Split large stores into slices for better organization
- Write tests for store actions and state updates
- Use selectors for computed/derived values
- Avoid storing UI state in Zustand (use useState for local UI state)
- Keep stores focused on domain logic, not presentation logic

