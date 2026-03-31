# System Architecture

[中文](./README.zh-CN.md)

This document describes the system architecture visible in the current `claude-code` source snapshot.

## Scope

This repository snapshot clearly contains the client-side runtime, CLI/TUI orchestration, tool system, MCP integration surface, state model, plugin/skill loading, and part of the direct-connect client implementation.

At the same time, some modules referenced by `main.tsx` are not present in this snapshot, especially parts of the session server / direct-connect server path. For that reason, this document describes:

- what is directly visible in source,
- what can be inferred safely from call sites and type contracts,
- and where the current snapshot is incomplete.

## High-Level View

At a high level, the project is a multi-mode runtime centered around the `claude` command:

- `entrypoints/cli.tsx` is the lightweight process entrypoint.
- `main.tsx` is the orchestration hub that parses flags, selects a mode, initializes runtime services, and launches either TUI, headless execution, MCP server mode, or remote-related flows.
- `QueryEngine.ts` and `query.ts` drive the conversation loop, message state, tool execution, budget tracking, and streaming behavior.
- `Tool.ts` and `tools.ts` define the tool contract and assemble the built-in tool pool.
- `commands.ts`, `skills/`, `plugins/`, and MCP runtime integration provide extensibility.
- `state/AppStateStore.ts` defines the shared runtime state model used by interactive and headless paths.

## Architecture Layers

### 1. Entry and Mode Dispatch

Primary files:

- `entrypoints/cli.tsx`
- `main.tsx`
- `entrypoints/mcp.ts`

Responsibilities:

- fast-path handling before loading the full application,
- top-level CLI argument parsing,
- dispatch into interactive, headless, MCP, SSH, remote-control, server, and direct-connect modes,
- minimizing startup cost through dynamic imports and feature-gated loading.

Architecturally, `entrypoints/cli.tsx` is intentionally thin. It handles very early routing and defers almost all heavyweight work to `main.tsx`. That makes `main.tsx` the real runtime composition root.

### 2. Bootstrap and Environment Setup

Primary files:

- `setup.ts`
- `bootstrap/`
- `utils/config*`
- `utils/auth*`
- `utils/sessionStorage*`

Responsibilities:

- validating runtime prerequisites such as Node.js version,
- establishing cwd and session identity,
- initializing messaging sockets, hook snapshots, and worktree/tmux behavior,
- loading config, auth, policy, and startup-related context,
- preparing the process environment before any conversation work starts.

This layer is important because many later modules assume cwd, permissions, settings, and session identity are already resolved. `setup.ts` is effectively the environment boundary between raw process startup and a usable Claude runtime.

### 3. State and UI Runtime

Primary files:

- `state/AppStateStore.ts`
- `state/store.ts`
- `replLauncher.tsx`
- `components/`
- `screens/`

Responsibilities:

- defining the full application state shape,
- holding UI state, tasks, MCP clients, plugins, notifications, permissions, and session metadata,
- providing a minimal store abstraction with `getState`, `setState`, and `subscribe`,
- rendering the interactive terminal UI via Ink/React.

One important design choice is that the store is intentionally simple. Instead of bringing in a large state framework, the project uses a small custom store and a large typed `AppState`. That keeps the state model centralized and lets both interactive and headless modes share similar state structures.

### 4. Conversation Engine

Primary files:

- `QueryEngine.ts`
- `query.ts`
- `query/`
- `services/api/`
- `services/tools/`

Responsibilities:

- owning the lifecycle of a conversation,
- maintaining mutable message history,
- normalizing user input and system context,
- calling the model API,
- streaming assistant output,
- invoking tools,
- handling retries, compaction, budget checks, and stop conditions.

`QueryEngine` is the high-level coordinator for a conversation. `query.ts` contains the lower-level query loop and interacts with streaming, token budgets, tool orchestration, and compaction logic. The split is useful:

- `QueryEngine.ts` owns session-level state across turns.
- `query.ts` owns a single query execution loop.

### 5. Tool System and Permission Model

Primary files:

- `Tool.ts`
- `tools.ts`
- `tools/`
- `utils/permissions/`

Responsibilities:

- defining tool schemas, tool context, progress contracts, and validation interfaces,
- assembling the built-in tool pool,
- filtering tools by runtime flags and permission rules,
- merging built-in tools with MCP tools,
- providing the execution context used during tool calls.

This is one of the core architectural pillars of the project. The assistant runtime is not just a chat shell around a model; it is a tool-driven execution engine with explicit permission boundaries.

Key ideas in this layer:

- `Tool.ts` defines the contract.
- `tools.ts` is the registry and assembly layer.
- deny rules can remove tools before the model even sees them,
- special modes such as bare mode, REPL mode, coordinator mode, and worktree mode change tool visibility,
- built-in tools and MCP tools are combined into a single effective tool pool.

### 6. Extension Model: Commands, Skills, Plugins, MCP

Primary files:

- `commands.ts`
- `skills/`
- `plugins/`
- `entrypoints/mcp.ts`
- `services/mcp/`

Responsibilities:

- composing built-in commands with dynamically loaded commands,
- loading bundled skills, directory skills, plugin skills, and plugin commands,
- discovering MCP-provided tools, commands, and resources,
- exposing the local runtime as an MCP server in MCP mode.

