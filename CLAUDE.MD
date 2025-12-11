# CLAUDE.MD - AI Assistant Guide for Kolibritools

## Project Overview

**Kolibritools** is a collection of tools and utilities.

### Purpose
This file provides context and guidelines for AI assistants (like Claude) working on this project.

## Project Structure

```
kolibritools/
├── CLAUDE.MD          # This file - AI assistant guide
├── README.md          # User-facing documentation
├── src/              # Source code
├── tests/            # Test files
└── docs/             # Additional documentation
```

## Technology Stack

- **Language**: [To be determined]
- **Framework**: [To be determined]
- **Package Manager**: [To be determined]
- **Testing**: [To be determined]

## Development Guidelines

### Code Style
- Follow language-specific best practices
- Keep code simple and maintainable
- Avoid over-engineering
- Only add features that are explicitly requested

### Testing
- Write tests for new functionality
- Ensure existing tests pass before committing
- Run the test suite: `[command to be added]`

### Git Workflow
- Work on feature branches with prefix `claude/`
- Write clear, descriptive commit messages
- Keep commits focused and atomic
- Push changes when features are complete

## Common Tasks

### Setup
```bash
# Clone the repository
git clone [repository-url]
cd kolibritools

# Install dependencies
[command to be added]
```

### Development
```bash
# Run the project
[command to be added]

# Run tests
[command to be added]

# Build
[command to be added]
```

### Adding New Features
1. Understand the existing codebase first
2. Read relevant files before making changes
3. Follow existing patterns and conventions
4. Write tests for new functionality
5. Update documentation as needed

## Key Files and Locations

- **Main entry point**: [To be determined]
- **Configuration**: [To be determined]
- **Tests**: [To be determined]

## Dependencies and External Services

[To be added as project develops]

## Important Notes

### Security Considerations
- Never commit secrets, API keys, or credentials
- Validate user input at system boundaries
- Follow OWASP guidelines for web applications

### Performance Considerations
- [To be added based on project requirements]

### Known Issues and Limitations
- [To be documented as they arise]

## Project-Specific Context

### Naming Conventions
- **Files**: [To be determined]
- **Functions/Methods**: [To be determined]
- **Variables**: [To be determined]
- **Constants**: [To be determined]

### Architecture Patterns
- [To be documented as architecture develops]

### Testing Strategy
- [To be documented]

## Resources

- **Documentation**: [To be added]
- **Issue Tracker**: GitHub Issues
- **Contributing Guide**: [To be added]

## AI Assistant Guidelines

When working on this project:

1. **Always read files before modifying them** - Never propose changes to code you haven't seen
2. **Use the TodoWrite tool** to track progress on multi-step tasks
3. **Keep changes focused** - Only modify what's necessary for the task
4. **Follow the git workflow** - Work on the designated branch and push when complete
5. **Avoid backwards-compatibility hacks** - If something is unused, delete it completely
6. **Don't add unnecessary features** - Focus on what was explicitly requested
7. **Write secure code** - Be careful of injection vulnerabilities and other security issues

## Changelog

- **2025-12-11**: Initial CLAUDE.MD created for new repository

---

**Note**: This file should be updated as the project evolves. Keep it current with:
- New technologies or frameworks adopted
- Changes to project structure
- Important architectural decisions
- Common gotchas or issues discovered
- New development workflows or tools
