# 🛠️ Development Conventions

To maintain a clean and professional codebase for the police system, our team adheres to the following standards for naming, version control, and API design.

### 1. Naming Conventions
* **Backend (Django/DRF):**
    * **Models & Classes**: PascalCase (e.g., ReleaseRequest).
    * **Variables, Functions & Database Fields**: snake_case (e.g., is_critical).
    * **Files**: snake_case.py.
* **Frontend (React/TypeScript):**
    * **Components & Interfaces**: PascalCase (e.g., DetectiveBoard).
    * **Hooks, Variables & Functions**: camelCase (e.g., useAuth).
    * **Styling (Tailwind)**: Standard utility classes with logical grouping for responsiveness.
* **API Endpoints:**
    * Resources are named in the plural using kebab-case (e.g., /api/investigation/board-nodes/).

### 2. Commit Message Standards
We follow the Conventional Commits specification. This ensures every team member (Nika, Ali, and Armin) maintains a clear and traceable project history.
* **Format:** <type>: <description>
* **Types:**
    * **feat**: A new feature (e.g., feat: implement notification bell).
    * **fix**: A bug fix (e.g., fix: resolve coordinate error on board).
    * **docs**: Documentation changes only.
    * **refactor**: Code changes that neither fix a bug nor add a feature.
    * **test**: Adding or correcting tests.

### 3. API & RESTful Principles
* **HTTP Verbs:** We use proper RESTful methods: GET for retrieval, POST for creation, PATCH for partial updates, and DELETE for removals.
* **Error Handling:** Every endpoint returns meaningful status codes and clear detail messages for frontend feedback.
* **Swagger Documentation:** All endpoints are fully documented in Swagger, providing request/response examples and clear field descriptions.

### 4. UI/UX Standards
* **Responsiveness:** All pages are designed to be fully responsive using CSS Flexbox and Media Queries.
* **Loading States:** Every data-heavy component implements a Skeleton Layout or a loading indicator during fetch cycles.
* **Maintainability:** Components are broken down into small, modular pieces to ensure easy updates and feature expansion.