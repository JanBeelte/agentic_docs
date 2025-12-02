# Auto-Save Pattern

This document describes the auto-save pattern implementation for forms and editors.

## Purpose

Auto-save prevents data loss by automatically saving user input without requiring explicit save actions. This pattern:
- Reduces data loss from browser crashes or accidental navigation
- Improves user experience by eliminating manual save actions
- Provides seamless editing experience
- Enables collaboration features (draft sharing, version history)

## Implementation

### Trigger Conditions

Auto-save triggers when:
- User stops typing for a specified duration (debounce)
- User navigates away from the page (beforeunload)
- User closes the browser/tab (visibilitychange)
- Periodic saves for long-form content (every N seconds)

### Debounce Strategy

```typescript
import { useEffect, useRef, useCallback } from 'react';

// Custom hook for debounced auto-save
export const useAutoSave = <T>(
  data: T,
  onSave: (data: T) => Promise<void>,
  delay: number = 2000
) => {
  const timeoutRef = useRef<NodeJS.Timeout>();
  const lastSavedRef = useRef<T>(data);
  const [isSaving, setIsSaving] = useState(false);
  const [lastSaved, setLastSaved] = useState<Date | null>(null);

  const save = useCallback(async (dataToSave: T) => {
    // Skip if data hasn't changed
    if (JSON.stringify(dataToSave) === JSON.stringify(lastSavedRef.current)) {
      return;
    }

    setIsSaving(true);
    try {
      await onSave(dataToSave);
      lastSavedRef.current = dataToSave;
      setLastSaved(new Date());
    } catch (error) {
      console.error('Auto-save failed:', error);
      // Handle error (show notification, etc.)
    } finally {
      setIsSaving(false);
    }
  }, [onSave]);

  useEffect(() => {
    // Clear existing timeout
    if (timeoutRef.current) {
      clearTimeout(timeoutRef.current);
    }

    // Set new timeout
    timeoutRef.current = setTimeout(() => {
      save(data);
    }, delay);

    // Cleanup
    return () => {
      if (timeoutRef.current) {
        clearTimeout(timeoutRef.current);
      }
    };
  }, [data, delay, save]);

  // Save on unmount
  useEffect(() => {
    return () => {
      if (timeoutRef.current) {
        clearTimeout(timeoutRef.current);
      }
      // Save immediately on unmount if there are unsaved changes
      if (JSON.stringify(data) !== JSON.stringify(lastSavedRef.current)) {
        save(data);
      }
    };
  }, []);

  return { isSaving, lastSaved };
};
```

### Save Strategy

#### Local Save (localStorage)

```typescript
// Save to localStorage as backup
const saveToLocalStorage = (key: string, data: any) => {
  try {
    localStorage.setItem(key, JSON.stringify({
      data,
      timestamp: new Date().toISOString(),
    }));
  } catch (error) {
    console.error('Failed to save to localStorage:', error);
  }
};

// Load from localStorage
const loadFromLocalStorage = <T>(key: string): T | null => {
  try {
    const stored = localStorage.getItem(key);
    if (!stored) return null;
    
    const parsed = JSON.parse(stored);
    return parsed.data as T;
  } catch (error) {
    console.error('Failed to load from localStorage:', error);
    return null;
  }
};
```

#### Remote Save (API)

```typescript
// Auto-save service
class AutoSaveService {
  async saveDraft(postId: string, content: PostContent): Promise<void> {
    await apiClient.put(`/posts/${postId}/draft`, content);
  }

  async getDraft(postId: string): Promise<PostContent | null> {
    try {
      const response = await apiClient.get(`/posts/${postId}/draft`);
      return response.data;
    } catch (error) {
      if (error.statusCode === 404) {
        return null; // No draft exists
      }
      throw error;
    }
  }
}
```

#### Conflict Resolution

```typescript
// Handle conflicts when saving
const handleSaveWithConflict = async (
  localData: PostContent,
  remoteData: PostContent
): Promise<PostContent> => {
  // Compare timestamps
  const localTime = new Date(localData.updatedAt);
  const remoteTime = new Date(remoteData.updatedAt);

  if (localTime > remoteTime) {
    // Local is newer, use local
    return localData;
  } else if (remoteTime > localTime) {
    // Remote is newer, show conflict resolution UI
    return await resolveConflict(localData, remoteData);
  }

  // Same timestamp, merge if possible
  return mergeData(localData, remoteData);
};

// Conflict resolution UI
const resolveConflict = async (
  local: PostContent,
  remote: PostContent
): Promise<PostContent> => {
  // Show modal with options:
  // - Use local version
  // - Use remote version
  // - Merge both
  // Let user decide
  return new Promise((resolve) => {
    // Show conflict resolution modal
    showConflictModal({
      local,
      remote,
      onResolve: resolve,
    });
  });
};
```

## User Experience

### Visual Feedback

```typescript
// AutoSaveIndicator component
interface AutoSaveIndicatorProps {
  isSaving: boolean;
  lastSaved: Date | null;
  hasUnsavedChanges: boolean;
}

export const AutoSaveIndicator: React.FC<AutoSaveIndicatorProps> = ({
  isSaving,
  lastSaved,
  hasUnsavedChanges,
}) => {
  if (isSaving) {
    return (
      <div className="auto-save-indicator saving">
        <Spinner size="small" />
        <span>Saving...</span>
      </div>
    );
  }

  if (lastSaved && !hasUnsavedChanges) {
    return (
      <div className="auto-save-indicator saved">
        <CheckIcon />
        <span>Saved {formatRelativeTime(lastSaved)}</span>
      </div>
    );
  }

  if (hasUnsavedChanges) {
    return (
      <div className="auto-save-indicator unsaved">
        <span>Unsaved changes</span>
      </div>
    );
  }

  return null;
};
```

