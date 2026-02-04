# AI Monorepo

A pnpm workspace monorepo optimized for AI agent interaction with clear project isolation.

## Project Directory

| Project | Location | Description |
|---------|----------|-------------|
| example-app | `apps/example-app/` | Template app demonstrating monorepo patterns |

## Working in This Monorepo

**When working on a specific project:**
1. Navigate to that project's directory (e.g., `apps/example-app/`)
2. Read its `CLAUDE.md` first for project-specific context
3. Stay focused within that project's directory unless cross-project changes are needed

## Cross-Cutting Concerns

### Package Manager
- Uses **pnpm** with workspaces
- Run `pnpm install` from root to install all dependencies
- Use `pnpm -F <package-name> <command>` to run commands in specific packages

### Workspace Scripts
- `pnpm dev` - Run dev servers across all projects
- `pnpm build` - Build all projects
- `pnpm test` - Run tests across all projects

### Adding New Projects
1. Create directory in `apps/` (for applications) or `packages/` (for shared libraries)
2. Add `package.json` with appropriate name
3. Add `CLAUDE.md` with project-specific context
4. Run `pnpm install` from root

### Conventions
- Each project manages its own dependencies
- Shared packages live in `packages/` and are referenced via workspace protocol (`workspace:*`)
- Each project has its own `CLAUDE.md` for AI agent context

## Multi-Language Support
This structure supports mixed tech stacks:
- **JS/TS**: Use pnpm workspace linking
- **Python**: Add `pyproject.toml`, listed in pnpm-workspace.yaml but managed independently
- **Go**: Standard Go modules, independent of Node tooling
- All projects get their own `CLAUDE.md` regardless of language
