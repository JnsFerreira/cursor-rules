# Python General Best Practices

## The Zen of Python (PEP 20)

```
Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```

## Code Style

### PEP 8 Compliance

Follow PEP 8 style guide:

```python
# Good: PEP 8 compliant
def calculate_total_revenue(orders: list[Order]) -> Decimal:
    """Calculate total revenue from orders."""
    return sum(order.total_amount for order in orders)

# Bad: Not PEP 8 compliant
def calc(ords):  # ❌
    return sum(o.a for o in ords)
```

### Naming Conventions

```python
# Classes: PascalCase
class CustomerAccount:
    pass

# Functions and variables: snake_case
def calculate_total():
    customer_id = 123
    pass

# Constants: UPPER_SNAKE_CASE
MAX_RETRIES = 3
DEFAULT_TIMEOUT = 30

# Private: Leading underscore
def _internal_helper():
    pass

# Name mangling: Double underscore (use sparingly)
class MyClass:
    def __init__(self):
        self.__private = "value"
```

## Type Hints

### Use Type Hints

```python
# Good: Type hints for clarity
from typing import Optional, List, Dict, Any
from datetime import datetime

def process_orders(
    orders: List[Order],
    start_date: datetime,
    end_date: Optional[datetime] = None
) -> Dict[str, Any]:
    """Process orders and return summary."""
    pass

# Good: Type hints for complex types
from typing import Union, Callable

def process_data(
    data: Union[str, bytes],
    processor: Callable[[str], str]
) -> str:
    """Process data using provided processor function."""
    return processor(data)
```

### Type Aliases

```python
# Good: Type aliases for clarity
from typing import Dict, List

UserId = int
OrderDict = Dict[str, Any]
OrderList = List[OrderDict]

def get_user_orders(user_id: UserId) -> OrderList:
    """Get all orders for a user."""
    pass
```

## Functions

### Small and Focused

```python
# Good: Small, focused function
def calculate_tax(amount: Decimal, rate: float) -> Decimal:
    """Calculate tax on an amount."""
    return amount * Decimal(str(rate))

# Bad: Too many responsibilities
def process_order(order_data):  # ❌ Does too much
    # Validate
    # Calculate tax
    # Apply discount
    # Create order
    # Send email
    # Update inventory
    pass
```

### Single Responsibility

```python
# Good: Each function does one thing
def validate_order(order: Order) -> bool:
    """Validate order data."""
    return order.total_amount > 0 and len(order.items) > 0

def calculate_total(order: Order) -> Decimal:
    """Calculate order total."""
    return sum(item.price * item.quantity for item in order.items)

def create_order(order_data: dict) -> Order:
    """Create order from data."""
    if not validate_order(order_data):
        raise ValueError("Invalid order")
    return Order(**order_data)
```

### Function Arguments

```python
# Good: Few arguments
def create_user(email: str, name: str) -> User:
    """Create a new user."""
    pass

# Less ideal: Many arguments
def create_user(email, name, phone, address, city, state, zip_code, country):  # ❌
    pass

# Better: Use dataclass or dict
@dataclass
class UserData:
    email: str
    name: str
    phone: Optional[str] = None
    address: Optional[str] = None

def create_user(user_data: UserData) -> User:
    """Create a new user."""
    pass
```

## Error Handling

### Use Exceptions

```python
# Good: Specific exceptions
class CustomerNotFoundError(Exception):
    """Raised when customer cannot be found."""
    pass

class InvalidOrderError(Exception):
    """Raised when order data is invalid."""
    pass

def get_customer(customer_id: int) -> Customer:
    """Get customer by ID."""
    customer = db.find_customer(customer_id)
    if not customer:
        raise CustomerNotFoundError(f"Customer {customer_id} not found")
    return customer
```

### Exception Handling

```python
# Good: Handle specific exceptions
try:
    result = risky_operation()
except SpecificError as e:
    logger.error(f"Operation failed: {e}", exc_info=True)
    raise ProcessingError(f"Failed to process: {e}") from e
except AnotherError as e:
    logger.warning(f"Non-critical error: {e}")
    result = default_value
finally:
    cleanup_resources()
```

### Never Silence Errors

```python
# Bad: Silencing errors
try:
    risky_operation()
except:  # ❌ Catches everything, hides errors
    pass

# Good: Handle or re-raise
try:
    risky_operation()
except SpecificError as e:
    logger.error(f"Error: {e}", exc_info=True)
    raise  # Re-raise if can't handle
```

## Data Structures

### Use Appropriate Types

