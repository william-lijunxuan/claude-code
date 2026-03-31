# claude-code

[中文说明](./README.zh-CN.md)

`claude-code` is a TypeScript CLI/TUI source repository built around the `claude` command.  
Based on the current codebase, the project covers interactive terminal sessions, non-interactive output, tool execution, MCP, plugins, skills, agents, remote connections, session server support, and background task workflows.

## Project Status

This repository is currently better suited for source reading and architecture study than for being run directly as a complete Node/Bun project.

- The repository root does not currently include typical project files such as `package.json`, `tsconfig.json`, or CI configuration.
- From the source, the main CLI entrypoint is `entrypoints/cli.tsx`, and top-level orchestration is centered in `main.tsx`.
- `setup.ts` explicitly requires Node.js 18 or higher.
- The code uses `bun:bundle`, which suggests the build or packaging flow depends on Bun-specific capabilities.

If you plan to continue developing this repository, you will likely need to add dependency manifests, TypeScript configuration, path alias configuration, build scripts, and test scripts.

## Core Capabilities

- Interactive terminal assistant: running `claude` starts a REPL/TUI session by default.
- Non-interactive execution: supports `-p/--print` with `text`, `json`, and `stream-json` output formats.
- Tool system: unified abstractions for tool schemas, permission context, execution flow, and UI rendering.
- MCP integration: can manage external MCP servers and can also expose its own tools as an MCP server.
- Plugins and skills: supports bundled skills, directory-loaded skills, plugin extensions, and marketplace flows.
- Agents and task system: includes agent definitions, background tasks, local/remote task execution, and task list support.
- Remote capabilities: includes `server`, `open`, `ssh`, and `remote-control` style entrypoints.
- Session management: includes resume, background sessions, worktree flows, logs, and state recovery.

## Repository Structure

- `entrypoints/`
  Startup entrypoints for CLI, MCP, and related runtimes.
- `main.tsx`
  Top-level command registration, argument parsing, startup flow, and mode dispatch.
- `QueryEngine.ts`
  Conversation lifecycle core, handling message flow, tool execution, budgeting, and session state.
- `Tool.ts`
  Tool abstraction layer defining schemas, context, permissions, and execution interfaces.
- `commands.ts`
  Aggregates built-in commands and loads skill/plugin commands dynamically.
- `tools/`
  Tool implementations such as search, planning, tasks, LSP, and web search.
- `tasks/`
  Background task, local agent, and remote agent logic.
- `skills/`
  Registration, extraction, and loading for bundled and dynamic skills.
- `plugins/`
  Plugin system and built-in plugin support.
- `server/`
  Direct connect and session-server related logic.
- `bridge/`
  Remote-control / bridge mode implementation.
- `components/`
  Ink/React terminal UI components.
- `utils/`
  Shared infrastructure for config, auth, logging, permissions, shell, git, sessions, telemetry, and more.

## Suggested Reading Order

1. `entrypoints/cli.tsx`
   Start here to see CLI bootstrapping and fast-path dispatch.
2. `main.tsx`
   Then review the top-level options, subcommands, and startup flow.
3. `QueryEngine.ts`
   This is the core conversation execution path.
4. `Tool.ts`
   Read this to understand the tool model and execution contract.
5. `commands.ts`
   This shows how built-in commands, skills, and plugins are composed.
6. `tools/`, `skills/`, `server/`
   After that, drill down by functional area.

## Typical CLI Shapes Visible in Source

These command forms can be confirmed directly from `main.tsx`:

```bash
claude
claude -p "summarize this repository"
claude mcp list
claude auth status --text
claude plugin list
claude agents
claude doctor
claude update
claude server
claude ssh user@host
claude open cc://...
```

Notes:

- `claude` starts an interactive session by default.
- `claude -p` is intended for scripted or piped usage.
- `mcp`, `plugin`, `auth`, `agents`, `doctor`, and `update` are all first-class CLI subcommands.

## Good Use Cases For This Repository

- Study the overall Claude Code CLI/TUI architecture.
- Analyze the agentic loop, tool system, and permission model.
- Explore implementations for MCP, plugins, skills, remote execution, and background tasks.
- Extend or trim the codebase further after restoring build configuration.

## License

Apache License 2.0. See `LICENSE` for details.
