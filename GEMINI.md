# Gemini Code Assistant Context

## Project Overview

This is a full-stack TypeScript monorepo starter project named "bhvr". It's designed to provide a modern, type-safe development experience with a clear separation of concerns between the client and server, while allowing for shared type definitions.

The project is structured as a monorepo using `bun` workspaces and `turbo` for build orchestration.

- **Main Technologies:**
    - **Runtime:** Bun
    - **Backend:** Hono
    - **Frontend:** React (with Vite)
    - **Monorepo Management:** Turbo
    - **Language:** TypeScript
    - **Linting/Formatting:** Biome

- **Architecture:**
    - `client/`: A React-based single-page application.
    - `server/`: A Hono-based API server.
    - `shared/`: A dedicated workspace for sharing TypeScript types and code between the client and server.

## Building and Running

The project uses `bun` as the package manager and `turbo` to manage the monorepo scripts.

- **Install Dependencies:**
  ```bash
  bun install
  ```

- **Development:**
  - Run all workspaces in development mode:
    ```bash
    bun run dev
    ```
  - Run only the client:
    ```bash
    bun run dev:client
    ```
  - Run only the server:
    ```bash
    bun run dev:server
    ```

- **Building:**
  - Build all workspaces:
    ```bash
    bun run build
    ```
  - Build only the client:
    ```bash
    bun run build:client
    ```
  - Build only the server:
    ```bash
    bun run build:server
    ```

- **Testing:**
  ```bash
  bun run test
  ```

## Development Conventions

- **Type Safety:** The project emphasizes end-to-end type safety. The `shared` workspace is the source of truth for types used by both the client and server.
- **Linting and Formatting:** The project uses Biome for linting and formatting. You can run the linter and formatter with the following commands:
  ```bash
  # Lint
  bun run lint

  # Format
  bun run format
  ```
- **Type Checking:**
  ```bash
  bun run type-check
  ```
- **Contribution:** (TODO: Add contribution guidelines if they exist).
