# FlyRank — AI Assistant Context

Use this file to orient AI coding assistants (Claude Code, Cursor, etc.) to this project.

## Project

FlyRank is a capstone web app for tracking and analyzing search engine rankings. The goal is a full-stack product with a clean UI, reliable data pipeline, and AI-assisted development workflow.

## Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js (LTS) |
| Language | TypeScript |
| Frontend | React + Vite |
| Backend | Express (or Fastify) |
| Database | PostgreSQL (SQLite for local dev) |
| Styling | Tailwind CSS |
| Testing | Vitest |
| Linting | ESLint + Prettier |

## Conventions

### Git

- Use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`
- Reference issues in commit bodies when applicable: `#123`
- Keep commits small and focused

### Code

- Prefer TypeScript strict mode
- Use `async/await` over raw Promise chains
- Name files in kebab-case; React components in PascalCase
- Colocate tests next to source files (`*.test.ts`)
- No secrets in code — use `.env` (see `.env.example`)

### Project layout (planned)

```
src/
  client/     # React frontend
  server/     # API routes and services
  shared/     # Shared types and utilities
```

### AI workflow

- Read this file and `README.md` before making changes
- Match existing patterns in the codebase
- Run tests and lint before suggesting a commit
- Prefer minimal, focused diffs over large refactors
