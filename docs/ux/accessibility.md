# Accessibility Guidelines

This document outlines accessibility standards and guidelines following WCAG 2.1 Level AA.

## Standards

- **WCAG Level**: AA (minimum), AAA (where possible)
- **Compliance**: Required for all features
- **Testing**: Automated and manual testing required

## Accessibility Principles

### Perceivable

- **Text Alternatives**: All images have alt text
- **Captions**: Videos have captions
- **Color**: Don't rely on color alone to convey information
- **Contrast**: Minimum 4.5:1 for text, 3:1 for UI components

### Operable

- **Keyboard Accessible**: All functionality available via keyboard
- **No Seizures**: No content flashes more than 3 times per second
- **Navigation**: Clear navigation and skip links
- **Focus Management**: Visible focus indicators

### Understandable

- **Readable**: Language is clear and simple
- **Predictable**: Consistent navigation and functionality
- **Input Assistance**: Clear error messages and help text

### Robust

- **Valid HTML**: Semantic HTML structure
- **ARIA**: Proper ARIA attributes where needed
- **Compatible**: Works with assistive technologies

## Implementation Guidelines

### Semantic HTML

```typescript
// Good: Semantic HTML
<header>
  <nav>
    <ul>
      <li><a href="/">Home</a></li>
    </ul>
  </nav>
</header>

<main>
  <article>
    <h1>Article Title</h1>
    <p>Content</p>
  </article>
</main>

// Bad: Div soup
<div>
  <div>
    <div>Home</div>
  </div>
</div>
```

### Keyboard Navigation

All interactive elements must be keyboard accessible:

```typescript
// Button component with keyboard support
const Button: React.FC<ButtonProps> = ({ onClick, children, ...props }) => {
  const handleKeyDown = (e: React.KeyboardEvent) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      onClick?.();
    }
  };

  return (
    <button
      onClick={onClick}
      onKeyDown={handleKeyDown}
      {...props}
    >
      {children}
    </button>
  );
};
```

### Focus Management

```typescript
// Focus trap for modals
const Modal: React.FC<ModalProps> = ({ isOpen, onClose, children }) => {
  const modalRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (isOpen && modalRef.current) {
      const firstFocusable = modalRef.current.querySelector(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      ) as HTMLElement;
      firstFocusable?.focus();
    }
  }, [isOpen]);

  return (
    <div
      ref={modalRef}
      role="dialog"
      aria-modal="true"
      aria-labelledby="modal-title"
    >
      {children}
    </div>
  );
};
```

### Screen Readers

#### ARIA Labels

```typescript
// Icon button with aria-label
<button aria-label="Close dialog">
  <CloseIcon />
</button>

// Form with aria-describedby
<label htmlFor="email">Email</label>
<input
  id="email"
  type="email"
  aria-describedby="email-error email-help"
  aria-invalid={hasError}
/>
<span id="email-error" role="alert">
  {error}
</span>
<span id="email-help">
  We'll never share your email
</span>
```

#### Live Regions

```typescript
// Announce dynamic content changes
<div aria-live="polite" aria-atomic="true" className="sr-only">
  {announcement}
</div>

// Screen reader only class
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

### Color Contrast

Minimum contrast ratios:
- **Normal Text**: 4.5:1
- **Large Text (18pt+)**: 3:1
- **UI Components**: 3:1

```typescript
// Use theme colors that meet contrast requirements
const theme = {
  colors: {
    text: '#212529', // High contrast
    textMuted: '#6C757D', // Still meets 4.5:1 on white
    background: '#FFFFFF',
  },
};
```

### Text Alternatives

```typescript
// Images with descriptive alt text
<img
  src="/user-avatar.jpg"
  alt="Profile picture of John Doe"
/>

// Decorative images
<img
  src="/decoration.jpg"
  alt=""
  role="presentation"
/>

// Icons with aria-label
<IconButton aria-label="Delete item">
  <DeleteIcon />
</IconButton>
```

### Form Accessibility

```typescript
const AccessibleForm = () => {
  const [errors, setErrors] = useState<Record<string, string>>({});

  return (
    <form>
      <div>
        <label htmlFor="username">Username</label>
        <input
          id="username"
          type="text"
          aria-required="true"
          aria-invalid={!!errors.username}
          aria-describedby={errors.username ? 'username-error' : undefined}
        />
        {errors.username && (
          <span id="username-error" role="alert">
            {errors.username}
          </span>
        )}
      </div>
    </form>
  );
};
```

## React Accessibility Patterns

### Skip Links

```typescript
// Skip to main content link
<a href="#main-content" className="skip-link">
  Skip to main content
</a>

<main id="main-content" tabIndex={-1}>
  {/* Content */}
</main>
```

### Error Announcements

```typescript
const FormWithErrors = () => {
  const [error, setError] = useState<string | null>(null);

  return (
    <>
      {error && (
        <div role="alert" aria-live="assertive">
          {error}
        </div>
      )}
      <form>
        {/* Form fields */}
      </form>
    </>
  );
};
```

### Loading States

```typescript
const LoadingComponent = () => {
  return (
    <div role="status" aria-live="polite">
      <span className="sr-only">Loading content</span>
      <Spinner />
    </div>
  );
};
```

## Testing

### Automated Testing

```typescript
// Jest + @testing-library/jest-dom
import { render, screen } from '@testing-library/react';
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

test('should have no accessibility violations', async () => {
  const { container } = render(<MyComponent />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### Manual Testing

1. **Keyboard Navigation**: Test all functionality with keyboard only
2. **Screen Reader**: Test with NVDA (Windows) or VoiceOver (Mac)
3. **Color Contrast**: Use tools like WebAIM Contrast Checker
4. **Focus Indicators**: Verify all interactive elements have visible focus

### Tools

- **axe DevTools**: Browser extension
- **WAVE**: Web accessibility evaluation tool
- **Lighthouse**: Accessibility audit
- **Screen Readers**: NVDA, VoiceOver, JAWS

## Common Issues and Solutions

### Issue: Missing Alt Text

```typescript
// Bad
<img src="/photo.jpg" />

// Good
<img src="/photo.jpg" alt="Description of image" />
```

### Issue: Non-semantic HTML

```typescript
// Bad
<div onClick={handleClick}>Click me</div>

// Good
<button onClick={handleClick}>Click me</button>
```

### Issue: Missing Form Labels

```typescript
// Bad
<input type="text" placeholder="Email" />

// Good
<label htmlFor="email">Email</label>
<input id="email" type="email" />
```

## For AI Agents

When implementing features:
- Use semantic HTML elements (`<button>`, `<nav>`, `<main>`, etc.)
- Add `aria-label` to icon-only buttons
- Ensure all images have descriptive `alt` text
- Use `aria-describedby` to link form fields with error messages
- Implement keyboard navigation for all interactive elements
- Add visible focus indicators (2px outline)
- Use `role` attributes appropriately (`role="alert"`, `role="dialog"`)
- Ensure color contrast meets WCAG AA standards
- Test with screen readers (NVDA/VoiceOver)
- Use `aria-live` regions for dynamic content
- Provide skip links for main content
- Use `aria-required` for required form fields
- Test keyboard-only navigation
- Run automated accessibility tests (axe, Lighthouse)

