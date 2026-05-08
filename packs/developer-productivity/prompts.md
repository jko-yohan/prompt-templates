# Developer Productivity Prompt Pack

## 1. Code Review Assistant
**Use:** Get a thorough code review with actionable feedback.
```
Review this code for bugs, performance issues, security vulnerabilities, and best practices. Provide specific line-by-line feedback with severity levels (Critical/Warning/Suggestion). Code:

{paste your code here}
```

## 2. Debug Helper
**Use:** Systematically debug an error.
```
I'm getting this error: {error message}

In this code: {paste code}

Using: {language/framework}

Please:
1. Explain what's causing the error
2. Provide the fix
3. Explain why the fix works
4. Suggest how to prevent this in the future
```

## 3. Architecture Decision
**Use:** Get advice on technical architecture choices.
```
I need to decide between {Option A} and {Option B} for {use case}.

Context:
- Team size: {number}
- Expected scale: {users/requests}
- Timeline: {weeks/months}
- Current stack: {technologies}

Compare these options considering: performance, scalability, developer experience, maintenance cost, and learning curve. Give a clear recommendation with reasoning.
```

## 4. Write Unit Tests
**Use:** Generate comprehensive unit tests.
```
Write unit tests for this {language} code using {testing framework}. Include:
- Happy path tests
- Edge cases
- Error handling tests
- Boundary value tests

Code to test:
{paste code}
```

## 5. API Documentation Generator
**Use:** Generate API docs from code.
```
Generate comprehensive API documentation for these endpoints. Include:
- HTTP method and path
- Description
- Request parameters (query, body, headers)
- Response format with examples
- Error codes
- Example curl commands

Code/Routes:
{paste your route definitions}
```

## 6. Refactoring Guide
**Use:** Get refactoring suggestions for messy code.
```
Refactor this code to improve readability, performance, and maintainability. Show the before/after for each change and explain the reasoning. Follow {language} best practices and SOLID principles.

Code:
{paste code}
```

## 7. SQL Query Optimizer
**Use:** Optimize slow SQL queries.
```
Optimize this SQL query for performance:

{paste SQL query}

Table structure:
{paste schema or describe tables}

Current execution time: {time}
Database: {PostgreSQL/MySQL/etc}

Suggest index additions, query rewrites, and explain the optimization strategy.
```

## 8. Git Commit Message Writer
**Use:** Write clear, conventional commit messages.
```
Write a conventional commit message for these changes. Use the format: type(scope): description

Changes:
{describe what changed}

Types: feat, fix, docs, style, refactor, test, chore
Keep the subject line under 72 characters.
Provide a body if the change is complex.
```

## 9. Technical Specification Writer
**Use:** Turn a feature idea into a technical spec.
```
Write a technical specification for: {feature description}

Include:
1. Overview & Goals
2. Technical Approach
3. Data Model Changes
4. API Changes
5. UI/UX Changes
6. Migration Plan
7. Testing Strategy
8. Rollout Plan
9. Risks & Mitigations
10. Timeline Estimate
```

## 10. Performance Profiling Guide
**Use:** Identify and fix performance bottlenecks.
```
This {language} application is slow. Help me identify and fix performance issues.

Symptoms: {describe the performance problem}
Stack: {technologies used}
Scale: {traffic/data volume}

Current code:
{paste relevant code}

Provide:
1. Likely bottlenecks
2. Profiling strategy
3. Specific optimizations
4. Before/after comparison approach
```

## 11. Error Handling Template
**Use:** Implement robust error handling.
```
Add comprehensive error handling to this {language} code. Include:
- Try/catch blocks with specific error types
- Meaningful error messages
- Logging
- User-friendly error responses
- Retry logic where appropriate
- Graceful degradation

Code:
{paste code}
```

## 12. Database Schema Designer
**Use:** Design a database schema from requirements.
```
Design a database schema for: {application description}

Requirements:
{list your data requirements}

Include:
- Table definitions with columns and types
- Primary and foreign keys
- Indexes
- Constraints
- Relationships (1:1, 1:N, N:N)
- SQL CREATE statements
```

## 13. CI/CD Pipeline Builder
**Use:** Create a CI/CD configuration.
```
Create a {GitHub Actions/GitLab CI/Jenkins} pipeline for a {language/framework} project.

Requirements:
- Run tests on PR
- Lint checking
- Build
- Deploy to {environment}
- Notification on failure

Repository structure:
{describe your project structure}
```

## 14. README Generator
**Use:** Generate a professional README.
```
Generate a comprehensive README.md for my project:

Project name: {name}
Description: {what it does}
Tech stack: {technologies}
Installation: {how to install}
Key features: {list features}

Include: badges, table of contents, installation, usage examples, contributing guide, and license section.
```

## 15. Regex Builder
**Use:** Build and explain complex regex patterns.
```
Create a regex pattern that matches: {describe what you want to match}

Provide:
1. The regex pattern
2. Step-by-step explanation of each part
3. Test cases (matching and non-matching examples)
4. Common edge cases to watch for
5. The pattern in {language} syntax
```

## 16. Migration Script Writer
**Use:** Write database or data migration scripts.
```
Write a migration script to: {describe the migration}

From: {current state}
To: {desired state}

Include:
- Up migration
- Down migration (rollback)
- Data validation checks
- Backup steps
- Estimated runtime for {N} rows
```

## 17. Code Comment Documenter
**Use:** Add meaningful documentation to code.
```
Add documentation comments to this code. Use {JSDoc/docstring/XML comments} format. Include:
- Function purpose
- Parameter descriptions with types
- Return value description
- Usage examples
- Edge cases or important notes

Code:
{paste code}
```

## 18. Security Audit Checklist
**Use:** Audit code for security issues.
```
Perform a security audit on this {language} code. Check for:
- SQL injection
- XSS vulnerabilities
- Authentication/authorization issues
- Sensitive data exposure
- Input validation gaps
- CSRF vulnerabilities
- Insecure dependencies
- Hardcoded secrets

Code:
{paste code}

Provide severity ratings and fix recommendations for each finding.
```

## 19. Environment Setup Guide
**Use:** Create development environment setup instructions.
```
Create a step-by-step development environment setup guide for a {framework/language} project.

Requirements:
- OS: {Mac/Windows/Linux}
- Runtime: {Node.js/Python/etc} version {X}
- Database: {PostgreSQL/MongoDB/etc}
- Other dependencies: {list}

Include: prerequisites, installation commands, environment variables, database setup, and verification steps.
```

## 20. Cron Job Builder
**Use:** Create cron expressions and scheduled tasks.
```
Create a cron job that: {describe the scheduled task}

Provide:
1. Cron expression with explanation
2. The script/command to run
3. Logging setup
4. Error handling
5. Monitoring/alerting
6. Setup instructions for {Linux/macOS}
```
