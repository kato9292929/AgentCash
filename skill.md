# AgentCash Skills

This document describes the Claude Code skills available for the [AgentCash](https://agentcash.dev) project.

## What are Skills?

Skills are custom slash commands that extend Claude Code with project-specific capabilities. Invoke them by typing `/<skill-name>` in Claude Code.

## Available Skills

### `/review`

Review staged or branch changes for correctness, security, and style.

**Usage:**
```
/review
/review <PR number>
```

### `/security-review`

Run a focused security audit of pending changes on the current branch — checks for injection vulnerabilities, credential leaks, authorization gaps, and OWASP Top 10 issues.

**Usage:**
```
/security-review
```

### `/simplify`

Scan recently changed code for quality, reuse, and efficiency issues, then apply fixes.

**Usage:**
```
/simplify
```

### `/init`

Generate a `CLAUDE.md` file with codebase documentation — architecture overview, key files, conventions, and common commands.

**Usage:**
```
/init
```

### `/update-config`

Configure Claude Code behaviors via `settings.json`: hooks, permissions, environment variables, and automated triggers.

**Usage:**
```
/update-config
```

**Examples:**
- "allow npm commands"
- "whenever Claude stops, show a summary"
- "set API_URL=https://api.agentcash.dev"

### `/fewer-permission-prompts`

Analyse recent transcripts and add an allowlist to `.claude/settings.json` to reduce repetitive permission prompts for safe read-only operations.

**Usage:**
```
/fewer-permission-prompts
```

### `/claude-api`

Build, debug, and optimise code that calls the Claude API (Anthropic SDK). Handles prompt caching, tool use, streaming, and model migrations.

**Usage:**
```
/claude-api
```

## Adding a New Skill

Place a Markdown file describing the skill in `.claude/skills/<skill-name>.md`. Claude Code will pick it up automatically on the next session.

Skill files follow this structure:

```markdown
# <skill-name>

One-sentence description shown in the skill list.

## Trigger

When Claude should invoke this skill automatically (optional).

## Instructions

Step-by-step instructions Claude will follow when the skill is invoked.
```

## Resources

- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code)
- [AgentCash repository](https://github.com/kato9292929/agentcash)
