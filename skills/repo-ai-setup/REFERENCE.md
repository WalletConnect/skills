# Repo Setup Reference

## AGENTS.md Format Guide

Expected sections (not a rigid template — adapt to the repo):

```markdown
# AGENTS.md

This file provides guidance to AI coding agents working with this repository.

## Repository Purpose
Brief description of what the project does and its role in the ecosystem.

## Architecture
High-level directory structure and key modules.

## Tech Stack
Languages, frameworks, and major dependencies.

## Commands
```bash
# Build
<build command>

# Test
<test command>

# Lint
<lint command>

# Format
<format command>
```

## Testing
Testing conventions, frameworks, and patterns used.

## Code Style & Conventions
Naming conventions, file organization patterns, import ordering, etc.

## Development Workflow
Branch strategy, PR process, CI/CD notes.
```

Key principles:
- Agent-agnostic language (no "Claude" or tool-specific references)
- Focus on what an AI agent needs to be productive in the codebase
- Include runnable commands (build, test, lint) so agents can verify their work
- Keep concise — link to detailed docs rather than duplicating them
