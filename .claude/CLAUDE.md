# ClaudeCode Project

## Overview
<!-- Describe your project's purpose in 1-2 sentences -->
This project is: [FILL IN YOUR PROJECT DESCRIPTION]

## Tech Stack
<!-- List your technologies -->
- Language:
- Framework:
- Database:
- Testing:
- Package Manager:

## Project Structure
```
ClaudeCode/
├── .claude/
│   └── CLAUDE.md        # This file - project context for Claude
├── .gitignore
├── README.md
├── src/                 # Source code
│   ├── components/      # UI components (if applicable)
│   ├── services/        # Business logic
│   ├── utils/           # Utility functions
│   └── types/           # Type definitions
├── tests/               # Test files
├── docs/                # Documentation
└── scripts/             # Build/deploy scripts
```

## Coding Conventions

### General
- Use descriptive variable and function names
- Keep functions small and focused (single responsibility)
- Write self-documenting code; add comments only for complex logic
- Handle errors explicitly, never silently swallow exceptions

### Naming
- Files: `kebab-case.ts`
- Classes: `PascalCase`
- Functions/variables: `camelCase`
- Constants: `SCREAMING_SNAKE_CASE`
- Private members: prefix with `_`

### Git
- Commit messages: imperative mood ("Add feature" not "Added feature")
- Branch naming: `feature/`, `fix/`, `refactor/`, `docs/`
- Always create feature branches, never commit directly to main/master

## Important Rules for Claude

### DO
- Read existing code before making changes
- Follow existing patterns in the codebase
- Write tests for new functionality
- Keep changes minimal and focused
- Ask for clarification when requirements are ambiguous

### DON'T
- Never commit secrets, API keys, or credentials
- Never modify files in `/legacy` or `/vendor` (if they exist)
- Don't over-engineer simple solutions
- Don't add dependencies without justification
- Don't change unrelated code when fixing bugs

## Environment Setup

### Prerequisites
<!-- List required software -->
- Node.js >= 18 (if applicable)
- Git

### Installation
```bash
# Clone the repo
git clone https://github.com/nlabranche/ClaudeCode.git
cd ClaudeCode

# Install dependencies
# npm install (when applicable)
```

### Environment Variables
Create a `.env` file (never commit this):
```
# DATABASE_URL=
# API_KEY=
# SECRET_KEY=
```

## Common Commands
```bash
# Development
# npm run dev          # Start dev server
# npm run build        # Build for production

# Testing
# npm test             # Run all tests
# npm run test:watch   # Run tests in watch mode
# npm run test:coverage # Run with coverage

# Code Quality
# npm run lint         # Check linting
# npm run lint:fix     # Fix linting issues
# npm run format       # Format code

# Database (if applicable)
# npm run db:migrate   # Run migrations
# npm run db:seed      # Seed database
```

## API Endpoints (if applicable)
<!-- Document your API structure -->
```
GET    /api/v1/resource      # List resources
POST   /api/v1/resource      # Create resource
GET    /api/v1/resource/:id  # Get single resource
PUT    /api/v1/resource/:id  # Update resource
DELETE /api/v1/resource/:id  # Delete resource
```

## Database Schema (if applicable)
<!-- Document key tables/collections -->

## Third-Party Services
<!-- List external services the project depends on -->
- Hosting:
- Database:
- Auth:
- Storage:
- Monitoring:

## Known Issues / Technical Debt
<!-- Track things that need fixing -->
- [ ]

## Architecture Decisions
<!-- Document important decisions and their reasoning -->

## Deployment
<!-- How to deploy the project -->

## Troubleshooting
<!-- Common issues and their solutions -->

---
*Last updated: 2026-02-04*
*Maintainer: @nlabranche*
