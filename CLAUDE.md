# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

- **Name**: claude-code
- **Owner**: avitouitou
- **Status**: Newly initialized repository (no application code yet)
- **Remote**: `origin` at the configured git server

## Current State

This repository is in its initial setup phase. There is no source code, build configuration, or dependency manifest present yet. This CLAUDE.md should be updated as the project takes shape.

## Development Workflow

### Branch Conventions

- Feature branches should use the format: `claude/<description>-<id>`
- Always push with: `git push -u origin <branch-name>`
- Keep commits atomic with clear, descriptive messages

### Getting Started (once the project is populated)

Update this section with:
1. Language/runtime requirements (e.g., Node.js version, Python version)
2. Dependency installation steps (e.g., `npm install`, `pip install -r requirements.txt`)
3. Build commands
4. How to run the application locally
5. How to run tests

## Conventions for AI Assistants

### General Guidelines

- Read existing code before proposing changes; never modify files you haven't read
- Keep changes minimal and focused on the task at hand
- Do not add unnecessary abstractions, comments, or features beyond what is requested
- Avoid introducing security vulnerabilities (injection, XSS, etc.)
- Prefer editing existing files over creating new ones

### Code Style

Update this section with project-specific style rules once a linter/formatter configuration is in place (e.g., ESLint, Prettier, Black, Ruff).

### Testing

Update this section with:
- Test framework in use (e.g., Jest, Vitest, pytest)
- How to run the full test suite
- How to run a single test file
- Any coverage requirements

### CI/CD

Update this section once a CI pipeline is configured (e.g., GitHub Actions workflows).

## Project Structure

```
claude-code/
  CLAUDE.md          # This file — guidance for AI assistants
```

Update this tree as directories and files are added.

## Key Files to Know About

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidance (this file) |

Update this table as the project grows.
