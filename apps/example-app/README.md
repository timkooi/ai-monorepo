# Example App

A template application demonstrating monorepo patterns and conventions.

## Overview

This is a minimal TypeScript application that serves as a starting point for new projects in the monorepo. Copy this directory when creating new applications.

## Getting Started

```bash
# Install dependencies (from monorepo root)
pnpm install

# Run in development mode
pnpm dev

# Build for production
pnpm build

# Run production build
pnpm start
```

## Project Structure

```
example-app/
├── CLAUDE.md       # AI agent context (read by Claude Code)
├── README.md       # Human documentation (this file)
├── package.json    # Dependencies and scripts
├── tsconfig.json   # TypeScript configuration
└── src/
    └── index.ts    # Application entry point
```

## Creating a New App

1. Copy this directory to `apps/your-app-name/`
2. Update `package.json` with new name and dependencies
3. Update `CLAUDE.md` with project-specific context
4. Update `README.md` with human-readable documentation
5. Add your app to the root `CLAUDE.md` project directory
