# Documentation Best Practices

## Core Principles

Good documentation is essential for maintainable, scalable projects. Follow these best practices to create documentation that helps your team and future you.

## Documentation Philosophy

### Why Document?

- **Knowledge Transfer**: Help others understand your code
- **Onboarding**: Accelerate new team member integration
- **Decision Record**: Capture why decisions were made
- **Maintenance**: Make future changes easier
- **Compliance**: Meet regulatory and organizational requirements

### Documentation Types

1. **Code Documentation**: Inline comments, docstrings, type hints
2. **API Documentation**: Endpoints, request/response formats
3. **Architecture Documentation**: System design, data flow, components
4. **Runbooks**: Operational procedures, troubleshooting guides
5. **User Guides**: How to use the system
6. **Decision Records**: Why certain choices were made

## Code Documentation

### Self-Documenting Code First

**The best documentation is code that doesn't need documentation:**

```python
# Good: Self-documenting code
def calculate_monthly_revenue(orders: List[Order], month: int) -> Decimal:
    """Calculate total revenue for a given month."""
    return sum(
        order.total_amount 
        for order in orders 
        if order.date.month == month
    )

# Bad: Needs explanation because code is unclear
def calc(ords, m):  # ❌ What does this do?
    return sum(o.a for o in ords if o.d.m == m)
```

### Docstrings