The extension architecture is layered rather than flat:

- built-in commands come from `COMMANDS()` in `commands.ts`,
- bundled skills are registered programmatically at startup,
- skill-directory commands are loaded from disk,
- plugin commands and plugin skills are loaded dynamically,
- MCP tools/commands/resources are connected at runtime and stored in `AppState.mcp`.

This gives the system multiple extension surfaces without collapsing everything into one plugin mechanism.

### 7. Remote and Distributed Execution

Primary files:

- `bridge/bridgeMain.ts`
- `server/createDirectConnectSession.ts`
- `server/directConnectManager.ts`
- remote and SSH-related paths in `main.tsx`

Responsibilities:

- connecting the local runtime to remote-control / bridge workflows,
- supporting direct-connect style session attachment,
- forwarding structured messages and permission requests over WebSocket,
- supporting remote execution models such as SSH and hosted session flows.

From the current snapshot we can safely observe:

- bridge mode manages remote session spawning and lifecycle orchestration,
- direct-connect mode creates a session over HTTP and then speaks a structured WebSocket protocol,
- permission requests are part of that protocol, not just local UI logic,
- remote execution is treated as a first-class runtime mode, not an afterthought.

Some server-side implementation modules referenced by `main.tsx` are not present here, so the server half of the protocol is only partially visible in this repository snapshot.

## Startup Architecture

```mermaid
flowchart TD
    A[User runs claude] --> B[entrypoints/cli.tsx]
    B --> C{Fast path?}
    C -->|version / special flags| D[Handle and exit]
    C -->|normal runtime| E[main.tsx]
    E --> F[Parse CLI flags and select mode]
    E --> G[Load config, auth, policy, MCP config]
    E --> H[setup.ts]
    H --> I[Initialize cwd, session, hooks, worktree, messaging]
    I --> J{Runtime mode}
    J -->|Interactive| K[createStore + launchRepl]
    J -->|Headless print| L[createStore + runHeadless]
    J -->|MCP server| M[entrypoints/mcp.ts]
    J -->|Remote / SSH / Direct Connect / Bridge| N[Remote session flow]
```

## Request Lifecycle

```mermaid
flowchart TD
    A[User prompt or SDK input] --> B[QueryEngine.submitMessage]
    B --> C[Build processUserInput context]
    C --> D[query.ts query loop]
    D --> E[Model API streaming]
    E --> F{Assistant emits tool use?}
    F -->|No| G[Append assistant messages]
    F -->|Yes| H[services/tools orchestrates tool execution]
    H --> I[Tool implementation from tools/ or MCP]
    I --> J[Permission checks and tool result]
    J --> D
    G --> K[Update message history, usage, budgets]
    K --> L{Interactive or headless consumer}
    L -->|Interactive| M[AppState + Ink UI]
    L -->|Headless| N[stdout / JSON / stream-json]
```

## Runtime Modes

### Interactive TUI

The interactive path builds an initial `AppState`, launches the Ink application, and runs a REPL-driven session. This is the richest mode and includes tasks, notifications, prompts, plugin state, MCP status, and agent-related UI surfaces.

### Headless / Print Mode

The headless path still uses the same core building blocks:

- a store,
- command resolution,
- tool resolution,
- MCP connection management,
- and the conversation engine.

The main difference is the output sink: instead of Ink UI, results are emitted through text, JSON, or streaming JSON.

### MCP Server Mode

`entrypoints/mcp.ts` exposes local tools through the Model Context Protocol. In this mode the application becomes an MCP server instead of an MCP client.

### Remote Modes

The codebase supports several remote-oriented execution surfaces:

- direct-connect session attachment,
- SSH-based remote execution,
- bridge / remote-control style session orchestration,
- assistant attachment to running bridge sessions.

These are architecturally important because they reuse the same conversation and tool abstractions while changing the transport and execution location.

## Architectural Characteristics

### 1. Multi-mode, single core

The same core runtime supports TUI, headless, MCP, and remote execution. The project does not implement a separate conversation engine for each mode.

### 2. Tool-first runtime

The architecture treats tool use, permission checks, and execution context as first-class concerns, not as thin add-ons around chat generation.

### 3. Dynamic composition

Commands, skills, plugins, MCP resources, and feature-gated tools are assembled dynamically at startup and during runtime.

### 4. Performance-aware startup

The codebase uses fast paths, lazy imports, and feature gates aggressively to reduce startup overhead.

### 5. Shared state contract

A single `AppState` model carries most runtime concerns. This simplifies cross-mode consistency at the cost of a very large state schema.

## Incomplete Areas In This Snapshot

The current repository snapshot appears incomplete in at least these areas:

- some server-side modules referenced by `main.tsx`,
- parts of the direct-connect/session-server implementation,
- standard build metadata such as `package.json` and TypeScript project config.

That does not prevent architectural analysis, but it does mean this repository should be treated as a source snapshot rather than a fully self-contained build target.

## Summary

`claude-code` is architected as a mode-dispatching CLI platform with a shared conversation core, an explicit tool and permission system, a unified state model, and multiple extension surfaces. The center of gravity is `main.tsx` for runtime assembly, `QueryEngine.ts` plus `query.ts` for conversation execution, and `Tool.ts` plus `tools.ts` for capability exposure.
