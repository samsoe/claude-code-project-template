# Project Instructions for Claude Code

## Project Overview
[Describe your project's purpose, architecture, and key technologies here]

## Code Style & Conventions
- [Language-specific style guidelines]
- [Naming conventions]
- [File organization patterns]
- [Testing requirements]

## Workflow Preferences

### Model Selection
- Use Sonnet 4.5 for most tasks (90% of work)
- Switch to Opus 4.5 for complex debugging or architectural decisions
- Use Haiku for simple grep/search tasks via sub-agents

### Context Management
- Keep context usage under 60% for optimal performance
- Document important findings before starting fresh conversations
- Use `/resume` to return to previous sessions
- Use `Esc + Esc` to fork conversations and explore alternatives

### Planning & Execution
- Use Plan mode (`Shift+Tab`) for architectural decisions
- Have Claude write outputs to files for better documentation
- Maintain todo lists for complex multi-step tasks
- Create summaries before critical handoffs

## Project-Specific Patterns

### File Structure
[Describe your project's directory structure and organization]

### Key Commands
[List any custom commands or frequently used workflows]

### Testing Strategy
[Describe how to run tests, coverage requirements, etc.]

### Deployment
[Describe deployment process, environments, etc.]

## Common Tasks

### Adding a New Feature
1. Create a branch
2. Use Plan mode to design the approach
3. Implement with Sonnet 4.5
4. Write tests
5. Create PR

### Debugging
1. Reproduce the issue
2. Use Explore sub-agent to understand relevant code
3. Switch to Opus 4.5 for complex bugs
4. Document the fix in .claude/scratchpad.md

### Code Review
1. Use `/review` command
2. Check for security vulnerabilities
3. Verify tests are included
4. Ensure documentation is updated

## Important Notes
- Start simple, expand deliberately
- Avoid over-engineering - only make necessary changes
- Read files before modifying them
- Keep security in mind (OWASP top 10)
- Document decisions in .claude/scratchpad.md for session continuity

## Resources
- Project documentation: [link]
- API documentation: [link]
- Team conventions: [link]
