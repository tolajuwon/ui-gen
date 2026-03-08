# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup          # First-time setup: install deps, generate Prisma client, run migrations
npm run dev            # Start dev server with Turbopack (localhost:3000)
npm run build          # Production build
npm run lint           # ESLint
npm test               # Vitest unit tests
npm run db:reset       # Reset SQLite database
```

Environment: Set `ANTHROPIC_API_KEY` in `.env`. Without it, the app uses a mock provider that generates demo components.

## Architecture

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude generates them via streaming tool calls; results appear in an iframe preview.

### Request Flow

1. User submits message in `ChatInterface` → `ChatContext` → `POST /api/chat`
2. API route streams Claude responses using Vercel AI SDK (`@ai-sdk/anthropic`)
3. Claude uses two tools to modify the virtual file system:
   - **`str_replace_editor`** (`src/lib/tools/str-replace.ts`): create/view/edit files
   - **`file_manager`** (`src/lib/tools/file-manager.ts`): rename/delete files
4. File changes propagate via `FileSystemContext` to `FileTree` and `CodeEditor`
5. `PreviewFrame` compiles JSX in-browser with Babel standalone and renders in an iframe
6. On completion, the API saves the project (messages + serialized VFS) to SQLite via Prisma

### Virtual File System

`src/lib/file-system.ts` — `VirtualFileSystem` class maintains an in-memory tree (no disk writes). Claude always generates `/App.jsx` as the entry point and uses `@/` imports for project files. The VFS serializes to JSON for database persistence.

### LLM Provider

`src/lib/provider.ts` — Abstracts between real (`@ai-sdk/anthropic`, Claude claude-haiku-4-5) and mock (deterministic demo components). Max steps: 40 real, 4 mock.

### Auth

JWT in HTTP-only cookies (7-day TTL). Server actions in `src/actions/`. Middleware (`middleware.ts`) protects `/api/projects` and `/api/filesystem`. Anonymous users can use the app but cannot persist projects.

### Database

Prisma + SQLite (`prisma/dev.db`). Two models:
- **User**: email/password (bcrypt), owns projects
- **Project**: stores `messages` (JSON array) and `data` (serialized VFS JSON), optional `userId`

### Path Alias

`@/*` maps to `./src/*` (tsconfig.json).

### Key Files

| File | Purpose |
|------|---------|
| `src/app/api/chat/route.ts` | AI streaming endpoint |
| `src/lib/file-system.ts` | Virtual file system |
| `src/lib/provider.ts` | LLM abstraction |
| `src/lib/contexts/file-system-context.tsx` | VFS React state |
| `src/lib/contexts/chat-context.tsx` | Chat React state |
| `src/lib/prompts/generation.tsx` | Claude system prompt |
| `src/lib/transform/jsx-transformer.ts` | Babel JSX → iframe HTML |
| `src/app/main-content.tsx` | Root UI layout (split panels) |
| `prisma/schema.prisma` | DB schema |
