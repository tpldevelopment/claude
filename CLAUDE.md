# CLAUDE.md - AI Assistant Development Guide

**Last Updated:** 2026-01-04
**Repository:** tpldevelopment/claude

---

## Overview

This document serves as a comprehensive guide for AI assistants (like Claude) working with this codebase. It provides essential context about the project structure, development workflows, coding conventions, and best practices to follow when making changes.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflows](#development-workflows)
4. [Coding Conventions](#coding-conventions)
5. [Testing Strategy](#testing-strategy)
6. [Common Tasks](#common-tasks)
7. [AI Assistant Guidelines](#ai-assistant-guidelines)
8. [Troubleshooting](#troubleshooting)

---

## Project Overview

### Purpose
[To be filled in: Brief description of what this project does]

### Tech Stack
[To be filled in: Key technologies, frameworks, and languages used]

### Key Dependencies
[To be filled in: Major libraries and their purposes]

---

## Repository Structure

```
.
├── [To be filled in: Directory structure]
│   ├── src/           # Source code
│   ├── tests/         # Test files
│   ├── docs/          # Documentation
│   ├── config/        # Configuration files
│   └── scripts/       # Build and utility scripts
├── CLAUDE.md          # This file
└── README.md          # Project README
```

### Key Directories

- **[Directory Name]**: [Purpose and what it contains]
- **[Directory Name]**: [Purpose and what it contains]

### Important Files

- **[File Name]**: [What this file does and when to modify it]
- **[File Name]**: [What this file does and when to modify it]

---

## Development Workflows

### Git Branching Strategy

- **Main Branch**: `main` (or `master`) - Production-ready code
- **Feature Branches**: `feature/description` or `claude/description-sessionId`
- **Bug Fix Branches**: `bugfix/description`
- **Hotfix Branches**: `hotfix/description`

### Branch Naming Convention

When creating branches for AI-assisted development:
```
claude/brief-description-sessionId
```

Example: `claude/add-user-authentication-abc123`

### Commit Message Guidelines

Follow the conventional commits specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, missing semicolons, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add JWT authentication middleware

Implements JWT-based authentication for API endpoints.
Includes token generation and validation.

fix(api): resolve race condition in data fetch

Adds proper locking mechanism to prevent concurrent access issues.
```

### Pull Request Process

1. **Create Feature Branch**: Start from the latest main/master
2. **Make Changes**: Implement features/fixes with clear commits
3. **Test Thoroughly**: Ensure all tests pass
4. **Update Documentation**: Keep docs in sync with code changes
5. **Submit PR**: Include clear description and test plan
6. **Code Review**: Address feedback and iterate
7. **Merge**: Squash or merge commits as per project policy

---

## Coding Conventions

### General Principles

1. **Readability First**: Code should be self-documenting
2. **Keep It Simple**: Avoid over-engineering
3. **DRY (Don't Repeat Yourself)**: Extract common logic
4. **SOLID Principles**: Follow object-oriented design principles
5. **Fail Fast**: Validate inputs early and provide clear error messages

### Naming Conventions

- **Variables**: `camelCase` for JavaScript/TypeScript, `snake_case` for Python
- **Functions**: `camelCase` (JS/TS) or `snake_case` (Python), descriptive verbs
- **Classes**: `PascalCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Files**: Match the main export (`UserService.ts`, `user_service.py`)

### Code Style

[To be filled in based on language]:

**JavaScript/TypeScript:**
- Use ES6+ features (arrow functions, destructuring, async/await)
- Prefer `const` over `let`, avoid `var`
- Use TypeScript types/interfaces for type safety
- 2-space indentation

**Python:**
- Follow PEP 8 style guide
- Use type hints for function signatures
- 4-space indentation
- Docstrings for all public functions/classes

### Comments and Documentation

- **When to Comment**: Explain "why" not "what"
- **Complex Logic**: Add comments for non-obvious algorithms
- **TODOs**: Use `// TODO: description` format
- **Function Docs**: Document parameters, return values, and side effects

---

## Testing Strategy

### Test Organization

```
tests/
├── unit/          # Unit tests for individual components
├── integration/   # Integration tests for component interactions
├── e2e/          # End-to-end tests for complete workflows
└── fixtures/     # Test data and mocks
```

### Testing Guidelines

1. **Write Tests First**: Consider TDD when appropriate
2. **Test Coverage**: Aim for >80% coverage on critical paths
3. **Test Naming**: Descriptive names that explain what is being tested
4. **Isolation**: Tests should be independent and repeatable
5. **Mock External Dependencies**: Use mocks/stubs for external services

### Running Tests

```bash
# Run all tests
[To be filled in: test command]

# Run specific test file
[To be filled in: test file command]

# Run with coverage
[To be filled in: coverage command]
```

---

## Common Tasks

### Setting Up Development Environment

```bash
# Clone repository
git clone [repository-url]
cd [repository-name]

# Install dependencies
[To be filled in: install command]

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Run development server
[To be filled in: dev server command]
```

### Building the Project

```bash
# Development build
[To be filled in: dev build command]

# Production build
[To be filled in: prod build command]

# Watch mode
[To be filled in: watch command]
```

### Database Operations

```bash
# Run migrations
[To be filled in: migration command]

# Seed database
[To be filled in: seed command]

# Reset database
[To be filled in: reset command]
```

### Debugging

- **Logging**: [To be filled in: logging approach]
- **Debugger**: [To be filled in: debugger setup]
- **Common Issues**: See [Troubleshooting](#troubleshooting) section

---

## AI Assistant Guidelines

### Before Making Changes

1. **Read Existing Code**: Always use the Read tool to understand current implementation
2. **Search First**: Use Grep/Glob to find related code and patterns
3. **Understand Context**: Review related files and dependencies
4. **Check Tests**: Look at existing tests to understand expected behavior

### When Making Changes

1. **Follow Existing Patterns**: Match the style and structure of existing code
2. **Minimal Changes**: Only modify what's necessary for the task
3. **Preserve Functionality**: Don't break existing features
4. **Add Tests**: Include tests for new functionality
5. **Update Docs**: Keep documentation in sync with code

### Security Considerations

- **Input Validation**: Always validate user input
- **Sensitive Data**: Never commit secrets, API keys, or passwords
- **SQL Injection**: Use parameterized queries
- **XSS Prevention**: Sanitize output in web applications
- **Authentication**: Verify permissions before operations
- **Dependencies**: Keep dependencies updated for security patches

### Performance Considerations

- **Database Queries**: Optimize N+1 queries, use indexes
- **Caching**: Implement caching for expensive operations
- **Async Operations**: Use async/await for I/O operations
- **Memory Management**: Avoid memory leaks, clean up resources
- **Bundle Size**: Monitor and optimize asset sizes (web apps)

### Code Review Checklist

Before submitting changes, verify:

- [ ] Code follows project conventions and style guide
- [ ] All tests pass (existing and new)
- [ ] No security vulnerabilities introduced
- [ ] Performance impact considered
- [ ] Documentation updated
- [ ] No debugging code or console.logs left behind
- [ ] Error handling is appropriate
- [ ] Edge cases are handled
- [ ] Code is readable and maintainable

---

## Troubleshooting

### Common Issues

**Issue**: [Common problem]
**Solution**: [How to fix it]

**Issue**: [Common problem]
**Solution**: [How to fix it]

### Getting Help

- **Documentation**: Check project README and docs/
- **Issue Tracker**: Search existing issues on GitHub/GitLab
- **Team Contact**: [Contact information or channels]

---

## Best Practices Summary

### DO ✅

- Read and understand code before modifying
- Follow existing patterns and conventions
- Write tests for new functionality
- Keep commits small and focused
- Validate all inputs
- Handle errors gracefully
- Document complex logic
- Use type safety features
- Keep dependencies updated
- Review your own code before submitting

### DON'T ❌

- Make changes without understanding context
- Commit sensitive data (secrets, keys, passwords)
- Break existing functionality
- Skip writing tests
- Over-engineer simple solutions
- Ignore linter/formatter warnings
- Leave debugging code in commits
- Create circular dependencies
- Introduce security vulnerabilities
- Assume requirements without verification

---

## Project-Specific Notes

### Architecture Decisions

[To be filled in: Key architectural patterns and why they were chosen]

### Known Limitations

[To be filled in: Current limitations or technical debt]

### Future Considerations

[To be filled in: Planned improvements or refactoring]

---

## Resources

### Documentation

- [Project Documentation](./docs/)
- [API Documentation](./docs/api.md)
- [Architecture Guide](./docs/architecture.md)

### External Resources

- [Relevant framework documentation]
- [Style guide reference]
- [Testing library documentation]

---

## Changelog

### 2026-01-04
- Initial CLAUDE.md created with comprehensive structure
- Established guidelines for AI-assisted development
- Defined coding conventions and workflows

---

## Contributing

When contributing to this project as an AI assistant:

1. Always read this CLAUDE.md file first
2. Follow the guidelines and conventions outlined
3. Update this document when you discover new patterns or conventions
4. Keep the documentation in sync with code changes
5. Ask for clarification when requirements are ambiguous

---

**Note to AI Assistants**: This document should be treated as the source of truth for development practices in this repository. When in doubt, refer to this guide or ask the user for clarification. Update this document as the project evolves to keep it current and useful.