### Error Handling

```typescript
// Enhanced auto-save hook with error handling
export const useAutoSave = <T>(
  data: T,
  onSave: (data: T) => Promise<void>,
  delay: number = 2000
) => {
  const [error, setError] = useState<Error | null>(null);
  const [retryCount, setRetryCount] = useState(0);

  const save = useCallback(async (dataToSave: T, retry = 0) => {
    try {
      setError(null);
      await onSave(dataToSave);
      setRetryCount(0);
    } catch (err) {
      const error = err as Error;
      setError(error);

      // Retry logic
      if (retry < 3) {
        setTimeout(() => {
          save(dataToSave, retry + 1);
        }, 1000 * (retry + 1)); // Exponential backoff
      } else {
        // Show error notification
        showErrorNotification('Failed to auto-save. Changes saved locally.');
        // Save to localStorage as backup
        saveToLocalStorage('draft-backup', dataToSave);
      }
    }
  }, [onSave]);

  return { error, retryCount };
};
```

### Recovery

```typescript
// Recover unsaved changes on page load
export const useDraftRecovery = <T>(
  draftKey: string,
  onRecover: (data: T) => void
) => {
  useEffect(() => {
    // Check for unsaved draft in localStorage
    const draft = loadFromLocalStorage<T>(draftKey);
    
    if (draft) {
      // Show recovery prompt
      const shouldRecover = confirm(
        'You have unsaved changes. Would you like to recover them?'
      );
      
      if (shouldRecover) {
        onRecover(draft);
      } else {
        // Clear draft
        localStorage.removeItem(draftKey);
      }
    }
  }, [draftKey, onRecover]);
};
```

## Technical Details

### State Management

```typescript
// Complete auto-save implementation
export const useEditorAutoSave = (postId: string) => {
  const [content, setContent] = useState<PostContent>({
    title: '',
    body: '',
  });
  const [isDirty, setIsDirty] = useState(false);

  // Load initial content
  useEffect(() => {
    const loadContent = async () => {
      // Try to load draft first
      const draft = await autoSaveService.getDraft(postId);
      if (draft) {
        setContent(draft);
        setIsDirty(true);
      } else {
        // Load published content
        const published = await postService.getPost(postId);
        setContent(published);
      }
    };
    loadContent();
  }, [postId]);

  // Track changes
  const handleChange = (newContent: PostContent) => {
    setContent(newContent);
    setIsDirty(true);
  };

  // Auto-save
  const { isSaving, lastSaved } = useAutoSave(
    content,
    async (data) => {
      await autoSaveService.saveDraft(postId, data);
      setIsDirty(false);
    },
    2000 // 2 second debounce
  );

  // Save on page unload
  useEffect(() => {
    const handleBeforeUnload = (e: BeforeUnloadEvent) => {
      if (isDirty) {
        e.preventDefault();
        e.returnValue = '';
        // Save synchronously
        autoSaveService.saveDraft(postId, content);
      }
    };

    window.addEventListener('beforeunload', handleBeforeUnload);
    return () => {
      window.removeEventListener('beforeunload', handleBeforeUnload);
    };
  }, [postId, content, isDirty]);

  return {
    content,
    handleChange,
    isSaving,
    lastSaved,
    isDirty,
  };
};
```

### API Integration

```typescript
// Backend endpoint for draft saving
// POST /api/posts/:id/draft
export const saveDraftController = async (req: Request, res: Response) => {
  const { id } = req.params;
  const draft = req.body;

  // Save draft (separate from published post)
  await prisma.postDraft.upsert({
    where: { postId: id },
    update: {
      content: draft,
      updatedAt: new Date(),
    },
    create: {
      postId: id,
      content: draft,
    },
  });

  res.json({ success: true });
};
```

## Code Example

### Complete Editor Component

```typescript
const PostEditor: React.FC<{ postId: string }> = ({ postId }) => {
  const {
    content,
    handleChange,
    isSaving,
    lastSaved,
    isDirty,
  } = useEditorAutoSave(postId);

  return (
    <div className="post-editor">
      <AutoSaveIndicator
        isSaving={isSaving}
        lastSaved={lastSaved}
        hasUnsavedChanges={isDirty}
      />
      
      <input
        value={content.title}
        onChange={(e) => handleChange({ ...content, title: e.target.value })}
        placeholder="Post title"
      />
      
      <textarea
        value={content.body}
        onChange={(e) => handleChange({ ...content, body: e.target.value })}
        placeholder="Post content"
      />
    </div>
  );
};
```

## For AI Agents

When implementing auto-save:
- Use debouncing (2-3 seconds) to avoid excessive API calls
- Save to localStorage as backup
- Show clear visual feedback (saving/saved/error states)
- Handle network errors gracefully with retry logic
- Save on page unload/before navigation
- Implement conflict resolution for collaborative editing
- Track dirty state to avoid unnecessary saves
- Provide manual save option as fallback
- Store drafts separately from published content
- Clear drafts after successful publish
- Handle concurrent edits appropriately

