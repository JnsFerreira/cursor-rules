# General Engineering Instructions

## Core Philosophy

Engineering excellence comes from clarity, simplicity, and consistency. These general instructions apply to all engineering work.

## Clarity Over Cleverness

### Write for Humans

**Code is read 10x more than it's written:**

```python
# Good: Clear and obvious
def calculate_total_revenue(orders: List[Order]) -> Decimal:
    """Calculate total revenue from all orders."""
    return sum(order.total_amount for order in orders)

# Bad: Clever but unclear
def calc(ords):  # ❌ What does this do?
    return sum(o.a for o in ords)
```

### Explicit Over Implicit

```python
# Good: Explicit
if customer.is_active and customer.has_valid_payment_method:
    process_order(customer, order)

# Bad: Implicit (relies on truthiness)
if customer.is_active and customer.payment_method:  # ❌ What if payment_method is empty string?
    process_order(customer, order)
```

## Simplicity First

### The Simplest Solution

- The simplest solution that works is usually the best
- Avoid premature optimization
- Don't add complexity until you need it
- Remove code that isn't being used

### YAGNI (You Aren't Gonna Need It)

```python
# Bad: Over-engineered for future needs
class OrderProcessor:
    def __init__(self, strategy: ProcessingStrategy, validator: Validator, 
                 logger: Logger, metrics: MetricsCollector, ...):  # ❌ Too many abstractions
        pass

# Good: Simple and sufficient
class OrderProcessor:
    def process(self, order: Order) -> Result:
        """Process an order."""
        if not self.validate(order):
            return Result.error("Invalid order")
        return self.execute(order)
```

## Consistency Matters

### Follow Established Patterns

- Follow existing patterns in the codebase
- Use consistent naming conventions
- Maintain consistent code style
- When in doubt, match existing code

### Naming Conventions

```python
# Consistent naming
class CustomerAccount:  # PascalCase for classes
    def get_balance(self):  # snake_case for methods
        pass

customer_id = 123  # snake_case for variables
MAX_RETRIES = 3  # UPPER_SNAKE_CASE for constants
```

## Documentation as Code

### Self-Documenting Code

Code should be self-documenting through clear naming:

```python
# Good: Self-documenting
def send_welcome_email_to_new_customer(customer: Customer) -> None:
    """Send welcome email to a newly registered customer."""
    email = create_welcome_email(customer)
    email_service.send(customer.email, email)

# Bad: Needs explanation
def send(c: Customer):  # ❌ What email? What type?
    e = create(c)
    es.send(c.e, e)
```

### Comments Explain Why

Comments should explain "why", not "what":

```python
# Good: Explains why
# Using merge instead of append to handle duplicate customer_ids
# that may exist in the source system due to data migration issues
df_result = df_source.merge(df_target, on='customer_id', how='outer')

# Bad: Explains what (code already shows this)
# Merge the source dataframe with the target dataframe on customer_id
df_result = df_source.merge(df_target, on='customer_id', how='outer')  # ❌
```

## Error Handling

### Fail Fast, Fail Clearly

```python
# Good: Clear error messages
def process_order(order: Order) -> Result:
    if not order.items:
        raise ValueError("Order must contain at least one item")
    
    if order.total_amount <= 0:
        raise ValueError(f"Order total must be positive, got {order.total_amount}")
    
    # Process order...
```

### Use Specific Exceptions

```python
# Good: Specific exception types
class CustomerNotFoundError(Exception):
    """Raised when a customer cannot be found."""
    pass

def get_customer(customer_id: int) -> Customer:
    customer = db.find_customer(customer_id)
    if not customer:
        raise CustomerNotFoundError(f"Customer {customer_id} not found")
    return customer
```

## Testing

### Test Behavior, Not Implementation

```python
# Good: Test behavior
def test_process_order_creates_shipment():
    order = create_test_order()
    result = process_order(order)
    
    assert result.success
    assert result.shipment_id is not None
    assert shipment_exists(result.shipment_id)

# Bad: Test implementation details
def test_process_order_calls_create_shipment():
    order = create_test_order()
    with patch('module.create_shipment') as mock_create:
        process_order(order)
        mock_create.assert_called_once()  # ❌ Tests how, not what
```

