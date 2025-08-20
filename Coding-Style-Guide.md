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


## 3. Backend (Flask + Python)

### Python Code Style
- Follow **PEP 8** style guide.
- Use `snake_case` for variables, functions, and file names.
- Use `PascalCase` for classes.
- Use type hints in all function signatures.
- Max line length: 100 characters.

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
- Primary key: `id` (auto-increment).
- Foreign keys: `<related_table>_id`.
- Use consistent data types:
  - VARCHAR(255) for strings
  - INT for IDs
  - BOOLEAN for true/false
  - DATETIME for timestamps
- Always add **constraints** (NOT NULL, UNIQUE, FOREIGN KEY).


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