```python
# Good: Use dataclasses
from dataclasses import dataclass
from datetime import datetime

@dataclass
class Customer:
    id: int
    name: str
    email: str
    created_at: datetime
    active: bool = True

# Good: Use named tuples for immutable data
from collections import namedtuple

Point = namedtuple('Point', ['x', 'y'])
p = Point(1, 2)

# Good: Use enums for constants
from enum import Enum

class OrderStatus(Enum):
    PENDING = "pending"
    PROCESSING = "processing"
    COMPLETED = "completed"
    CANCELLED = "cancelled"
```

## Comprehensions

### List Comprehensions

```python
# Good: List comprehension
squares = [x**2 for x in range(10) if x % 2 == 0]

# Less readable: Traditional loop
squares = []
for x in range(10):
    if x % 2 == 0:
        squares.append(x**2)  # ❌ More verbose
```

### Dictionary Comprehensions

```python
# Good: Dictionary comprehension
user_dict = {user.id: user.name for user in users}

# Good: With condition
active_users = {
    user.id: user.name 
    for user in users 
    if user.is_active
}
```

## Context Managers

### Use Context Managers

```python
# Good: Context manager for resources
with open('file.txt', 'r') as f:
    content = f.read()

# Good: Custom context manager
from contextlib import contextmanager

@contextmanager
def database_transaction(db):
    """Context manager for database transactions."""
    try:
        yield db
        db.commit()
    except Exception:
        db.rollback()
        raise

# Usage
with database_transaction(db) as transaction_db:
    transaction_db.execute("INSERT INTO ...")
```

## Logging

### Use Logging, Not Print

```python
# Good: Use logging
import logging

logger = logging.getLogger(__name__)

def process_order(order: Order):
    logger.info(f"Processing order {order.id}")
    try:
        result = process(order)
        logger.info(f"Order {order.id} processed successfully")
        return result
    except Exception as e:
        logger.error(f"Failed to process order {order.id}: {e}", exc_info=True)
        raise

# Bad: Using print
def process_order(order: Order):
    print(f"Processing order {order.id}")  # ❌
```

### Logging Levels

```python
logger.debug("Detailed information for debugging")
logger.info("General information")
logger.warning("Warning message")
logger.error("Error occurred")
logger.critical("Critical error")
```

## Testing

### Unit Tests

```python
# tests/test_calculations.py
import unittest
from decimal import Decimal
from app.calculations import calculate_tax

class TestCalculations(unittest.TestCase):
    def test_calculate_tax(self):
        result = calculate_tax(Decimal('100.00'), 0.1)
        self.assertEqual(result, Decimal('10.00'))
    
    def test_calculate_tax_zero_amount(self):
        result = calculate_tax(Decimal('0.00'), 0.1)
        self.assertEqual(result, Decimal('0.00'))
```

### pytest

```python
# tests/test_calculations.py
import pytest
from decimal import Decimal
from app.calculations import calculate_tax

def test_calculate_tax():
    result = calculate_tax(Decimal('100.00'), 0.1)
    assert result == Decimal('10.00')

def test_calculate_tax_zero_amount():
    result = calculate_tax(Decimal('0.00'), 0.1)
    assert result == Decimal('0.00')
```

## Documentation

### Docstrings

```python
def process_customer_data(
    customer_id: int,
    start_date: datetime,
    end_date: datetime
) -> pd.DataFrame:
    """
    Process customer transaction data for the specified date range.
    
    Args:
        customer_id: Unique identifier for the customer
        start_date: Start of the date range (inclusive)
        end_date: End of the date range (inclusive)
    
    Returns:
        DataFrame containing processed customer transactions with columns:
        - transaction_id
        - date
        - amount
        - category
    
    Raises:
        ValueError: If start_date is after end_date
        CustomerNotFoundError: If customer_id doesn't exist
    
    Example:
        >>> df = process_customer_data(
        ...     customer_id=123,
        ...     start_date=datetime(2024, 1, 1),
        ...     end_date=datetime(2024, 1, 31)
        ... )
    """
    pass
```

## Best Practices Summary

### Do's ✅
- Follow PEP 8 style guide
- Use type hints
- Write small, focused functions
- Use appropriate data structures
- Handle errors with exceptions
- Use logging instead of print
- Write tests
- Document with docstrings
- Use comprehensions when appropriate
- Use context managers for resources

### Don'ts ❌
- Don't ignore PEP 8
- Don't skip type hints
- Don't write functions that do too much
- Don't silence errors
- Don't use print for logging
- Don't skip tests
- Don't ignore docstrings
- Don't use mutable default arguments
- Don't modify lists while iterating
- Don't ignore linter warnings

## Final Thoughts

> "Readability counts." - The Zen of Python

Remember:
- **Readability** is paramount
- **Simplicity** beats complexity
- **Explicit** is better than implicit
- **Errors** should never pass silently
- **Testing** prevents production issues

Write Python code that is clear, maintainable, and Pythonic.
