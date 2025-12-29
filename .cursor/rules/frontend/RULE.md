# Frontend Engineering Rules

## Core Principles

Frontend development is about creating fast, accessible, and delightful user experiences. Follow these best practices to build maintainable frontend applications.

## User Experience First

### Performance is a Feature
- **Core Web Vitals**: LCP < 2.5s, FID < 100ms, CLS < 0.1
- **First Contentful Paint**: < 1.8s
- **Time to Interactive**: < 3.8s
- Optimize images and assets
- Minimize JavaScript bundle size
- Use code splitting and lazy loading

### Accessibility is Not Optional
- **WCAG 2.1 AA**: Minimum compliance standard
- Semantic HTML elements
- Proper ARIA labels
- Keyboard navigation
- Screen reader compatibility
- Color contrast ratios

### Mobile-First Design
- Design for mobile, enhance for desktop
- Touch-friendly targets (min 44x44px)
- Responsive layouts
- Test on real devices

## React Best Practices

### Component Design

#### Single Responsibility
Each component should do one thing well:

```typescript
// Good: Focused component
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary';
  disabled?: boolean;
}

export const Button: React.FC<ButtonProps> = ({ 
  label, 
  onClick, 
  variant = 'primary',
  disabled = false
}) => {
  return (
    <button 
      className={`btn btn-${variant}`}
      onClick={onClick}
      disabled={disabled}
      aria-label={label}
    >
      {label}
    </button>
  );
};
```

#### Composition Over Configuration
Build complex UIs from simple components:

```typescript
// Good: Composable components
<Card>
  <CardHeader>
    <CardTitle>User Profile</CardTitle>
  </CardHeader>
  <CardBody>
    <UserInfo user={user} />
  </CardBody>
  <CardFooter>
    <Button onClick={handleSave}>Save</Button>
  </CardFooter>
</Card>
```

### Hooks Best Practices

#### Custom Hooks
Extract reusable logic:

```typescript
function useUserData(userId: string) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    let cancelled = false;
    
    fetchUser(userId)
      .then(data => {
        if (!cancelled) {
          setUser(data);
          setLoading(false);
        }
      })
      .catch(err => {
        if (!cancelled) {
          setError(err);
          setLoading(false);
        }
      });

    return () => {
      cancelled = true;
    };
  }, [userId]);

  return { user, loading, error };
}
```

#### Hook Rules
- Only call hooks at the top level
- Only call hooks from React functions
- Use exhaustive-deps ESLint rule
- Clean up effects (return cleanup functions)

### State Management

#### Local State
Keep state as close to where it's used:

```typescript
// Good: Local state for component-specific data
function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>
        Count: {count}
      </button>
    </div>
  );
}
```

#### Global State
Use Context for theme, auth, user preferences:

```typescript
// Good: Context for app-wide state
const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}
```

### Performance Optimization

#### Memoization
Use React.memo, useMemo, and useCallback appropriately:

```typescript
// Good: Memoize expensive computation
const ExpensiveComponent = React.memo(({ data }: { data: Data[] }) => {
  const expensiveValue = useMemo(() => {
    return data.reduce((acc, item) => acc + item.value, 0);
  }, [data]);

  const handleClick = useCallback(() => {
    doSomething(expensiveValue);
  }, [expensiveValue]);

  return <div onClick={handleClick}>{expensiveValue}</div>;
});
```

#### Code Splitting
Lazy load routes and heavy components:

```typescript
// Good: Lazy load route
const Dashboard = lazy(() => import('./Dashboard'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
      </Routes>
    </Suspense>
  );
}
```

## TypeScript Best Practices

### Type Safety
Use TypeScript effectively:

```typescript
// Good: Proper typing
interface User {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

interface UserCardProps {
  user: User;
  onSelect: (user: User) => void;
}

// Bad: Using any
function processData(data: any) {  // ❌
  return data.value;
}

// Good: Use unknown when type is truly unknown
function processData(data: unknown) {
  if (typeof data === 'object' && data !== null && 'value' in data) {
    return (data as { value: number }).value;
  }
  throw new Error('Invalid data');
}
```

### Type Definitions
Create shared types:

```typescript
// types/index.ts
export interface ApiResponse<T> {
  data: T;
  errors: ApiError[];
  meta: {
    timestamp: string;
    version: string;
  };
}

export interface ApiError {
  code: string;
  message: string;
  field?: string;
}
```

## Code Organization

### File Structure
```
src/
├── components/
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx
│   │   ├── Button.styles.ts
│   │   └── index.ts
│   └── UserCard/
├── hooks/
│   ├── useUserData.ts
│   └── useDebounce.ts
├── utils/
│   ├── formatDate.ts
│   └── validateEmail.ts
├── types/
│   └── index.ts
├── constants/
│   └── index.ts
└── App.tsx
```

### Import Organization
```typescript
// 1. External libraries
import React, { useState, useEffect } from 'react';
import { useQuery } from '@tanstack/react-query';

// 2. Internal modules
import { Button } from '@/components/Button';
import { useUserData } from '@/hooks/useUserData';

// 3. Relative imports
import './Component.css';
```

