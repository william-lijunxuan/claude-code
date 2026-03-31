# 系统架构

[English](./README.md)

本文档基于当前 `claude-code` 源码快照，对这个项目的系统架构做整体介绍。

## 说明范围

这个仓库当前可以明确看到的部分包括：客户端运行时、CLI/TUI 编排、工具系统、MCP 集成入口、状态模型、插件与 skills 加载机制，以及 direct-connect 客户端相关实现。

同时，`main.tsx` 里引用的一些模块并不完整地出现在当前快照里，尤其是部分 session server / direct-connect server 相关实现。因此，本文档会区分三类内容：

- 当前源码中可以直接确认的部分，
- 根据调用关系和类型契约可以安全推断的部分，
- 以及当前快照缺失、不宜过度展开的部分。

## 高层概览

从整体上看，这个项目是一个围绕 `claude` 命令构建的多运行模式平台：

- `entrypoints/cli.tsx` 是轻量入口。
- `main.tsx` 是运行时编排中心，负责参数解析、模式分发、上下文初始化，以及启动 TUI、headless、MCP server 或远程相关流程。
- `QueryEngine.ts` 与 `query.ts` 共同承担会话循环、消息状态、工具调用、预算控制和流式输出。
- `Tool.ts` 与 `tools.ts` 定义工具契约并组装内建工具池。
- `commands.ts`、`skills/`、`plugins/` 以及 MCP 集成提供扩展能力。
- `state/AppStateStore.ts` 定义了交互模式和 headless 模式共用的运行时状态模型。

## 架构分层

### 1. 入口层与模式分发

核心文件：

- `entrypoints/cli.tsx`
- `main.tsx`
- `entrypoints/mcp.ts`

职责：

- 在完整应用加载前处理 fast-path，
- 做顶层 CLI 参数解析，
- 分发到 interactive、headless、MCP、SSH、remote-control、server、direct-connect 等不同运行模式，
- 通过动态导入和 feature gate 控制启动成本。

从架构上看，`entrypoints/cli.tsx` 很薄，只负责非常早期的分流；真正的运行时装配中心是 `main.tsx`。

### 2. 启动与环境准备层

核心文件：

- `setup.ts`
- `bootstrap/`
- `utils/config*`
- `utils/auth*`
- `utils/sessionStorage*`

职责：

- 校验运行时前提，例如 Node.js 版本，
- 建立 cwd 与 session 身份，
- 初始化消息 socket、hooks 快照、worktree 和 tmux 行为，
- 加载配置、鉴权、策略与启动上下文，
- 在真正进入会话前把进程环境准备好。

这一层非常关键，因为后续很多模块都默认 cwd、权限、settings、session id 已经被确定。可以把 `setup.ts` 看成“原始进程启动”和“可用 Claude 运行时”之间的边界层。

### 3. 状态与 UI 运行时层

核心文件：

- `state/AppStateStore.ts`
- `state/store.ts`
- `replLauncher.tsx`
- `components/`
- `screens/`

职责：

- 定义完整的应用状态结构，
- 保存 UI 状态、任务、MCP 客户端、插件、通知、权限和会话元数据，
- 提供一个最小但统一的 store 抽象：`getState`、`setState`、`subscribe`，
- 通过 Ink/React 渲染交互式终端界面。

这里一个很重要的架构选择是：项目没有引入复杂的状态管理框架，而是使用一个很小的自定义 store，加上一个很大的强类型 `AppState`。这让状态模型保持集中，也让 interactive 和 headless 两条路径能共享同一套核心状态结构。

### 4. 会话引擎层

核心文件：

- `QueryEngine.ts`
- `query.ts`
- `query/`
- `services/api/`
- `services/tools/`

职责：

- 持有会话生命周期，
- 维护可变消息历史，
- 归一化用户输入和系统上下文，
- 调用模型 API，
- 处理流式输出，
- 调用工具，
- 处理重试、压缩、预算控制和终止条件。

`QueryEngine` 更偏“一个会话实例的高层协调器”，而 `query.ts` 更偏“单次查询循环的底层执行器”。两者分工比较明确：

- `QueryEngine.ts` 负责跨 turn 的会话级状态，
- `query.ts` 负责一次 query 的执行循环。

### 5. 工具系统与权限模型层

核心文件：

- `Tool.ts`
- `tools.ts`
- `tools/`
- `utils/permissions/`

职责：

- 定义工具 schema、工具上下文、进度协议和校验接口，
- 组装内建工具池，
- 根据运行时 flag 和权限规则过滤工具，
- 合并内建工具与 MCP 工具，
- 提供工具调用期间的执行上下文。

这是整个项目最核心的架构支柱之一。这个系统不是“模型外面包一层聊天壳”，而是一个明确以工具执行和权限边界为核心的 agent runtime。

这一层的关键点包括：

- `Tool.ts` 负责定义契约，
- `tools.ts` 负责注册和组装，
- deny rule 可以在模型看到工具之前就把工具移除，
- bare mode、REPL mode、coordinator mode、worktree mode 等特殊模式都会影响工具可见性，
- 内建工具和 MCP 工具最终会被合并成一个有效工具池。

### 6. 扩展层：Commands、Skills、Plugins、MCP

核心文件：

- `commands.ts`
- `skills/`
- `plugins/`
- `entrypoints/mcp.ts`
- `services/mcp/`

职责：

- 把内建命令和动态命令组装在一起，
- 加载 bundled skills、目录 skills、plugin skills、plugin commands，
- 发现 MCP 提供的 tools、commands 和 resources，
- 在 MCP 模式下把本地工具反向暴露成一个 MCP Server。

这个项目的扩展架构不是单一插件点，而是分层设计：

