
# Development Guidelines

## 1. Coding Standards

- Use meaningful class, method and variable names.
- Follow Java naming conventions.
- Keep methods small and focused.
- Avoid duplicate code.
- Write clean and readable code.

## 2. Microservices Rules

- Each microservice must have its own responsibility.
- Each microservice owns its own database.
- Never access another service's database directly.
- Use REST APIs for synchronous communication.
- Use Kafka for asynchronous communication.

## 3. Security Rules

- Use Spring Security.
- Store passwords using BCrypt hashing.
- Use JWT for authentication.
- Never store passwords in plain text.
- Never upload secrets or credentials to GitHub.

## 4. Database Rules

- Use MongoDB.
- Keep separate databases for services.
- Validate data before saving.
- Handle database errors properly.

## 5. Testing Rules

- Write unit tests using JUnit 5 and Mockito.
- Test REST APIs using Postman.
- Test success and failure scenarios.
- Do not claim a feature is tested unless it has actually been tested.

## 6. Git and GitHub Rules

- Push completed daily work to GitHub.
- Use meaningful commit messages.
- Do not commit passwords, API keys or .env files.
- Maintain a clean Git history.

## 7. Project Quality Rules

- Use global exception handling.
- Use Bean Validation.
- Add proper application logging.
- Maintain API documentation.
- Write production-friendly code.
