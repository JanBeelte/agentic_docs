# Interaction Patterns

This document describes common interaction patterns used throughout the React application.

## Common Patterns

### Forms

#### Input Validation

```typescript
import { useForm } from 'react-hook-form';

const Form = () => {
  const { register, handleSubmit, formState: { errors } } = useForm();

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <label htmlFor="email">Email</label>
        <input
          id="email"
          type="email"
          {...register('email', {
            required: 'Email is required',
            pattern: {
              value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
              message: 'Invalid email address',
            },
          })}
          aria-invalid={!!errors.email}
        />
        {errors.email && (
          <span role="alert" className="error-message">
            {errors.email.message}
          </span>
        )}
      </div>
    </form>
  );
};
```

#### Error Display

- **Inline Errors**: Show below field, red text, icon
- **Error Summary**: Show at top of form for multiple errors
- **Real-time Validation**: Validate on blur, not on every keystroke

#### Success Feedback

```typescript
const SuccessMessage = () => (
  <div className="success-message" role="alert">
    <CheckIcon />
    <span>Form submitted successfully!</span>
  </div>
);
```

### Navigation

#### Menu Patterns

```typescript
// Responsive navigation
const Navigation = () => {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <nav>
      <button
        aria-label="Toggle menu"
        aria-expanded={isOpen}
        onClick={() => setIsOpen(!isOpen)}
      >
        <MenuIcon />
      </button>
      <ul className={isOpen ? 'open' : ''}>
        <li><Link to="/">Home</Link></li>
        <li><Link to="/about">About</Link></li>
      </ul>
    </nav>
  );
};
```

#### Breadcrumbs

```typescript
const Breadcrumbs = ({ items }: { items: BreadcrumbItem[] }) => (
  <nav aria-label="Breadcrumb">
    <ol>
      {items.map((item, index) => (
        <li key={item.path}>
          {index < items.length - 1 ? (
            <Link to={item.path}>{item.label}</Link>
          ) : (
            <span aria-current="page">{item.label}</span>
          )}
        </li>
      ))}
    </ol>
  </nav>
);
```

#### Tabs

```typescript
const Tabs = ({ tabs }: { tabs: Tab[] }) => {
  const [activeTab, setActiveTab] = useState(0);

  return (
    <div role="tablist">
      {tabs.map((tab, index) => (
        <button
          key={tab.id}
          role="tab"
          aria-selected={activeTab === index}
          aria-controls={`panel-${tab.id}`}
          onClick={() => setActiveTab(index)}
        >
          {tab.label}
        </button>
      ))}
      {tabs.map((tab, index) => (
        <div
          key={tab.id}
          id={`panel-${tab.id}`}
          role="tabpanel"
          hidden={activeTab !== index}
        >
          {tab.content}
        </div>
      ))}
    </div>
  );
};
```

### Data Display

#### Lists

```typescript
// Virtualized list for performance
import { FixedSizeList } from 'react-window';

const VirtualizedList = ({ items }: { items: Item[] }) => (
  <FixedSizeList
    height={600}
    itemCount={items.length}
    itemSize={50}
    width="100%"
  >
    {({ index, style }) => (
      <div style={style}>
        <ListItem item={items[index]} />
      </div>
    )}
  </FixedSizeList>
);
```

#### Tables

```typescript
const DataTable = ({ data }: { data: Data[] }) => (
  <table>
    <thead>
      <tr>
        <th>Name</th>
        <th>Email</th>
        <th>Actions</th>
      </tr>
    </thead>
    <tbody>
      {data.map((row) => (
        <tr key={row.id}>
          <td>{row.name}</td>
          <td>{row.email}</td>
          <td>
            <button onClick={() => handleEdit(row.id)}>Edit</button>
          </td>
        </tr>
      ))}
    </tbody>
  </table>
);
```

#### Cards

```typescript
const Card = ({ title, content, actions }: CardProps) => (
  <article className="card">
    <header>
      <h3>{title}</h3>
    </header>
    <div className="card-content">{content}</div>
    {actions && (
      <footer className="card-actions">
        {actions}
      </footer>
    )}
  </article>
);
```

### Actions

#### Buttons

```typescript
// Button variants
<Button variant="primary">Primary</Button>
<Button variant="secondary">Secondary</Button>
<Button variant="danger">Delete</Button>
<Button variant="ghost">Cancel</Button>

// Button states
<Button disabled>Disabled</Button>
<Button loading>Loading...</Button>
```

#### Links

