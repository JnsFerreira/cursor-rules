# Backend Engineering Rules

## Core Principles

### The Zen of Python (PEP 20)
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

### Clean Code Principles

#### Meaningful Names
- Use intention-revealing names: `days_since_creation` not `d`
- Avoid disinformation: `account_list` should actually be a list
- Make meaningful distinctions: `customer` vs `customer_info` vs `customer_data`
- Use pronounceable names: `generation_timestamp` not `genymdhms`
- Use searchable names: constants, not magic numbers
- Class names: nouns or noun phrases (`Customer`, `Account`)
- Method names: verbs or verb phrases (`post_payment`, `delete_page`)

#### Functions
- **Small!** Functions should be small. Then smaller.
- **Do One Thing**: A function should do one thing, do it well, do it only
- **One Level of Abstraction**: Don't mix high-level and low-level concepts
- **Function Arguments**: 
  - 0 arguments (niladic): ideal
  - 1 argument (monadic): common
  - 2 arguments (dyadic): acceptable
  - 3+ arguments (triadic+): avoid when possible
- **Have No Side Effects**: Functions should not have hidden effects
- **Command Query Separation**: Functions should either do something OR answer something, not both
- **Prefer Exceptions to Return Codes**: Use exceptions for error handling

#### Error Handling
- Use exceptions rather than return codes
- Write try-catch-finally statements first
- Provide context with exceptions
- Define exception classes in terms of a caller's needs
- Don't return null, don't pass null
- Use specific exception types

## API Design

### RESTful Principles
- Use standard HTTP methods (GET, POST, PUT, DELETE, PATCH)
- Follow RESTful resource naming conventions
- Use appropriate HTTP status codes
- Return consistent response formats
- Version your APIs (`/api/v1/`, `/api/v2/`)

### Request/Response Patterns
```python
# Good: Consistent response format
{
    "data": {...},
    "meta": {
        "timestamp": "2024-01-01T00:00:00Z",
        "version": "1.0"
    },
    "errors": []
}

# Good: Error response
{
    "errors": [
        {
            "code": "VALIDATION_ERROR",
            "message": "Invalid email format",
            "field": "email"
        }
    ]
}
```

### Security
- Validate all input data
- Sanitize user inputs
- Implement authentication and authorization
- Use HTTPS in production
- Rate limit API endpoints
- Never expose sensitive information in error messages

## Database Best Practices

### Schema Design
- Use meaningful table and column names
- Normalize database schema appropriately
- Add indexes for frequently queried columns
- Use appropriate data types
- Add timestamps (`created_at`, `updated_at`)

### Query Optimization
- Write efficient queries
- Avoid N+1 query problems
- Use transactions for multi-step operations
- Parameterize queries to prevent SQL injection
- Use connection pooling

### Data Integrity
- Use foreign keys and constraints
- Implement soft deletes when appropriate
- Validate data at the database level
- Use migrations for schema changes

## Code Organization

### Project Structure
```
project/
├── src/
│   ├── api/
│   │   ├── routes/
│   │   └── middleware/
│   ├── models/
│   ├── services/
│   ├── utils/
│   └── config/
├── tests/
├── migrations/
├── requirements.txt
└── README.md
```

### Python Best Practices
- Use type hints for all function signatures
- Follow PEP 8 style guide
- Use docstrings (Google or NumPy style)
- Keep functions small and focused
- Use dataclasses or Pydantic for data models
- Use logging instead of print statements
- Handle exceptions explicitly

### Type Hints
```python
from typing import Optional, List, Dict, Any
from datetime import datetime

def process_data(
    customer_id: int,
    start_date: datetime,
    config: Dict[str, Any]
) -> Optional[pd.DataFrame]:
    """Process customer data and return DataFrame."""
    pass
```

### Error Handling
```python
import logging

logger = logging.getLogger(__name__)

try:
    result = risky_operation()
except SpecificError as e:
    logger.error(f"Operation failed: {e}", exc_info=True)
    raise ProcessingError(f"Failed to process: {e}") from e
```

## Testing

### Unit Testing
- Test individual functions and methods
- Use fixtures for test data
- Test edge cases and error conditions
- Aim for high code coverage on business logic
- Use mocking for external dependencies

### Integration Testing
- Test end-to-end API flows
- Test database interactions
- Test error handling and recovery
- Test with realistic data

## Performance

### Optimization Principles
- Measure before optimizing
- Premature optimization is the root of all evil
- Make it work, make it right, make it fast (in that order)
- Profile to find bottlenecks
- Optimize the critical path

### Caching
- Cache frequently accessed data
- Use appropriate cache invalidation strategies
- Consider cache warming for critical paths
- Monitor cache hit rates

## Security

### Security First
- Never trust user input
- Validate and sanitize all inputs
- Use parameterized queries
- Keep dependencies updated
- Follow principle of least privilege
- Don't log sensitive information
- Use secure defaults
- Implement proper authentication and authorization

## Documentation

### Code Documentation
- Write self-documenting code
- Use docstrings for public APIs
- Document complex algorithms
- Include examples in docstrings

### API Documentation
- Document all API endpoints
- Include request/response examples
- Specify required and optional parameters
- Document error responses
- Keep documentation up to date

## Final Thoughts

> "Any fool can write code that a computer can understand. Good programmers write code that humans can understand." - Martin Fowler

Remember:
- **Readability** is paramount
- **Simplicity** beats complexity
- **Testing** prevents production issues
- **Security** is not optional
- **Documentation** helps future you
