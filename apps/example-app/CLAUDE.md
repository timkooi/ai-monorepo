# Example App

A template application demonstrating monorepo patterns and conventions.

## What This Project Does

This is a minimal TypeScript application serving as a template for new projects in the monorepo. It demonstrates:
- Project structure conventions
- How to document a project for AI agents
- Basic TypeScript setup

## Key Files

| File | Purpose |
|------|---------|
| `src/index.ts` | Application entry point |
| `package.json` | Dependencies and scripts |

## Dependencies

**Internal (monorepo packages):**
- None currently

**External:**
- TypeScript (dev dependency)

## Running the Project

```bash
# From this directory or monorepo root
pnpm dev      # Run in development mode
pnpm build    # Compile TypeScript
pnpm test     # Run tests
```

## Project-Specific Conventions

- Entry point is always `src/index.ts`
- Build output goes to `dist/`
- Use ES modules (`"type": "module"` in package.json)

## Adding Features

When adding new functionality:
1. Create new files in `src/`
2. Export from `src/index.ts` if needed for external use
3. Update this CLAUDE.md if adding significant new components
