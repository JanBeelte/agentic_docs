# State Management Pattern

This document describes state management patterns using React Context API and custom hooks (similar to BLoC/Cubit pattern).

## Pattern Overview

We use a combination of React Context API and custom hooks to manage application state. This pattern:
- Separates business logic from UI components
- Provides predictable state updates
- Enables easy testing of state logic
- Supports complex state management needs

## Architecture

```
Component → Custom Hook → Context Provider → State Management Logic
```

- **Component**: UI that consumes state
- **Custom Hook**: Provides state and actions to components
- **Context Provider**: Manages state and provides it to tree
- **State Management Logic**: Business logic and state updates

## State Management Implementation

### Simple State (Similar to Cubit)

For simple state management, use a custom hook with useState/useReducer:

```typescript
// useCounter.ts (Simple state management)
interface CounterState {
  count: number;
  isLoading: boolean;
}

export const useCounter = () => {
  const [state, setState] = useState<CounterState>({
    count: 0,
    isLoading: false,
  });

  const increment = useCallback(() => {
    setState(prev => ({ ...prev, count: prev.count + 1 }));
  }, []);

  const decrement = useCallback(() => {
    setState(prev => ({ ...prev, count: prev.count - 1 }));
  }, []);

  const reset = useCallback(() => {
    setState({ count: 0, isLoading: false });
  }, []);

  return {
    count: state.count,
    isLoading: state.isLoading,
    increment,
    decrement,
    reset,
  };
};
```

### Complex State (Similar to BLoC)

For complex state with events, use useReducer:

```typescript
// Post State Management
interface PostState {
  posts: Post[];
  selectedPost: Post | null;
  isLoading: boolean;
  error: string | null;
}

type PostAction =
  | { type: 'FETCH_START' }
  | { type: 'FETCH_SUCCESS'; payload: Post[] }
  | { type: 'FETCH_ERROR'; payload: string }
  | { type: 'SELECT_POST'; payload: Post }
  | { type: 'CREATE_POST'; payload: Post }
  | { type: 'UPDATE_POST'; payload: Post }
  | { type: 'DELETE_POST'; payload: string };

const postReducer = (state: PostState, action: PostAction): PostState => {
  switch (action.type) {
    case 'FETCH_START':
      return { ...state, isLoading: true, error: null };
    
    case 'FETCH_SUCCESS':
      return {
        ...state,
        posts: action.payload,
        isLoading: false,
        error: null,
      };
    
    case 'FETCH_ERROR':
      return {
        ...state,
        isLoading: false,
        error: action.payload,
      };
    
    case 'SELECT_POST':
      return { ...state, selectedPost: action.payload };
    
    case 'CREATE_POST':
      return {
        ...state,
        posts: [...state.posts, action.payload],
      };
    
    case 'UPDATE_POST':
      return {
        ...state,
        posts: state.posts.map(p =>
          p.id === action.payload.id ? action.payload : p
        ),
        selectedPost:
          state.selectedPost?.id === action.payload.id
            ? action.payload
            : state.selectedPost,
      };
    
    case 'DELETE_POST':
      return {
        ...state,
        posts: state.posts.filter(p => p.id !== action.payload),
        selectedPost:
          state.selectedPost?.id === action.payload
            ? null
            : state.selectedPost,
      };
    
    default:
      return state;
  }
};

// Custom hook with actions
export const usePosts = () => {
  const [state, dispatch] = useReducer(postReducer, {
    posts: [],
    selectedPost: null,
    isLoading: false,
    error: null,
  });

  const fetchPosts = useCallback(async () => {
    dispatch({ type: 'FETCH_START' });
    try {
      const posts = await postService.getAll();
      dispatch({ type: 'FETCH_SUCCESS', payload: posts });
    } catch (error) {
      dispatch({
        type: 'FETCH_ERROR',
        payload: (error as Error).message,
      });
    }
  }, []);

  const selectPost = useCallback((post: Post) => {
    dispatch({ type: 'SELECT_POST', payload: post });
  }, []);

  const createPost = useCallback(async (data: CreatePostInput) => {
    try {
      const post = await postService.create(data);
      dispatch({ type: 'CREATE_POST', payload: post });
      return post;
    } catch (error) {
      dispatch({
        type: 'FETCH_ERROR',
        payload: (error as Error).message,
      });
      throw error;
    }
  }, []);

  const updatePost = useCallback(async (id: string, data: UpdatePostInput) => {
    try {
      const post = await postService.update(id, data);
      dispatch({ type: 'UPDATE_POST', payload: post });
      return post;
    } catch (error) {
      dispatch({
        type: 'FETCH_ERROR',
        payload: (error as Error).message,
      });
      throw error;
    }
  }, []);

  const deletePost = useCallback(async (id: string) => {
    try {
      await postService.delete(id);
      dispatch({ type: 'DELETE_POST', payload: id });
    } catch (error) {
      dispatch({
        type: 'FETCH_ERROR',
        payload: (error as Error).message,
      });
      throw error;
    }
  }, []);

  return {
    ...state,
    fetchPosts,
    selectPost,
    createPost,
    updatePost,
    deletePost,
  };
};
```

