# Skills

This directory contains reusable skill definitions for domain-specific expertise.

## What are Skills?

Skills are on-demand knowledge modules that provide domain expertise without bloating the main CLAUDE.md file. They help:
- Load specialized knowledge when needed
- Keep context usage efficient
- Share expertise across projects
- Reduce cognitive load on the model

## Key Principles

1. **Size Limit**: Keep each skill under 500 lines
2. **Focused Scope**: One domain per skill
3. **Split When Large**: Break large skills into multiple files
4. **On-Demand Loading**: Skills are loaded when invoked, not at startup

## When to Create Skills

Create skills for:
- Domain-specific knowledge (e.g., React patterns, database optimization)
- Framework-specific best practices
- Language-specific conventions
- Architectural patterns for your stack
- Security guidelines
- Testing strategies
- Deployment procedures

## Example Skills

### react-best-practices.md
```markdown
# React Best Practices Skill

## Component Design
- Use functional components with hooks
- Keep components small and focused
- Extract custom hooks for reusable logic
- Use composition over inheritance

## State Management
- Use local state when possible
- Lift state only when necessary
- Consider context for cross-cutting concerns
- Use reducers for complex state logic

## Performance
- Memoize expensive calculations with useMemo
- Memoize callbacks with useCallback
- Use React.memo for component memoization
- Lazy load components with React.lazy
- Virtualize long lists

## Common Patterns
- Container/Presentational component split
- Compound components for related UI
- Render props for flexible composition
- Custom hooks for logic sharing

## Anti-Patterns to Avoid
- Prop drilling more than 2 levels
- Massive components (>300 lines)
- Using index as key in dynamic lists
- Mutating state directly
- Forgetting dependencies in hooks

## Testing
- Use React Testing Library
- Test user behavior, not implementation
- Mock external dependencies
- Test error boundaries
```

### database-optimization.md
```markdown
# Database Optimization Skill

## Query Optimization
- Use indexes on frequently queried columns
- Avoid SELECT * in production code
- Use EXPLAIN to analyze query plans
- Batch operations when possible
- Use prepared statements for repeated queries

## Index Strategy
- Index foreign keys
- Index columns used in WHERE, JOIN, ORDER BY
- Consider composite indexes for multi-column queries
- Monitor index usage and remove unused indexes
- Balance read vs write performance

## Common Issues
- N+1 query problems → Use eager loading
- Missing indexes → Add appropriate indexes
- Over-indexing → Remove unused indexes
- Inefficient JOINs → Restructure queries
- Large result sets → Implement pagination

## Connection Management
- Use connection pooling
- Set appropriate timeout values
- Monitor connection usage
- Close connections properly
- Handle reconnection logic

## Monitoring
- Track slow queries (>100ms)
- Monitor connection pool utilization
- Watch for lock contention
- Review query patterns regularly
- Set up alerts for anomalies
```

### api-design.md
```markdown
# API Design Skill

## RESTful Principles
- Use nouns for resources, not verbs
- Use HTTP methods appropriately (GET, POST, PUT, DELETE)
- Return appropriate status codes
- Version your API (/v1/, /v2/)
- Use consistent naming conventions

## Request/Response Design
- Use JSON as default format
- Include pagination for list endpoints
- Provide filtering and sorting options
- Return consistent error formats
- Include rate limit headers

## Security
- Always use HTTPS
- Implement authentication (JWT, OAuth)
- Validate all inputs
- Rate limit all endpoints
- Use CORS appropriately
- Sanitize error messages (no stack traces in production)

## Error Handling
- Use consistent error response format
- Include error codes and messages
- Provide helpful error details
- Log errors server-side
- Don't expose sensitive information

## Documentation
- Document all endpoints
- Include request/response examples
- Document error codes
- Provide authentication details
- Keep documentation in sync with code
```

### security-checklist.md
```markdown
# Security Checklist Skill

## Input Validation
- Validate all user inputs
- Sanitize data before database queries
- Use parameterized queries (prevent SQL injection)
- Validate file uploads (type, size, content)
- Encode output to prevent XSS

## Authentication & Authorization
- Use strong password hashing (bcrypt, argon2)
- Implement multi-factor authentication
- Use secure session management
- Implement proper RBAC (Role-Based Access Control)
- Validate permissions on every request

## Data Protection
- Encrypt sensitive data at rest
- Use HTTPS for all communications
- Don't log sensitive information
- Implement proper key management
- Use secure random number generation

## OWASP Top 10 Checks
1. Injection (SQL, NoSQL, LDAP, etc.)
2. Broken Authentication
3. Sensitive Data Exposure
4. XML External Entities (XXE)
5. Broken Access Control
6. Security Misconfiguration
7. Cross-Site Scripting (XSS)
8. Insecure Deserialization
9. Using Components with Known Vulnerabilities
10. Insufficient Logging & Monitoring

## Common Vulnerabilities
- Command injection → Validate inputs, avoid shell execution
- Path traversal → Validate file paths
- CSRF → Use CSRF tokens
- Clickjacking → Use X-Frame-Options header
- Open redirects → Validate redirect URLs
```

## Skill Structure

A well-structured skill includes:
1. **Purpose**: What domain expertise it provides
2. **Best Practices**: Recommended approaches
3. **Common Patterns**: Standard solutions
4. **Anti-Patterns**: What to avoid
5. **Examples**: Concrete code examples
6. **Checklists**: Quick reference guides

## Creating Skills

Ask Claude to create skills as you identify knowledge domains:

```
"Create a skill for Python FastAPI best practices including async patterns, dependency injection, and testing"
```

## Combining Skills with Hooks

Advanced pattern: Use hooks to remind the model of available skills:
```bash
# In a hook script
echo "Available skills: react-best-practices, database-optimization, api-design"
```

This reduces CLAUDE.md bloat while ensuring Claude knows what expertise is available.

## Usage Tips

1. **Keep Focused**: One domain per skill
2. **Stay Current**: Update skills as best practices evolve
3. **Include Examples**: Code examples are more helpful than abstract descriptions
4. **Cross-Reference**: Link related skills
5. **Version Control**: Track changes to understand evolution

## Skill Organization

### By Technology
- `react.md`, `vue.md`, `angular.md`
- `python.md`, `javascript.md`, `typescript.md`
- `postgres.md`, `mongodb.md`, `redis.md`

### By Domain
- `frontend-performance.md`
- `backend-security.md`
- `database-design.md`
- `api-design.md`

### By Practice
- `testing-strategies.md`
- `code-review.md`
- `deployment.md`
- `monitoring.md`

## Sharing Skills

Skills can be shared:
- Across personal projects (copy to each project)
- With team members (commit to repo)
- Via plugins (for cross-project/team sharing)

Consider using plugins for:
- Company-wide standards
- Team conventions
- Shared architectural patterns

## Invoking Skills

Skills are typically invoked by reference in prompts or through integration with the Claude Code skill system. Check the official documentation for the latest invocation methods.

## Best Practices

1. **Start Small**: Begin with 2-3 core skills
2. **Expand as Needed**: Add skills when you notice repetitive guidance
3. **Split Large Files**: Keep under 500 lines per skill
4. **Regular Review**: Update skills quarterly
5. **Remove Obsolete**: Delete skills that are no longer relevant
