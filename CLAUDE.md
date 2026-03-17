# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build for production
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset database
npm run db:reset
```

The app runs at http://localhost:3000. Set `ANTHROPIC_API_KEY` in `.env` to use real Claude; without it a `MockLanguageModel` is used that returns static components.

## Architecture

UIGen is a Next.js 15 App Router application where users chat with Claude to generate React components that appear in a live preview.

### Request flow

1. User submits a chat message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. The route reconstructs a `VirtualFileSystem` from serialized state sent by the client, then calls `streamText` with two tools: `str_replace_editor` and `file_manager`
3. As the AI streams tool calls back, the client-side `ChatContext` invokes `handleToolCall` on the `FileSystemContext`, which updates the in-memory VFS
4. `PreviewFrame` re-renders whenever `refreshTrigger` increments: it calls `createImportMap` to transpile all files via Babel standalone and builds blob URLs, then injects an importmap + module script into an `<iframe srcdoc>`

### Virtual File System

`VirtualFileSystem` (`src/lib/file-system.ts`) is a purely in-memory tree using `Map<string, FileNode>`. Files are never written to disk. The VFS is serialized to JSON and stored in the Prisma `Project.data` column for authenticated users. Anonymous work is tracked in `localStorage` via `src/lib/anon-work-tracker.ts`.

### Context providers

`FileSystemProvider` must wrap `ChatProvider` (both in `src/lib/contexts/`). `FileSystemProvider` owns the VFS instance and exposes `handleToolCall` which routes `str_replace_editor` commands (`create`, `str_replace`, `insert`) and `file_manager` commands (`rename`, `delete`) to the VFS.

### AI tools

- `str_replace_editor` (`src/lib/tools/str-replace.ts`) — text editor style tool for viewing/creating/editing files
- `file_manager` (`src/lib/tools/file-manager.ts`) — rename and delete operations

### JSX transformer / preview

`src/lib/transform/jsx-transformer.ts` handles:
- Transpiling `.js/.jsx/.ts/.tsx` files with `@babel/standalone` (React automatic runtime + TypeScript)
- Building an ES module importmap with blob URLs for local files
- Resolving third-party imports via `https://esm.sh/`
- Generating placeholder stub modules for unresolved local imports
- `createPreviewHTML` injects Tailwind CDN, the importmap, and a module script that mounts the React app; syntax errors are rendered inline rather than crashing

### Authentication

JWT-based auth via `jose` (`src/lib/auth.ts`). Sessions stored in an httpOnly cookie (`auth-token`), expire after 7 days. `src/middleware.ts` protects routes. Passwords hashed with `bcrypt`. No external auth provider.

### Database

Prisma with SQLite (`prisma/dev.db`). Two models:
- `User` — email + hashed password
- `Project` — belongs to a `User?` (nullable for anonymous), stores `messages` and `data` as JSON strings

Prisma client is generated to `src/generated/prisma`.

### Page routing

- `/` — redirects authenticated users to their most recent project; shows anonymous chat UI otherwise
- `/[projectId]` — loads project from DB, passes messages + file data to `MainContent`

### Mock provider

When `ANTHROPIC_API_KEY` is absent, `getLanguageModel()` returns `MockLanguageModel` which simulates tool-call sequences to generate a simple counter/form/card component. `maxSteps` is capped at 4 for mock vs 40 for real Claude.
