# claude-code

[English](./README.md)

`claude-code` 是一个围绕 `claude` 命令构建的 TypeScript CLI/TUI 源码仓库。  
从当前代码可以看出，这个项目覆盖了交互式终端会话、非交互输出、工具调用、MCP、插件、skills、agents、远程连接、会话服务端和后台任务等能力。

## 项目状态

当前仓库更适合用来阅读源码和理解架构，而不是作为一个开箱即用的 Node/Bun 项目直接运行。

- 根目录当前未包含常见的工程文件，例如 `package.json`、`tsconfig.json`、CI 配置等。
- 从源码可确认主 CLI 入口是 `entrypoints/cli.tsx`，主程序调度集中在 `main.tsx`。
- `setup.ts` 中明确要求 Node.js 版本不低于 18。
- 代码中使用了 `bun:bundle`，说明构建或打包流程依赖 Bun 相关能力。

如果你准备继续完善这个仓库，通常还需要补齐依赖清单、TypeScript 配置、路径别名配置、构建脚本和测试脚本。

## 核心能力

- 交互式终端助手：默认启动 `claude` 进入 REPL/TUI 会话。
- 非交互执行：支持 `-p/--print`，并提供 `text`、`json`、`stream-json` 输出格式。
- 工具系统：统一定义工具输入输出、权限上下文、调用链路和 UI 渲染能力。
- MCP 集成：支持管理外部 MCP Server，也能以 MCP Server 形式暴露自身工具。
- 插件与 skills：支持内建 skills、目录扫描加载、插件扩展和 marketplace。
- Agents 与任务系统：支持 agent 定义、后台任务、本地/远程任务以及任务列表。
- 远程能力：支持 `server`、`open`、`ssh`、`remote-control` 等连接模式。
- 会话管理：支持 resume、background session、worktree、日志和状态恢复等能力。

## 代码结构

- `entrypoints/`
  CLI 与 MCP 等启动入口。
- `main.tsx`
  主命令注册、参数解析、启动流程和运行模式分发。
- `QueryEngine.ts`
  对话生命周期核心，负责消息流、工具调用、预算与会话状态推进。
- `Tool.ts`
  工具抽象层，定义工具 schema、上下文、权限和执行接口。
- `commands.ts`
  内建命令聚合，以及 skills、插件命令的动态装载入口。
- `tools/`
  各类工具实现，例如搜索、计划、任务、LSP、WebSearch 等。
- `tasks/`
  后台任务、本地 agent、远程 agent 相关逻辑。
- `skills/`
  内建与动态 skills 的注册、抽取与装载。
- `plugins/`
  插件系统和内建插件能力。
- `server/`
  direct connect 与会话服务端相关逻辑。
- `bridge/`
  remote-control / bridge 模式相关逻辑。
- `components/`
  Ink/React 终端 UI 组件。
- `utils/`
  配置、鉴权、日志、权限、shell、git、session、telemetry 等基础设施。

## 推荐阅读顺序

1. `entrypoints/cli.tsx`
   先看 CLI 是如何做启动分流和 fast-path 的。
2. `main.tsx`
   再看所有顶层参数、子命令和主启动流程。
3. `QueryEngine.ts`
   理解一次会话请求是如何被组织和执行的。
4. `Tool.ts`
   理解工具体系的核心抽象。
5. `commands.ts`
   理解内建命令、skills、插件命令是如何拼装到同一入口上的。
6. `tools/`、`skills/`、`server/`
   最后按功能域继续深入。

## 从源码可见的典型 CLI 形态

下面这些命令形态可以直接从 `main.tsx` 中确认：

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

说明：

- `claude` 默认进入交互式会话。
- `claude -p` 偏向脚本/管道场景。
- `mcp`、`plugin`、`auth`、`agents`、`doctor`、`update` 等都属于一等 CLI 子命令。

## 适合这个仓库的使用方式

- 阅读 Claude Code CLI/TUI 的整体架构。
- 分析 agentic loop、工具系统和权限模型。
- 研究 MCP、插件、skills、远程连接和后台任务的实现方式。
- 在补齐构建配置后，继续做二次开发或裁剪。

## License

Apache License 2.0. See `LICENSE` for details.