**Use docstrings for public APIs:**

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
        >>> print(df.head())
    """
    if start_date > end_date:
        raise ValueError("start_date must be before end_date")
    # Implementation...
```

### Comments: Why, Not What

**Comments should explain why, not what:**

```python
# Good: Explains why
# Using merge instead of append to handle duplicate customer_ids
# that may exist in the source system
df_result = df_source.merge(df_target, on='customer_id', how='outer')

# Bad: Explains what (code already shows this)
# Merge the source dataframe with the target dataframe on customer_id
df_result = df_source.merge(df_target, on='customer_id', how='outer')  # ❌
```

### Type Hints as Documentation

```python
# Good: Type hints document expected types
from typing import List, Optional, Dict
from datetime import datetime

def get_customer_orders(
    customer_id: int,
    status: Optional[str] = None,
    date_range: Optional[Dict[str, datetime]] = None
) -> List[Dict[str, any]]:
    """Get orders for a customer with optional filters."""
    pass
```

## README Files

### Project README Structure

```markdown
# Project Name

Brief one-line description of what the project does.

## Overview

2-3 paragraph overview of the project, its purpose, and key features.

## Quick Start

### Prerequisites
- Python 3.9+
- PostgreSQL 12+
- etc.

### Installation
```bash
pip install -r requirements.txt
```

### Usage
```python
from project import main_function
result = main_function()
```

## Configuration

Describe configuration options, environment variables, etc.

## Development

### Setup
Instructions for setting up development environment.

### Testing
How to run tests.

### Contributing
Guidelines for contributing.

## Architecture

High-level architecture overview.

## License

License information.
```

### Keep README Updated

- Update README when adding features
- Update installation instructions when dependencies change
- Update examples when APIs change
- Remove outdated information

## API Documentation

### Endpoint Documentation

```markdown
## GET /api/v1/customers/{customer_id}

Get customer details by ID.

### Parameters
- `customer_id` (path, required): Customer unique identifier

### Response
```json
{
  "customer_id": 123,
  "name": "John Doe",
  "email": "john@example.com",
  "created_at": "2024-01-01T00:00:00Z"
}
```

### Status Codes
- `200 OK`: Customer found
- `404 Not Found`: Customer doesn't exist
- `500 Internal Server Error`: Server error

### Example Request
```bash
curl -X GET https://api.example.com/v1/customers/123
```
```

### OpenAPI/Swagger

Use OpenAPI specification for REST APIs:

```yaml
paths:
  /api/v1/customers/{customer_id}:
    get:
      summary: Get customer by ID
      parameters:
        - name: customer_id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Customer found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Customer'
```

## Architecture Documentation

### System Architecture

Document:
- High-level system design
- Component interactions
- Data flow
- Technology stack
- Deployment architecture

```markdown
# System Architecture

## Overview
[High-level description]

## Components

### API Service
- Purpose: Handles HTTP requests
- Technology: FastAPI, Python
- Dependencies: Database, Cache

### Data Processing Service
- Purpose: Processes batch data
- Technology: PySpark, Python
- Dependencies: Data Lake, Database

## Data Flow
[Diagram or description of data flow]

## Technology Stack
- Backend: Python 3.9, FastAPI
- Database: PostgreSQL 12
- Data Processing: PySpark 3.2
- etc.
```

### Data Models

Document data models and schemas:

```markdown
# Data Models

## Customer Table
- `customer_id` (INT, PK): Unique customer identifier
- `name` (VARCHAR(255)): Customer full name
- `email` (VARCHAR(255), UNIQUE): Customer email
- `created_at` (TIMESTAMP): Account creation timestamp
- `updated_at` (TIMESTAMP): Last update timestamp

## Relationships
- One customer has many orders
- One customer has one address
```

## Decision Records (ADRs)

### Architecture Decision Records

Document important decisions:

```markdown
# ADR-001: Use Delta Lake for Data Storage

## Status
Accepted

## Context
We need to store large volumes of data with ACID guarantees and time travel capabilities.

## Decision
We will use Delta Lake for all data storage in the data lake.

## Consequences
### Positive
- ACID transactions
- Schema enforcement
- Time travel capabilities
- Better performance

### Negative
- Additional complexity
- Learning curve for team
```

## Runbooks

### Operational Procedures

Document how to:
- Deploy the system
- Monitor the system
- Troubleshoot common issues
- Handle incidents
- Perform maintenance

```markdown
# Runbook: Data Pipeline Failure

## Symptoms
- Pipeline job fails
- No data in destination table
- Error logs show connection timeout

## Diagnosis
1. Check pipeline logs: `kubectl logs -f pipeline-job-xxx`
2. Check database connectivity
3. Check data source availability

## Resolution
1. Verify database is running
2. Check network connectivity
3. Restart pipeline job if needed
4. Monitor for recurrence

## Prevention
- Add health checks
- Implement retry logic
- Set up alerts
```

## Best Practices

### Writing Style

- **Be Clear and Concise**: Get to the point quickly
- **Use Examples**: Show, don't just tell
- **Keep It Updated**: Outdated docs are worse than no docs
- **Use Diagrams**: Visuals help understanding
- **Write for Your Audience**: Technical depth should match audience

### Documentation Maintenance

- **Review Regularly**: Schedule documentation reviews
- **Update with Code Changes**: Update docs when code changes
- **Remove Outdated Information**: Delete obsolete docs
- **Version Control**: Keep docs in version control
- **Automate When Possible**: Generate docs from code when possible

### Tools

**Documentation Tools:**
- **Markdown**: Simple, readable, version-control friendly
- **Sphinx**: Python documentation generator
- **MkDocs**: Markdown-based documentation
- **Swagger/OpenAPI**: API documentation
- **Draw.io/PlantUML**: Diagrams

**Code Documentation:**
- **Docstrings**: Inline documentation
- **Type Hints**: Type information
- **Comments**: Why, not what

## Documentation Checklist

### For New Features
- [ ] Update README if needed
- [ ] Add docstrings to public functions
- [ ] Update API documentation
- [ ] Add examples
- [ ] Update architecture docs if system changes
- [ ] Create/update runbooks if operational impact

### For Bug Fixes
- [ ] Document the bug in issue tracker
- [ ] Document the fix approach
- [ ] Update runbooks if operational procedure changes

### For Refactoring
- [ ] Update affected documentation
- [ ] Update examples if APIs change
- [ ] Update architecture docs if structure changes

## Final Thoughts

> "Documentation is a love letter to your future self."

Remember:
- **Good code** is the best documentation
- **Comments** explain why, not what
- **Examples** are worth a thousand words
- **Keep it updated** or delete it
- **Write for your audience**

Create documentation that helps, not hinders.
