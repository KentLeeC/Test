# CLAUDE.md - AI Assistant Guide for Test Repository

**Last Updated:** 2025-11-17
**Repository:** KentLeeC/Test
**Current Branch:** claude/claude-md-mi35fvoukyvx3se4-01P6i5SADH4CexkrEjMojPCz

## Repository Overview

This is a test repository for development and experimentation. The codebase is currently minimal but structured to support iterative development and learning.

### Current Structure

```
/home/user/Test/
├── .git/                    # Git version control
├── Kent_lee/               # Main content directory
│   └── Test.txt           # Test file (contains: 111111333)
└── CLAUDE.md              # This file - AI assistant guide
```

### Repository Purpose

This repository serves as:
- A testing ground for development workflows
- A learning environment for version control practices
- A sandbox for experimentation with code and configurations

## Codebase Architecture

### Current State

**Status:** Minimal/Bootstrap Phase
**Language/Stack:** Not yet determined
**Build System:** Not yet configured
**Testing Framework:** Not yet configured

### Directory Structure

- **`Kent_lee/`** - Primary content directory
  - Currently contains test files
  - May evolve into a source directory or project folder

### Key Files

- **`Kent_lee/Test.txt`** (`Kent_lee/Test.txt:1`) - Test data file containing numeric content

## Development Workflow

### Git Branching Strategy

**Current Practice:**
- Development occurs on feature branches prefixed with `claude/`
- Branch naming pattern: `claude/claude-md-<session-id>`
- Main/master branch for stable releases (when established)

**Branch Workflow:**
1. All development happens on designated feature branches
2. Create branches locally if they don't exist
3. Commit with clear, descriptive messages
4. Push to origin using: `git push -u origin <branch-name>`
5. NEVER push to different branches without permission

### Commit Conventions

**Message Format:**
- Use clear, concise commit messages
- Focus on the "why" rather than just the "what"
- Examples from history:
  - "Test upload" - Initial content addition
  - "Test" - Testing operations

**Best Practices:**
- Stage relevant files only
- Review changes with `git diff` before committing
- Check status with `git status` after commits
- Follow repository's commit message style from `git log`

### Network Resilience

**For git push:**
- Always use: `git push -u origin <branch-name>`
- Retry up to 4 times on network errors with exponential backoff (2s, 4s, 8s, 16s)
- Branch must start with 'claude/' and end with matching session ID

**For git fetch/pull:**
- Prefer specific branches: `git fetch origin <branch-name>`
- Retry up to 4 times on network errors with exponential backoff
- Use: `git pull origin <branch-name>`

## Development Guidelines for AI Assistants

### File Operations

**Reading Files:**
- Use Read tool for file contents
- Prefer specialized tools over bash commands
- Check file existence before operations

**Editing Files:**
- ALWAYS prefer editing existing files over creating new ones
- Use Edit tool for modifications
- Preserve exact indentation and formatting
- Verify changes after editing

**Creating Files:**
- Only create files when absolutely necessary
- Avoid creating documentation files proactively
- Get user confirmation for significant additions

### Code Quality Standards

**Security:**
- Watch for command injection vulnerabilities
- Prevent XSS and SQL injection risks
- Follow OWASP Top 10 security practices
- Immediately fix insecure code when detected

**Code Style:**
- Maintain consistency with existing code
- Use clear, descriptive variable names
- Add comments only when they add value
- Follow language-specific conventions (when stack is determined)

### Task Management

**Using TodoWrite:**
- Create todos for multi-step tasks (3+ steps)
- Mark tasks as in_progress before starting
- Complete tasks immediately after finishing
- Keep only ONE task in_progress at a time
- Remove irrelevant tasks from the list

**Task States:**
- `pending` - Not yet started
- `in_progress` - Currently working
- `completed` - Successfully finished

**Task Format:**
- content: Imperative form ("Run tests", "Fix bug")
- activeForm: Present continuous ("Running tests", "Fixing bug")

### Search and Exploration

**When to Use Task Tool with Explore Agent:**
- Understanding codebase structure
- Finding where functionality is implemented
- Broad exploration tasks
- Multi-round search needs

**When to Use Direct Tools:**
- Specific file path known → Use Read
- Specific class/function → Use Glob
- Keyword in specific files → Use Grep

### Communication Style

- Be concise and technical
- No emojis unless requested
- Output directly, don't use bash echo for communication
- Use GitHub-flavored markdown
- Focus on facts over validation
- Professional objectivity

## Project-Specific Conventions

### Current Conventions

**File Naming:**
- Current pattern: `Test.txt` (capitalize first letter, descriptive)
- Follow consistent naming as project evolves

**Directory Organization:**
- User-specific or feature-specific directories (e.g., `Kent_lee/`)
- Keep related files together

### Future Considerations

As this repository grows, consider establishing:

**Build System:**
- Package manager (npm, pip, cargo, etc.)
- Build scripts and automation
- Dependency management

**Testing:**
- Testing framework selection
- Test directory structure (e.g., `tests/`, `__tests__/`)
- CI/CD integration

**Documentation:**
- README.md for project overview
- API documentation (if applicable)
- Contributing guidelines

**Code Organization:**
- Source directory (e.g., `src/`, `lib/`)
- Configuration files
- Environment management

## Common Tasks

### Adding New Features

1. Ensure you're on the correct feature branch
2. Plan the implementation (use TodoWrite for complex features)
3. Create or modify necessary files
4. Test changes (when testing framework exists)
5. Commit with descriptive message
6. Push to origin

### Making Changes

1. Read existing files first
2. Understand current structure
3. Make minimal, focused changes
4. Verify changes don't break existing functionality
5. Commit and push

### Exploring the Codebase

1. Start with directory structure overview
2. Read key files (Test.txt, future config files)
3. Check git history for context
4. Use Task tool for comprehensive exploration

## Git Remote

**Origin:** http://local_proxy@127.0.0.1:30863/git/KentLeeC/Test

**Important:**
- This is a local proxy endpoint
- Follow network resilience guidelines for all operations
- Retry with exponential backoff on failures

## Status and Metadata

**Last Analyzed:** 2025-11-17
**Total Files:** 1 (excluding .git)
**Git Status:** Clean working directory
**Recent Commits:**
- `1af7877` - Test
- `2a10889` - Test upload

## Notes for AI Assistants

1. **Repository is minimal:** Don't make assumptions about stack or structure
2. **Ask before creating:** Get user input on significant architectural decisions
3. **Preserve simplicity:** Don't over-engineer solutions
4. **Follow git workflow:** Always use designated feature branches
5. **Document changes:** Update this CLAUDE.md as the repository evolves
6. **Test responsibly:** When tests exist, always run them before committing
7. **Security first:** Even in test repos, avoid introducing vulnerabilities
8. **Stay organized:** Use TodoWrite for tracking multi-step operations

## Updating This Document

This CLAUDE.md should be updated when:
- Project structure significantly changes
- New conventions are established
- Build/test systems are added
- New directories or major files are created
- Development workflow changes

**To update:** Read this file, make necessary edits, commit with message describing what changed.

---

*This document is maintained for AI assistants working with this repository. Keep it current and comprehensive.*
