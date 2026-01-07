# Custom Commands

This directory contains custom Claude Code commands for project-specific workflows.

## What are Commands?

Commands are reusable, static instruction sets that you can invoke to perform repetitive tasks. They're perfect for:
- Repetitive tasks with consistent instructions
- Project-specific workflows
- Team-shared automation
- Standard processes (e.g., code review checklists, deployment steps)

## Creating Commands

Ask Claude to create a command when you find yourself repeating the same instructions. Claude understands the command syntax and can help you build them.

Example request:
```
"Create a command called 'api-test' that runs the API tests, checks coverage, and reports any failures"
```

## Command Structure

Commands are typically stored as individual files with clear naming:
- `review-checklist.md` - Code review checklist
- `deploy-staging.md` - Staging deployment process
- `test-suite.md` - Full test suite execution
- `security-audit.md` - Security audit checklist

## Example Command

### review-checklist.md
```markdown
# Code Review Checklist

When reviewing code, check the following:

1. **Functionality**
   - Does the code do what it's supposed to?
   - Are edge cases handled?
   - Are error conditions handled gracefully?

2. **Testing**
   - Are there unit tests?
   - Do tests cover edge cases?
   - Is coverage maintained or improved?

3. **Security**
   - Check for OWASP top 10 vulnerabilities
   - Validate user inputs
   - Ensure sensitive data is not logged

4. **Performance**
   - Are there any obvious performance issues?
   - Are database queries optimized?
   - Is caching used appropriately?

5. **Code Quality**
   - Is the code readable and maintainable?
   - Are naming conventions followed?
   - Is there unnecessary complexity?

6. **Documentation**
   - Are complex functions documented?
   - Is the README updated if needed?
   - Are breaking changes noted?

After completing the review, provide a summary of findings and recommendations.
```

## Usage Tips

- Keep commands focused on a single workflow
- Make instructions clear and actionable
- Include examples where helpful
- Update commands as processes evolve
- Share useful commands with your team

## Invoking Commands

Commands can be invoked by referencing them in your prompts or through project-specific mechanisms. Consult the Claude Code documentation for the latest command invocation methods.