```typescript
// Internal links (React Router)
<Link to="/posts/123">View Post</Link>

// External links
<a href="https://example.com" target="_blank" rel="noopener noreferrer">
  External Link
</a>
```

#### Modals

```typescript
const Modal = ({ isOpen, onClose, children }: ModalProps) => {
  useEffect(() => {
    if (isOpen) {
      document.body.style.overflow = 'hidden';
    }
    return () => {
      document.body.style.overflow = 'unset';
    };
  }, [isOpen]);

  if (!isOpen) return null;

  return (
    <div className="modal-overlay" onClick={onClose}>
      <div
        className="modal-content"
        onClick={(e) => e.stopPropagation()}
        role="dialog"
        aria-modal="true"
      >
        <button
          className="modal-close"
          onClick={onClose}
          aria-label="Close modal"
        >
          ×
        </button>
        {children}
      </div>
    </div>
  );
};
```

## Loading States

### Skeleton Screens

Use for content that's loading:

```typescript
const SkeletonLoader = () => (
  <div className="skeleton">
    <div className="skeleton-header" />
    <div className="skeleton-content">
      <div className="skeleton-line" />
      <div className="skeleton-line" />
    </div>
  </div>
);
```

### Spinners

Use for actions in progress:

```typescript
const Spinner = ({ size = 'medium' }: { size?: 'small' | 'medium' | 'large' }) => (
  <div className={`spinner spinner-${size}`} role="status" aria-label="Loading">
    <span className="sr-only">Loading...</span>
  </div>
);
```

### Progress Indicators

Use for multi-step processes:

```typescript
const ProgressBar = ({ steps, currentStep }: ProgressProps) => (
  <div className="progress-bar" role="progressbar" aria-valuenow={currentStep} aria-valuemax={steps.length}>
    {steps.map((step, index) => (
      <div
        key={step.id}
        className={`progress-step ${index <= currentStep ? 'completed' : ''}`}
      >
        {step.label}
      </div>
    ))}
  </div>
);
```

## Feedback Patterns

### Toast Notifications

```typescript
// Toast context
const ToastProvider = ({ children }: { children: React.ReactNode }) => {
  const [toasts, setToasts] = useState<Toast[]>([]);

  const addToast = (toast: Omit<Toast, 'id'>) => {
    const id = Date.now();
    setToasts((prev) => [...prev, { ...toast, id }]);
    setTimeout(() => removeToast(id), 5000);
  };

  return (
    <ToastContext.Provider value={{ addToast }}>
      {children}
      <ToastContainer toasts={toasts} />
    </ToastContext.Provider>
  );
};

// Usage
const { addToast } = useToast();
addToast({
  type: 'success',
  message: 'Item saved successfully',
});
```

### Inline Messages

```typescript
const InlineMessage = ({ type, message }: MessageProps) => (
  <div className={`inline-message inline-message-${type}`} role="alert">
    {type === 'error' && <ErrorIcon />}
    {type === 'success' && <SuccessIcon />}
    <span>{message}</span>
  </div>
);
```

### Banner Messages

```typescript
const Banner = ({ type, message, onDismiss }: BannerProps) => (
  <div className={`banner banner-${type}`} role="alert">
    <span>{message}</span>
    {onDismiss && (
      <button onClick={onDismiss} aria-label="Dismiss">
        ×
      </button>
    )}
  </div>
);
```

## Code Examples

### Complete Form Pattern

```typescript
const ContactForm = () => {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm();
  const [success, setSuccess] = useState(false);

  const onSubmit = async (data: FormData) => {
    try {
      await submitForm(data);
      setSuccess(true);
    } catch (error) {
      // Handle error
    }
  };

  if (success) {
    return <SuccessMessage />;
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <label htmlFor="name">Name</label>
        <input
          id="name"
          {...register('name', { required: 'Name is required' })}
          aria-invalid={!!errors.name}
        />
        {errors.name && (
          <span role="alert" className="error">{errors.name.message}</span>
        )}
      </div>
      
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? <Spinner /> : 'Submit'}
      </button>
    </form>
  );
};
```

## For AI Agents

When implementing interactions:
- Use React Hook Form for form handling
- Show validation errors inline with fields
- Use skeleton loaders for content loading
- Use spinners for action loading
- Implement toast notifications for success/error feedback
- Use modals for important actions (delete, confirm)
- Ensure all interactive elements are keyboard accessible
- Add proper ARIA attributes for screen readers
- Use consistent button styles and variants
- Implement proper focus management in modals
- Use React Router Link for internal navigation
- Add loading states to async operations
- Provide clear error messages
- Use consistent spacing and styling