### One Assert Per Test (When Possible)

```python
# Good: Focused test
def test_calculate_total_includes_tax():
    order = Order(items=[Item(price=100)], tax_rate=0.1)
    total = calculate_total(order)
    assert total == 110

# Less ideal: Multiple concerns
def test_order_calculation():
    order = Order(items=[Item(price=100)], tax_rate=0.1)
    total = calculate_total(order)
    assert total == 110
    assert order.status == 'processed'  # ❌ Different concern
    assert order.shipment_id is not None  # ❌ Different concern
```

## Version Control

### Meaningful Commit Messages

```bash
# Good: Clear commit message
git commit -m "Add customer email validation

- Validate email format on registration
- Return clear error message for invalid emails
- Add tests for email validation logic"

# Bad: Vague commit message
git commit -m "fix stuff"  # ❌
```

### Atomic Commits

- One logical change per commit
- Commit related changes together
- Don't mix refactoring with feature changes
- Keep commits focused

## Code Review

### Review Checklist

- [ ] Code is clear and readable
- [ ] Follows project conventions
- [ ] Has appropriate tests
- [ ] Handles errors appropriately
- [ ] No security issues
- [ ] Performance considerations addressed
- [ ] Documentation updated if needed

### Review Feedback

- Be constructive and respectful
- Explain why, not just what
- Suggest alternatives, don't just criticize
- Approve when ready, request changes when needed

## Performance

### Optimization Principles

1. **Measure First**: Profile before optimizing
2. **Optimize the Critical Path**: Focus on bottlenecks
3. **Make It Work, Make It Right, Make It Fast**: In that order
4. **Premature Optimization**: Is the root of all evil

```python
# Good: Measure first
import time

start = time.time()
result = expensive_operation()
duration = time.time() - start

if duration > 1.0:  # Only optimize if actually slow
    result = optimized_operation()
```

## Security

### Security First

- Never trust user input
- Validate and sanitize all inputs
- Use parameterized queries
- Keep dependencies updated
- Follow principle of least privilege
- Don't log sensitive information
- Use secure defaults

```python
# Good: Validate input
def process_user_input(user_input: str) -> str:
    if not user_input:
        raise ValueError("Input cannot be empty")
    
    # Sanitize input
    sanitized = html.escape(user_input)
    
    # Validate length
    if len(sanitized) > MAX_INPUT_LENGTH:
        raise ValueError(f"Input too long (max {MAX_INPUT_LENGTH} characters)")
    
    return sanitized
```

## Code Organization

### Project Structure

Organize code logically:

```
project/
├── src/
│   ├── core/          # Core business logic
│   ├── api/           # API endpoints
│   ├── data/          # Data access layer
│   ├── utils/         # Utility functions
│   └── config/        # Configuration
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── docs/
└── README.md
```

### Module Organization

```python
# Good: Organized module
"""
Customer management module.

This module handles customer-related operations including
registration, authentication, and profile management.
"""

from typing import Optional
from datetime import datetime

# Constants
MAX_CUSTOMER_NAME_LENGTH = 255

# Classes
class Customer:
    """Represents a customer in the system."""
    pass

# Functions
def create_customer(name: str, email: str) -> Customer:
    """Create a new customer."""
    pass
```

## Communication

### Code as Communication

- Code communicates intent
- Clear names communicate purpose
- Structure communicates organization
- Comments communicate why

### Documentation

- Write documentation for users, not for yourself
- Include examples
- Keep it up to date
- Document the "why" behind decisions

## Final Thoughts

> "Any fool can write code that a computer can understand. Good programmers write code that humans can understand." - Martin Fowler

Remember:
- **Clarity** is more important than cleverness
- **Simplicity** beats complexity
- **Consistency** enables team productivity
- **Testing** prevents production issues
- **Security** is not optional

We are craftspeople. Our code is our craft. Make it something you're proud of.
