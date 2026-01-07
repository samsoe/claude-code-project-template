# Quick Start Guide

Get up and running with this Claude Code project template in 5 minutes.

## 1. Copy This Template

```bash
# Option 1: Use this repo as a template
# Click "Use this template" on GitHub

# Option 2: Copy files to your existing project
cp -r .claude /path/to/your/project/
cp CLAUDE.md /path/to/your/project/
cp .gitignore /path/to/your/project/.gitignore
```

## 2. Customize CLAUDE.md

Edit `CLAUDE.md` to add your project-specific information:

```markdown
# Project Instructions for Claude Code

## Project Overview
This is a [web app/API/CLI tool] built with [your stack].
Main technologies: [list key technologies]

## Code Style & Conventions
- [Your language] style: [your conventions]
- File naming: [your pattern]
- Testing: [your testing approach]
```

Keep it simple at first. You can expand it as you learn what instructions help Claude work better with your project.

## 3. Start a Claude Code Session

```bash
cd /path/to/your/project
claude
```

Claude will automatically read your `CLAUDE.md` file when starting.

## 4. Try Basic Commands

Test that everything is working:

```
Claude: Can you read the CLAUDE.md file and summarize what you learned about this project?
```

Check context usage:
```
/context
```

View available shortcuts:
```
Shift+?
```

## 5. Use the Scratchpad

As you work, document important decisions:

```
Claude: Please document this decision in .claude/scratchpad.md:
- We chose JWT authentication over sessions because we need stateless API
- Token expiration is 24 hours
- Refresh tokens stored in Redis
```

## Common First Tasks

### Exploring Your Codebase

```
Claude: Can you explore the codebase and document the main structure in the scratchpad?
```

Claude will use sub-agents to explore and then summarize findings.

### Adding a Feature

```
Claude: I want to add user authentication. Can you:
1. Explore how we currently handle users
2. Propose an approach
3. Implement it if I approve
```

Claude will use Plan mode to design the approach, then implement after approval.

### Debugging

```
Claude: There's a bug where users can't log in. Can you:
1. Find the login code
2. Identify the issue
3. Fix it
```

### Code Review

```
Claude: Review the changes I just made and check for:
- Security issues
- Performance problems
- Missing tests
```

## Essential Shortcuts

- `!` - Enter bash mode
- `@` - Mention a file
- `/think` - Request deeper reasoning
- `/context` - Check context usage
- `Esc + Esc` - Fork conversation
- `Ctrl + R` - Search prompt history

## Managing Context

Watch the context percentage in the status bar. When it reaches ~60%:

1. Document important findings to scratchpad:
```
Claude: Before we continue, please document all the key decisions and findings to .claude/scratchpad.md
```

2. Start a fresh conversation:
```
/clear
```

3. Resume if needed:
```
/resume
```

## Tips for Your First Session

### Do:
- Start with small, focused tasks
- Ask Claude to explain things you don't understand
- Use the scratchpad to maintain continuity
- Read files before asking Claude to modify them
- Monitor context usage

### Don't:
- Try to do everything in one conversation
- Let context grow beyond 60-70%
- Skip reading the documentation Claude produces
- Assume Claude remembers everything from previous sessions
- Over-engineer simple tasks

## Next Steps

### Create Personal Overrides

```bash
cp CLAUDE.md CLAUDE.local.md
# Edit CLAUDE.local.md with your personal preferences
```

### Add a Custom Skill

```
Claude: Create a skill for [your domain] best practices including [key topics]
Save it to .claude/skills/[name].md
```

### Try Different Models

Switch models based on task complexity:
- Most tasks: Sonnet 4.5 (fast, efficient)
- Complex debugging: Opus 4.5 (deeper reasoning)
- Simple searches: Haiku 3.5 (in sub-agents)

Change model with `/model` command.

### Set Up a Hook

Create a hook for notifications:
```bash
# Add to ~/.claude/hooks/stop.sh
osascript -e 'display notification "Claude finished" with title "Claude Code"'
```

## Troubleshooting

### Claude isn't reading my CLAUDE.md
- Check file is in project root
- Verify filename is exactly `CLAUDE.md`
- Try mentioning it explicitly: `@CLAUDE.md`

### Context filling up too fast
- Use sub-agents for exploration
- Write outputs to files instead of displaying
- Start fresh conversations more frequently
- Avoid reading very large files entirely

### Claude isn't following my instructions
- Make instructions more specific
- Add examples to CLAUDE.md
- Use skills for complex domain knowledge
- Try `/ultrathink` for better reasoning

### Performance is slow
- Check context usage (`/context`)
- Use Sonnet instead of Opus for routine tasks
- Use sub-agents for parallel work
- Start fresh conversations

## Learning More

- Read the full [README.md](README.md)
- Explore [.claude/commands/README.md](.claude/commands/README.md)
- Check [.claude/agents/README.md](.claude/agents/README.md)
- Review [.claude/skills/README.md](.claude/skills/README.md)
- Visit the blog posts that inspired this template:
  - [2 Weeks Experience](https://sankalp.bearblog.dev/my-claude-code-experience-after-2-weeks-of-usage/)
  - [2.0 Best Practices](https://sankalp.bearblog.dev/my-experience-with-claude-code-20-and-how-to-get-better-at-using-coding-agents/)

## Example First Session

Here's a complete example of a good first session:

```
You: Hi Claude! I'm starting a new project. Can you read CLAUDE.md and help me understand the recommended workflow?

Claude: [Reads and explains]

You: Great. Let's explore the codebase structure. Use an Explore agent to map out the main directories and file organization.

Claude: [Launches explore agent, provides summary]

You: Perfect. Can you document this structure in .claude/scratchpad.md under a "Project Structure" section?

Claude: [Documents the structure]

You: Now I want to add a new feature for user profiles. Can you:
1. Use plan mode to design the approach
2. Show me the plan for approval

Claude: [Switches to plan mode, designs approach]

You: Looks good! Go ahead and implement it.

Claude: [Implements the feature]

You: Before we continue, let's check context usage.

Claude: [Shows context at 45%]

You: Great. Please document what we accomplished today in the scratchpad.

Claude: [Documents the session]
```

## Philosophy

Remember the core principle: **Start simple, expand deliberately.**

You don't need to use every feature immediately. Start with:
1. Basic CLAUDE.md customization
2. Scratchpad for notes
3. Simple workflows

Add complexity (skills, custom agents, hooks) only when you find yourself repeating patterns.

---

Happy coding with Claude!
