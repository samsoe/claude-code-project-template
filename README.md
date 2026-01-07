```
   _____ _                 _        _____          _
  / ____| |               | |      / ____|        | |
 | |    | | __ _ _   _  __| | ___ | |     ___   __| | ___
 | |    | |/ _` | | | |/ _` |/ _ \| |    / _ \ / _` |/ _ \
 | |____| | (_| | |_| | (_| |  __/| |___| (_) | (_| |  __/
  \_____|_|\__,_|\__,_|\__,_|\___| \_____\___/ \__,_|\___|

          📋 Project Template for AI-Powered Development
```

# Claude Code Project Template

A best-practices repository template for starting projects with Claude Code, based on recommendations from experienced users.

## Credits

This template is based on insights and best practices shared by Sankalp Swami:
- [My Claude Code Experience After 2 Weeks of Usage](https://sankalp.bearblog.dev/my-claude-code-experience-after-2-weeks-of-usage/)
- [My Experience with Claude Code 2.0 and How to Get Better at Using Coding Agents](https://sankalp.bearblog.dev/my-experience-with-claude-code-20-and-how-to-get-better-at-using-coding-agents/)

## Repository Structure

```
.
├── CLAUDE.md                    # Project-specific instructions for Claude
├── CLAUDE.local.md              # Local overrides (gitignored)
├── .claude/
│   ├── commands/                # Custom Claude Code commands
│   ├── agents/                  # Custom sub-agents
│   ├── skills/                  # Reusable skill definitions (<500 lines each)
│   └── scratchpad.md            # Session notes and decision documentation
├── README.md                    # This file
└── .gitignore                   # Git ignore patterns
```

## Getting Started

### 1. Customize CLAUDE.md

Edit `CLAUDE.md` to include:
- Project overview and architecture
- Code style and conventions
- Workflow preferences
- Common tasks and patterns
- Project-specific guidelines

**Tip**: Start simple, expand deliberately. Don't try to document everything upfront.

### 2. Create CLAUDE.local.md (Optional)

For personal preferences that shouldn't be committed:
```bash
cp CLAUDE.md CLAUDE.local.md
# Edit CLAUDE.local.md with your personal preferences
```

### 3. Use the Scratchpad

The `.claude/scratchpad.md` file is for documenting:
- Decisions made during development
- Branch-specific analysis
- Important findings to preserve across sessions
- Todo lists and progress tracking

## Best Practices

### Context Management

- **Monitor context usage**: Use `/context` to check usage percentage
- **Stay under 60%**: Start fresh conversations when reaching 60% context
- **Document before switching**: Have Claude write findings to scratchpad before starting fresh
- **Use `/resume`**: Return to previous sessions instead of scrolling up

### Model Selection

- **Sonnet 4.5**: Use for 80-90% of tasks (fast, efficient, strong agentic capabilities)
- **Opus 4.5**: Switch for complex debugging or architectural decisions
- **Haiku 3.5**: Use in sub-agents for simple search/grep tasks

### Workflow Techniques

- **Plan mode**: Use `Shift+Tab` to toggle Plan mode for architectural decisions
- **Sub-agents**: Launch parallel Explore agents for codebase discovery
- **File outputs**: Ask Claude to write outputs to files instead of just displaying them
- **Checkpointing**: Use `Esc + Esc` to fork conversations and explore alternatives

### Essential Commands

- `!` - Bash mode without opening new terminals
- `@` - Mention specific files
- `Shift+?` - View all shortcuts
- `/think`, `/think hard`, `/ultrathink` - Different reasoning depths
- `/resume` - Continue previous conversations
- `/context` - Check context usage
- `/review` - Review code changes (requires GitHub CLI)

### Memory System

Claude Code uses recursive memory lookup:
1. Checks current directory for CLAUDE.md and CLAUDE.local.md
2. Walks up parent directories to find additional CLAUDE.md files
3. Combines all instructions at session start

This allows:
- Global instructions at `~/.claude/CLAUDE.md`
- Project-specific instructions in project root
- Tiered instructions in monorepos

## Tips for Effective Use

### Before Starting Work

1. Read the CLAUDE.md to understand project context
2. Ask clarifying questions before implementation
3. Use Explore sub-agents to understand relevant code
4. Have the main agent read key files directly (don't rely only on summaries)

### During Development

1. Use todo lists for complex multi-step tasks
2. Document important decisions in scratchpad.md
3. Write outputs to files for better documentation
4. Monitor context usage and compact when needed

### Code Quality

1. Avoid over-engineering - only make necessary changes
2. Read files before modifying them
3. Keep security in mind (OWASP top 10)
4. Don't add features beyond what was asked
5. Trust internal code - only validate at system boundaries

### When Stuck

1. Start a fresh conversation (document findings first)
2. Switch to Opus 4.5 for difficult debugging
3. Use `/ultrathink` for rigorous analysis
4. Try "throw-away first drafts" to reveal decision patterns

## Directory Details

### .claude/commands/

Store custom commands here. Commands are useful for:
- Repetitive tasks with static instructions
- Project-specific workflows
- Team-shared automation

Ask Claude to create commands when you find yourself repeating the same instructions.

### .claude/agents/

Store custom sub-agent definitions. Sub-agents are useful for:
- Specialized exploration patterns
- Background monitoring tasks
- Parallel processing of independent tasks

Pre-defined agents include: Explore, Plan, and claude-code-guide.

### .claude/skills/

Store reusable skill definitions (keep under 500 lines each). Skills are useful for:
- Domain expertise loaded on-demand
- Reducing CLAUDE.md bloat
- Sharing functionality across projects

Split large skills into multiple files to reduce cognitive load.

## Advanced Features

### Hooks

Trigger bash scripts at lifecycle points:
- `UserPromptSubmit` - After user sends a prompt
- `Stop` - After Claude finishes responding

Example uses:
- Notification sounds on completion
- Automated task continuation
- Logging and monitoring

### MCP Servers

Consider using MCP servers to:
- Reduce context bloat from tool definitions
- Enable code execution patterns
- Integrate external services

### Plugins

Share functionality across projects and teams using plugins instead of duplicating configurations.

## Resources

- [Claude Code Documentation](https://claude.com/claude-code)
- [Blog: Claude Code Experience After 2 Weeks](https://sankalp.bearblog.dev/my-claude-code-experience-after-2-weeks-of-usage/)
- [Blog: Claude Code 2.0 Best Practices](https://sankalp.bearblog.dev/my-experience-with-claude-code-20-and-how-to-get-better-at-using-coding-agents/)

## Contributing

When adding to this template:
1. Keep instructions clear and actionable
2. Maintain the "start simple" philosophy
3. Add examples for complex concepts
4. Update the table of contents if needed

## License

MIT License - see [LICENSE](LICENSE) file for details.