## Testing

### Unit Testing
Test component behavior, not implementation:

```typescript
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

test('button calls onClick when clicked', () => {
  const handleClick = jest.fn();
  render(<Button onClick={handleClick} label="Click me" />);
  
  fireEvent.click(screen.getByText('Click me'));
  expect(handleClick).toHaveBeenCalledTimes(1);
});
```

### Integration Testing
Test component interactions and data flow:

```typescript
test('user can submit form', async () => {
  render(<UserForm />);
  
  fireEvent.change(screen.getByLabelText('Name'), {
    target: { value: 'John Doe' }
  });
  fireEvent.click(screen.getByText('Submit'));
  
  await waitFor(() => {
    expect(screen.getByText('Success')).toBeInTheDocument();
  });
});
```

## Accessibility (a11y)

### Semantic HTML
Use semantic elements:

```typescript
// Good: Semantic HTML
<nav>
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
  </ul>
</nav>

<main>
  <article>
    <h1>Article Title</h1>
    <p>Article content...</p>
  </article>
</main>

// Bad: Divs everywhere
<div>  {/* ❌ Should be <nav> */}
  <div>  {/* ❌ Should be <ul> */}
    <div>Home</div>  {/* ❌ Should be <li><a> */}
  </div>
</div>
```

### ARIA Labels
Use ARIA when semantic HTML isn't enough:

```typescript
// Good: ARIA label for icon button
<button onClick={handleClose} aria-label="Close dialog">
  <CloseIcon />
</button>

// Good: ARIA live region for dynamic content
<div role="status" aria-live="polite" aria-atomic="true">
  {statusMessage}
</div>
```

### Keyboard Navigation
Ensure all interactive elements are keyboard accessible:

```typescript
// Good: Keyboard handlers
<div
  role="button"
  tabIndex={0}
  onClick={handleClick}
  onKeyDown={(e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      handleClick();
    }
  }}
>
  Click me
</div>
```

## CSS and Styling

### CSS Methodology
Use consistent naming:

```typescript
// CSS Modules
.button {
  padding: 1rem;
  background: blue;
}

.buttonPrimary {
  background: darkblue;
}

// Styled Components
const Button = styled.button<{ variant: 'primary' | 'secondary' }>`
  padding: ${props => props.theme.spacing.md};
  background: ${props => 
    props.variant === 'primary' 
      ? props.theme.colors.primary 
      : props.theme.colors.secondary
  };
`;
```

### Responsive Design
Mobile-first approach:

```css
/* Mobile first */
.container {
  padding: 1rem;
}

/* Tablet and up */
@media (min-width: 768px) {
  .container {
    padding: 2rem;
  }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .container {
    padding: 3rem;
    max-width: 1200px;
    margin: 0 auto;
  }
}
```

## Error Handling

### Error Boundaries
Catch component errors:

```typescript
class ErrorBoundary extends React.Component<
  { children: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    logErrorToService(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback />;
    }
    return this.props.children;
  }
}
```

### API Error Handling
Handle loading, success, and error states:

```typescript
function UserProfile({ userId }: { userId: string }) {
  const { data, error, isLoading } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId)
  });

  if (isLoading) return <Loading />;
  if (error) return <ErrorMessage error={error} />;
  if (!data) return <NotFound />;

  return <UserCard user={data} />;
}
```

## Security

### Input Validation
Validate all user inputs:

```typescript
function validateEmail(email: string): boolean {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}

function EmailInput() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const value = e.target.value;
    setEmail(value);
    
    if (value && !validateEmail(value)) {
      setError('Invalid email format');
    } else {
      setError('');
    }
  };

  return (
    <div>
      <input type="email" value={email} onChange={handleChange} />
      {error && <span className="error">{error}</span>}
    </div>
  );
}
```

### XSS Prevention
- Use React's built-in XSS protection
- Sanitize HTML if using `dangerouslySetInnerHTML`
- Use Content Security Policy (CSP)
- Never use `eval()` or `innerHTML`

## Best Practices Summary

### Do's ✅
- Use semantic HTML
- Implement accessibility features
- Optimize for performance
- Write tests
- Use TypeScript
- Handle errors gracefully
- Validate user inputs
- Keep components small and focused
- Use proper state management
- Document complex logic

### Don'ts ❌
- Don't ignore accessibility
- Don't use `any` type in TypeScript
- Don't skip error handling
- Don't trust user input
- Don't ignore performance
- Don't write untested code
- Don't use inline styles excessively
- Don't ignore mobile users
- Don't skip code reviews

## Final Thoughts

> "The best code is code that doesn't exist. The second best is code that's easy to understand."

Remember:
- **User experience** is the ultimate goal
- **Accessibility** makes your app usable by everyone
- **Performance** directly impacts user satisfaction
- **Testing** gives you confidence to refactor
- **TypeScript** catches errors before runtime

Build interfaces that are fast, accessible, and delightful to use.