## Context Provider Pattern

For global state shared across components:

```typescript
// PostContext.tsx
interface PostContextValue {
  posts: Post[];
  selectedPost: Post | null;
  isLoading: boolean;
  error: string | null;
  fetchPosts: () => Promise<void>;
  selectPost: (post: Post) => void;
  createPost: (data: CreatePostInput) => Promise<Post>;
  updatePost: (id: string, data: UpdatePostInput) => Promise<Post>;
  deletePost: (id: string) => Promise<void>;
}

const PostContext = createContext<PostContextValue | undefined>(undefined);

export const PostProvider: React.FC<{ children: React.ReactNode }> = ({
  children,
}) => {
  const postState = usePosts();

  return (
    <PostContext.Provider value={postState}>
      {children}
    </PostContext.Provider>
  );
};

export const usePostContext = () => {
  const context = useContext(PostContext);
  if (!context) {
    throw new Error('usePostContext must be used within PostProvider');
  }
  return context;
};
```

## Component Usage

```typescript
// PostList.tsx
const PostList: React.FC = () => {
  const { posts, isLoading, error, fetchPosts } = usePostContext();

  useEffect(() => {
    fetchPosts();
  }, [fetchPosts]);

  if (isLoading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;

  return (
    <div>
      {posts.map(post => (
        <PostCard key={post.id} post={post} />
      ))}
    </div>
  );
};

// PostEditor.tsx
const PostEditor: React.FC = () => {
  const { createPost, updatePost } = usePostContext();

  const handleSubmit = async (data: PostFormData) => {
    if (data.id) {
      await updatePost(data.id, data);
    } else {
      await createPost(data);
    }
  };

  return <PostForm onSubmit={handleSubmit} />;
};
```

## Best Practices

1. **Separate State Logic**: Keep state management logic in custom hooks
2. **Use useReducer for Complex State**: When state has multiple related values
3. **Memoize Callbacks**: Use useCallback to prevent unnecessary re-renders
4. **Context for Global State**: Use Context API only for truly global state
5. **Local State for UI**: Use useState for component-specific UI state
6. **Type Safety**: Define types for state and actions
7. **Error Handling**: Include error state in state management
8. **Loading States**: Track loading state for async operations

## Testing

```typescript
// usePosts.test.ts
describe('usePosts', () => {
  it('should fetch posts', async () => {
    const { result } = renderHook(() => usePosts());

    await act(async () => {
      await result.current.fetchPosts();
    });

    expect(result.current.posts).toHaveLength(2);
    expect(result.current.isLoading).toBe(false);
  });

  it('should handle errors', async () => {
    // Mock API to throw error
    jest.spyOn(postService, 'getAll').mockRejectedValue(new Error('Failed'));

    const { result } = renderHook(() => usePosts());

    await act(async () => {
      await result.current.fetchPosts();
    });

    expect(result.current.error).toBe('Failed');
    expect(result.current.isLoading).toBe(false);
  });
});
```

## For AI Agents

When implementing state management:
- Use custom hooks for state logic (similar to Cubit)
- Use useReducer for complex state with multiple actions (similar to BLoC)
- Keep business logic separate from UI components
- Use Context API for global state shared across components
- Use useState for simple, component-local state
- Memoize callbacks with useCallback
- Include loading and error states
- Define TypeScript types for state and actions
- Write tests for state management logic
- Avoid prop drilling - use Context for deeply nested state
- Keep state updates predictable and immutable

