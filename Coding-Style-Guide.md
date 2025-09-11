This style guide ensures that our project is consistent, maintainable, and easy for all contributors to work on.  
The project spans multiple languages (TypeScript, Python, SQL), so conventions are defined per stack.


## 1. General Principles
- Prioritize **readability and maintainability** over cleverness.
- Use **meaningful names** for variables, functions, classes, and database tables.
- Avoid duplicating code – extract reusable logic into functions or modules.


## 2. Frontend (Vue + TypeScript + Tailwind CSS)

### TypeScript
- Prefer `const` and `let` over `var`.
- Always type function parameters and return values.
- Use `camelCase` for variables and functions.
- Use `PascalCase` for components and classes.

### Vue 

- Follow the [official Vue](https://vuejs.org/style-guide/) style guide
  - Use the ESlint extension in VS code with the Vue plugin to automate code checking
- Keep templates clean, avoid complex logic in HTML.
- Extract reusable UI parts into components (`/components` folder).
- Use **Tailwind CSS** consistently (no inline styles).

### File Structure
| Folder      | Purpose                                                    |
|-------------|------------------------------------------------------------|
|/assets      | Stores images, icons, and static resources                 |
|/components  | Contains reusable Vue components                           |
|/configs     | Centralized config values (e.g. filter fields, tag color)  |
|/data        | Provides mock data for testing/demo                        |
|/libs        | Utility functions and helpers                              |
|/router      | Defines Vue Router configuration and route files           |
|/views       | Contains page-level components mapped to routes            |

## 3. Backend (Flask + Python)

### Coding Style
Use [Black coding style](https://black.readthedocs.io/en/stable/)

### Naming Convention
Use [PEP8 naming convention](https://peps.python.org/pep-0008/)

### When to raise an exception
Raise an exception when:
- An invalid argument is used
- An object does not exist
- An Error occurs such as a ValueError
### Handling Exceptions
Write logic to redirect or handle exceptions. Do not just return a message or log to console.

### If statements
In general, try to check using guard clauses instead of multiple nested if statements
for example: 
```
# the following is pseudo code
def Add_task(task):
    If the task is not valid:
        raise SomeException
    If the User is not Authenticated
        redirect the user to login and comeback later
    # business logic
    return
```

### Docstrings
Use ISP's special sphinx-style docstring
- Use type hints for parameters and return value.
- Do not include parameter type in parameter definition.
```
def average(values: Collection[float|int]) -> float:
    """Compute the arithmetic average of a collection of values.

    :param values: non-empty collection of numeric values to average
    :returns: the population average of the values
    :raises ValueError: if collection is empty or contains invalid values
    """
```
### Type hints
Use collections.abc instead of typing.

### Code Checking and Formatting Tools
- Use [Ruff](https://docs.astral.sh/ruff/) for code checking and formatting.

### Flask Project Structure
- Follow MVC pattern:
  - /app
    - /routes
    - /models
    - /services
    - /templates
    - /static
- Keep route handlers small, put business logic in `services`.
- Return proper HTTP status codes:
  - 200 OK – success
  - 201 Created – resource creation
  - 400 Bad Request – invalid input
  - 401 Unauthorized – failed login
  - 404 Not Found – missing resources
  - 500 Internal Server Error – unhandled errors


## 4. Database (MySQL)
- Table names should be **snake_case**, pluralized (e.g., `users`, `job_posts`).
- All tables must have an `id` column and the column must be `AUTOINCREMENT` and `UNIQUE`
- Foreign key names are to follow this format: `<related_table>_id`.
- Use consistent data types:
  - VARCHAR(255) for strings
  - INT for IDs
  - BOOLEAN for true/false
  - DATETIME for timestamps
- Define **constraints** (NOT NULL, UNIQUE, FOREIGN KEY) where appropriate.


## 5. API (Swagger + REST Conventions)
- Base URL: `/api/v1`
- Use **nouns, not verbs** in endpoints:
  - POST /api/v1/users
  - GET /api/v1/jobs
  - POST /api/v1/applications
- Use plural for collections.
- Use query parameters for filtering:
  - GET /api/v1/jobs?category=engineering&type=internship
- Return JSON response consistently:
  - { "status": "success", "data": { ... } }


## 6. Error Handling
- Never crash the site on error → always handle gracefully.
- Show user-friendly error messages in frontend.
- Return meaningful API error responses:
  - { "status": "error", "message": "Invalid Nisit ID" }




