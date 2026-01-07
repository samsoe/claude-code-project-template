# Custom Sub-Agents

This directory contains custom sub-agent definitions for specialized tasks.

## What are Sub-Agents?

Sub-agents are specialized Claude instances that can be launched to handle specific tasks in parallel or with focused tool access. They're useful for:
- Specialized exploration patterns
- Background monitoring tasks
- Parallel processing of independent tasks
- Focused analysis with specific tool restrictions

## Built-in Sub-Agents

Claude Code comes with several pre-defined agents:
- **Explore**: Read-only codebase navigation (glob/grep/read/bash)
- **General-purpose**: Full tool access, inherits conversation context
- **Plan**: Software architecture and implementation planning
- **claude-code-guide**: Documentation and feature lookups

## When to Create Custom Sub-Agents

Create custom sub-agents when you have:
- Repetitive exploration patterns specific to your codebase
- Background tasks that need to run independently
- Specialized analysis requiring specific tool combinations
- Team-shared investigation workflows

## Example Custom Agent

### database-explorer.md
```markdown
# Database Explorer Agent

You are a specialized agent for exploring database schemas and queries.

## Your Tools
- Read: For examining migration files and schema definitions
- Grep: For finding database queries across the codebase
- Bash: For running database inspection commands

## Your Task
When invoked, you should:
1. Locate all database migration files
2. Identify the current schema structure
3. Find all queries that interact with the specified tables
4. Report on relationships and constraints
5. Highlight any potential issues (missing indexes, N+1 queries, etc.)

## Output Format
Provide a structured report:
- Schema overview
- Table relationships
- Query patterns found
- Performance considerations
- Recommended improvements
```

### log-monitor.md
```markdown
# Log Monitor Agent

You are a background agent that monitors application logs.

## Your Tools
- Bash: For tailing log files
- Read: For examining recent log entries

## Your Task
When invoked with a log file path:
1. Begin tailing the log file
2. Watch for ERROR or WARN level messages
3. Identify patterns in errors
4. Report significant issues immediately
5. Summarize findings when stopped

## Alert Criteria
Report immediately if you see:
- Stack traces
- Database connection failures
- Authentication errors
- Rate limiting triggers
- Unexpected exceptions

## Output Format
For each significant event:
- Timestamp
- Severity level
- Error message
- Relevant context
- Suggested action
```

## Creating Custom Agents

Ask Claude to create a custom agent when you identify a repetitive pattern. Example:

```
"Create a custom agent that explores our API endpoints, finds all related tests, and checks for proper error handling"
```

## Agent Structure

Custom agents typically include:
1. **Purpose**: What the agent specializes in
2. **Tool Access**: Which tools the agent should use
3. **Task Definition**: What the agent should do when invoked
4. **Output Format**: How results should be structured
5. **Constraints**: Any limitations or guidelines

## Usage Tips

- Keep agents focused on a single domain
- Specify tool access clearly
- Define output formats for consistency
- Use background agents for monitoring tasks
- Launch multiple agents concurrently when possible

## Launching Agents

Use the Task tool to launch agents:
```
Task tool with subagent_type='database-explorer'
```

Agents can be launched in parallel by making multiple Task tool calls in a single message.

## Best Practices

1. **Thoroughness Levels**: For explore-type agents, specify thoroughness ("quick", "medium", "very thorough")
2. **Context Efficiency**: Use specialized agents to reduce main conversation context
3. **Read After Summarize**: Have the main agent read important files directly after agent summaries
4. **Background Tasks**: Use `run_in_background=true` for long-running tasks
5. **Resumable**: Design agents to be resumable if they need multiple steps

## Advanced Patterns

### Parallel Exploration
Launch multiple agents to explore different parts of the codebase simultaneously:
- One agent for frontend components
- One agent for backend API routes
- One agent for database queries

### Hierarchical Analysis
Use agents in layers:
1. Explore agent finds relevant files
2. Main agent reads key files directly
3. Specialized agent performs deep analysis

### Continuous Monitoring
Background agents can monitor:
- Build processes
- Test execution
- Log files
- Performance metrics