- built-in commands 来自 `commands.ts` 里的 `COMMANDS()`，
- bundled skills 在启动时通过代码注册，
- skill 目录命令从磁盘动态加载，
- plugin commands 和 plugin skills 动态装载，
- MCP tools / commands / resources 在运行时接入，并存入 `AppState.mcp`。

这意味着系统同时拥有多种扩展面，但又没有把所有东西都混成单一插件机制。

### 7. 远程与分布式执行层

核心文件：

- `bridge/bridgeMain.ts`
- `server/createDirectConnectSession.ts`
- `server/directConnectManager.ts`
- `main.tsx` 中与 remote / SSH 相关的路径

职责：

- 连接本地运行时与 remote-control / bridge 工作流，
- 支持 direct-connect 风格的会话接入，
- 通过 WebSocket 转发结构化消息和权限请求，
- 支持 SSH 和 hosted session 等远程执行模型。

从当前快照中可以安全确认的是：

- bridge 模式负责远程 session 的生成和生命周期编排，
- direct-connect 模式会先通过 HTTP 创建 session，再通过结构化 WebSocket 协议通信，
- 权限请求本身就是远程协议的一部分，而不只是本地 UI 逻辑，
- 远程执行在这个项目中是“一等运行模式”，不是后补特性。

不过，`main.tsx` 引用的一些服务端实现模块并不在当前快照里，所以协议的 server 侧只能看到局部。

## 启动架构图

```mermaid
flowchart TD
    A[用户执行 claude] --> B[entrypoints/cli.tsx]
    B --> C{是否命中 fast path}
    C -->|版本或特殊标志| D[直接处理并退出]
    C -->|正常运行时| E[main.tsx]
    E --> F[解析 CLI 参数并选择模式]
    E --> G[加载 config auth policy MCP config]
    E --> H[setup.ts]
    H --> I[初始化 cwd session hooks worktree messaging]
    I --> J{运行模式}
    J -->|Interactive| K[createStore + launchRepl]
    J -->|Headless print| L[createStore + runHeadless]
    J -->|MCP server| M[entrypoints/mcp.ts]
    J -->|Remote / SSH / Direct Connect / Bridge| N[远程会话流程]
```

## 一次请求的数据流

```mermaid
flowchart TD
    A[用户输入或 SDK 输入] --> B[QueryEngine.submitMessage]
    B --> C[构建 processUserInput 上下文]
    C --> D[进入 query.ts 查询循环]
    D --> E[模型 API 流式返回]
    E --> F{assistant 是否发起 tool use}
    F -->|否| G[追加 assistant 消息]
    F -->|是| H[services/tools 编排工具执行]
    H --> I[调用 tools/ 或 MCP 提供的工具]
    I --> J[权限检查并返回工具结果]
    J --> D
    G --> K[更新消息历史 用量 预算]
    K --> L{消费方}
    L -->|Interactive| M[AppState + Ink UI]
    L -->|Headless| N[stdout / JSON / stream-json]
```

## 运行模式说明

### Interactive TUI

交互模式会构造初始 `AppState`，启动 Ink 应用，并运行一个 REPL 驱动的会话。这个模式能力最完整，包含任务、通知、权限提示、插件状态、MCP 状态以及 agent 相关 UI。

### Headless / Print Mode

headless 路径虽然没有 TUI，但仍然复用同样的核心构件：

- store，
- command 解析，
- tool 解析，
- MCP 连接管理，
- 会话引擎。

两者最大的差异在输出层：interactive 输出到 Ink UI，headless 输出到 text、JSON 或 stream-json。

### MCP Server Mode

`entrypoints/mcp.ts` 会把本地工具暴露为 MCP 协议能力。在这个模式下，应用不是 MCP client，而是 MCP server。

### Remote Modes

当前代码中可以看到几类远程执行面：

- direct-connect 会话接入，
- 基于 SSH 的远程执行，
- bridge / remote-control 风格的会话编排，
- 对运行中 bridge session 的 assistant attach。

这些能力的重要性在于：它们并没有重新实现一套独立会话内核，而是在改变传输层和执行位置的同时，继续复用同一套会话与工具抽象。

## 架构特点

### 1. 多模式，共用一套内核

TUI、headless、MCP 和远程执行模式共用同一套核心运行时，而不是每种模式维护一套独立会话引擎。

### 2. 工具优先的运行时设计

工具调用、权限控制和执行上下文在架构里是第一等公民，而不是聊天能力外面附带的一层能力。

### 3. 动态装配

commands、skills、plugins、MCP resources 以及 feature-gated tools 都是在启动期或运行时动态组装的。

### 4. 明显的启动性能优化意识

代码里大量使用了 fast path、lazy import 和 feature gate，用来压缩启动开销。

### 5. 共享状态契约

绝大多数运行时关注点都汇总进同一个 `AppState`。好处是跨模式一致性更强，代价是状态结构非常大。

## 当前快照里不完整的部分

当前仓库快照至少在下面这些方面看起来是不完整的：

- `main.tsx` 引用的一些服务端模块，
- direct-connect / session-server 的部分服务端实现，
- 常规构建元数据，例如 `package.json` 和 TypeScript 项目配置。

这并不妨碍做架构分析，但意味着这个仓库更适合被当成源码快照，而不是一个可直接完整构建的独立项目。

## 总结

`claude-code` 的架构可以概括为：一个以 CLI 为入口、按模式分发的运行时平台；它内部有共享的会话核心、明确的工具与权限系统、统一的状态模型，以及多种扩展面。真正的重心分别落在：

- `main.tsx` 的运行时装配，
- `QueryEngine.ts` 与 `query.ts` 的会话执行，
- `Tool.ts` 与 `tools.ts` 的能力暴露与调用边界。
