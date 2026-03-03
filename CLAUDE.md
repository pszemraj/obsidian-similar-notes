# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Similar Notes is an Obsidian plugin that provides semantic note recommendations using ML embeddings. It supports multiple embedding providers (built-in Transformers.js, OpenAI, Ollama, Gemini) and uses Orama for vector search. All built-in embedding runs locally via Web Workers — no external API calls required for the default setup.

## Commands

- `npm run dev` — Development build with watch mode (esbuild)
- `npm run build` — Production build with TypeScript checking (`tsc -noEmit` then esbuild)
- `npm run test` — Run all tests (builds workers first, then `vitest run`)
- `npm run test:watch` — Run tests in watch mode
- `npm run test -- path/to/test` — Run a specific test file
- `npm run lint` — ESLint on `src/` (`.ts`, `.tsx`)
- `npm run lint:fix` — ESLint with auto-fix
- `npm run install-local` — Build and copy to local Obsidian vault via `scripts/install-local.sh`

**Important**: Tests require a worker pre-build step (`node esbuild.config.mjs workers-only`), which `npm run test` handles automatically. If running vitest directly, build workers first.

## Architecture

The codebase follows DDD with Hexagonal Architecture (Ports and Adapters). Read `docs/architecture.md` for the full directory layout and service descriptions.

### Dependency Wiring

All services are manually wired in `src/main.ts` (`MainPlugin`). There is no DI container. The plugin lifecycle:

1. `onload()` — Loads settings, registers events, defers heavy init to `onLayoutReady`
2. `initializeServices()` — Creates repositories and services in dependency order, starts the indexing loop
3. `onunload()` — Disposes workers, stops indexing, cleans up

### Provider Strategy Pattern

`EmbeddingService` (domain service) delegates to `EmbeddingProvider` implementations:
- `TransformersEmbeddingProvider` — Local Transformers.js via Web Worker (built-in)
- `OpenAIEmbeddingProvider` — OpenAI-compatible REST APIs
- `OllamaEmbeddingProvider` — Local Ollama server
- `GeminiEmbeddingProvider` — Google Gemini API

The `EmbeddingProvider` interface (`src/domain/service/EmbeddingProvider.ts`) defines the contract. Cloud providers support parallel file processing; local providers run sequentially.

### Data Flow

1. **NoteChangeQueue** (`src/services/noteChangeQueue.ts`) — Watches vault events, debounces file changes, maintains a processing queue
2. **NoteIndexingService** (`src/application/NoteIndexingService.ts`) — Polls the queue in a loop, processes changes (chunk → embed → store)
3. **NoteChunkingService** — Splits note content using LangChain text splitters (implementation: `infrastructure/LangchainNoteChunkingService.ts`)
4. **OramaNoteChunkRepository** — Stores embeddings in Orama vector DB, runs in a Web Worker via Comlink
5. **SimilarNoteFinder** / **SimilarNoteCoordinator** — Queries vectors and manages the UI result model (RxJS `BehaviorSubject`)

### Workers and Comlink

Two Web Workers, both managed via `WorkerManager<T>` which wraps Comlink:
- `src/domain/service/transformers.worker.ts` — ML model inference
- `src/adapter/orama/orama.worker.ts` — Vector DB operations

Workers are inlined at build time by `esbuild-plugin-inline-worker`. For tests, workers are pre-built to `public/` directory as IIFE bundles.

### Reactivity

RxJS Observables propagate state changes (model busy, download progress, errors, note change counts) from services to UI components. Settings changes flow via `SettingsService.getNewSettingsObservable()`.

### Storage

- **IndexedDB** — Primary storage for embeddings and file modification times (device-local, does not sync)
- **Obsidian data.json** — Plugin settings (syncs with vault)

### UI

React components render within Obsidian's UI framework:
- `SimilarNotesSettingTab.tsx` — Settings panel (composed of provider-specific sections)
- `NoteBottomViewReact.tsx` — Inline similar notes at bottom of note
- `SimilarNotesSidebarView.tsx` — Sidebar panel
- `SemanticSearchModal.tsx` — Cmd+Shift+O semantic search modal

Non-React Obsidian views (`NoteBottomView.ts`, `StatusBarView.ts`) bridge to React where needed.

## Testing

- Vitest + jsdom + React Testing Library
- Obsidian API mocked globally in `src/test-setup.ts` (also `src/__mocks__/obsidian.ts`)
- `fake-indexeddb` used for IndexedDB in tests
- Test files colocated in `__tests__/` directories alongside source
- Path alias `@/` maps to `src/` (configured in both `tsconfig.json` and `vitest.config.ts`)

## Code Conventions

- 4-space indentation (enforced by ESLint)
- Max 400 lines per file, max 150 lines per function (ESLint `max-lines`, `max-lines-per-function`)
- Unused vars must be prefixed with `_` (ESLint `@typescript-eslint/no-unused-vars`)
- TypeScript path alias: `@/*` → `src/*`
- React JSX transform (no `import React` needed)
- `obsidian` is external in the build — never bundled, always provided by the host
