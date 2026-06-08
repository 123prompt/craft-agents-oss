# Craft Agents Code Wiki

> 这是一个 AI Agent 桌面应用项目，基于 Claude Agent SDK 和 Pi SDK 构建。

## 目录

- [项目概述](#项目概述)
- [架构总览](#架构总览)
- [核心包详解](#核心包详解)
- [Electron 应用架构](#electron-应用架构)
- [Agent 系统](#agent-系统)
- [通信协议](#通信协议)
- [状态管理](#状态管理)
- [配置与存储](#配置与存储)
- [开发指南](#开发指南)

---

## 项目概述

### 项目信息

| 项目 | 值 |
|------|-----|
| **名称** | Craft Agents |
| **版本** | 0.8.0 |
| **描述** | Claude Code-like agent for Craft documents |
| **许可证** | Apache 2.0 |
| **运行时** | Bun |
| **桌面框架** | Electron |

### 技术栈

| 层级 | 技术 |
|------|------|
| **Runtime** | Bun |
| **AI SDK** | @anthropic-ai/claude-agent-sdk, @mariozechner/pi-coding-agent |
| **Desktop** | Electron + React |
| **UI** | shadcn/ui + Tailwind CSS v4 |
| **状态管理** | Jotai |
| **构建** | esbuild (main) + Vite (renderer) |
| **凭证存储** | AES-256-GCM 加密 |

---

## 架构总览

### Monorepo 结构

```
craft-agent/
├── apps/                        # 应用层
│   ├── cli/                     # 命令行客户端
│   ├── electron/                # Electron 桌面应用 (主应用)
│   └── viewer/                  # Web 会话查看器
│
└── packages/                    # 包层
    ├── core/                    # 核心类型定义
    ├── shared/                  # 共享业务逻辑 (前后端共用)
    ├── server/                  # 服务器入口
    ├── server-core/             # 服务器核心逻辑
    ├── session-tools-core/      # 会话工具处理
    ├── session-mcp-server/      # MCP 服务器
    ├── pi-agent-server/         # Pi Agent 服务器
    └── ui/                      # UI 组件库
```

### 前后端分离

| 层级 | 目录 | 技术 |
|------|------|------|
| **前端 UI** | `apps/electron/src/renderer/` | React + shadcn/ui + Tailwind |
| **后端服务** | `packages/server-core/` | TypeScript + Bun |
| **共享逻辑** | `packages/shared/` | 前后端共用 |
| **通信层** | IPC + WebSocket | Electron 主/渲染进程 + 远程连接 |

### 关键设计原则

1. **Agent Native** - 以 AI Agent 为核心的软件设计理念
2. **Backend Abstraction** - 支持 Claude 和 Pi 两种 Agent 后端
3. **Source System** - 统一管理 MCP、REST API、本地文件系统
4. **权限分层** - 三层权限模式 (Explore/Ask to Edit/Auto)
5. **自动化系统** - 事件驱动 + cron 定时任务

---

## 核心包详解

### packages/core

核心类型定义包，包含基础类型和工具函数。

```
packages/core/
└── src/
    ├── types/           # 类型定义
    │   ├── index.ts
    │   ├── message.ts
    │   ├── session.ts
    │   ├── server.ts
    │   ├── workspace.ts
    │   └── message-mapper.ts
    └── utils/           # 工具函数
        ├── index.ts
        ├── debug.ts
        └── paths.ts
```

### packages/shared

最重要的业务逻辑包，包含 Agent、认证、配置、凭证、MCP、会话等核心功能。

```
packages/shared/src/
├── agent/                    # Agent 实现
│   ├── index.ts             # 导出入口
│   ├── base-agent.ts        # 基础 Agent 类
│   ├── claude-agent.ts     # Claude Agent 实现
│   ├── pi-agent.ts         # Pi Agent 实现
│   ├── mode-manager.ts     # 权限模式管理
│   ├── thinking-levels.ts   # 思考级别配置
│   ├── tool-matching.ts     # 工具匹配
│   ├── backend/            # 后端抽象层
│   │   ├── index.ts
│   │   ├── factory.ts      # Agent 工厂
│   │   ├── claude/         # Claude 后端
│   │   └── pi/             # Pi 后端
│   └── core/               # 核心逻辑
│       ├── index.ts
│       ├── permission-manager.ts
│       ├── session-lifecycle.ts
│       └── source-manager.ts
│
├── auth/                    # 认证系统
│   ├── index.ts
│   ├── oauth.ts            # OAuth 流程
│   ├── pkce.ts             # PKCE 验证
│   ├── google-oauth.ts
│   ├── slack-oauth.ts
│   ├── microsoft-oauth.ts
│   └── claude-oauth.ts
│
├── config/                  # 配置管理
│   ├── index.ts
│   ├── storage.ts          # 配置存储
│   ├── models.ts           # 模型定义
│   ├── llm-connections.ts  # LLM 连接
│   ├── preferences.ts       # 用户偏好
│   └── theme.ts            # 主题配置
│
├── credentials/             # 凭证管理
│   ├── index.ts
│   ├── manager.ts          # AES-256-GCM 加密存储
│   └── types.ts
│
├── mcp/                     # MCP 协议
│   ├── index.ts
│   ├── client.ts           # MCP 客户端
│   ├── mcp-pool.ts        # MCP 连接池
│   └── pool-server.ts     # 池服务器
│
├── protocol/                # 通信协议
│   ├── index.ts
│   ├── channels.ts         # RPC 通道定义
│   ├── dto.ts             # 数据传输对象
│   ├── events.ts          # 事件定义
│   └── routing.ts         # 路由逻辑
│
├── sessions/                # 会话管理
│   ├── index.ts
│   ├── types.ts           # 会话类型
│   ├── storage.ts         # 会话持久化
│   ├── jsonl.ts          # JSONL 格式处理
│   └── persistence-queue.ts
│
├── sources/                 # 外部源管理
│   ├── index.ts
│   ├── types.ts           # Source 类型
│   ├── builtin-sources.ts # 内置源
│   ├── api-tools.ts       # API 工具
│   └── credential-manager.ts
│
├── automations/             # 自动化系统
│   ├── index.ts
│   ├── automation-system.ts
│   ├── conditions.ts      # 条件匹配
│   ├── event-bus.ts       # 事件总线
│   └── cron-matcher.ts    # Cron 调度
│
├── workspaces/              # 工作区管理
│   ├── index.ts
│   ├── storage.ts
│   └── types.ts
│
├── skills/                  # 技能系统
│   ├── index.ts
│   ├── storage.ts
│   └── types.ts
│
├── labels/                  # 标签系统
│   ├── index.ts
│   ├── crud.ts
│   ├── storage.ts
│   └── types.ts
│
├── statuses/                # 状态系统
│   ├── index.ts
│   ├── crud.ts
│   └── types.ts
│
└── utils/                   # 工具函数
    ├── index.ts
    ├── debug.ts
    ├── files.ts
    └── paths.ts
```

### packages/server-core

服务器核心逻辑包，处理 RPC 请求和会话管理。

```
packages/server-core/src/
├── index.ts                 # 导出入口
├── bootstrap/              # 启动逻辑
│   ├── index.ts
│   └── headless-start.ts
├── handlers/               # RPC 处理器
│   ├── index.ts
│   ├── rpc/                # RPC 处理器
│   │   ├── index.ts
│   │   ├── sessions.ts
│   │   ├── sources.ts
│   │   ├── skills.ts
│   │   ├── llm-connections.ts
│   │   ├── oauth.ts
│   │   ├── workspace.ts
│   │   └── system.ts
│   └── session-manager-interface.ts
├── sessions/               # 会话管理
│   ├── SessionManager.ts
│   └── index.ts
├── transport/              # 传输层
│   ├── index.ts
│   ├── server.ts          # WebSocket 服务器
│   ├── codec.ts           # 编解码
│   ├── push.ts            # 推送机制
│   └── capabilities.ts
├── model-fetchers/        # 模型获取
│   ├── index.ts
│   ├── anthropic.ts
│   ├── bedrock-vertex.ts
│   ├── pi.ts
│   └── registry.ts
├── runtime/               # 运行时抽象
│   ├── index.ts
│   └── platform.ts
└── services/              # 服务
    ├── git-bash.ts
    ├── image-utils.ts
    └── privileged-execution-broker.ts
```

---

## Electron 应用架构

### 主进程 (Main Process)

**入口**: [apps/electron/src/main/index.ts](file:///workspace/apps/electron/src/main/index.ts)

主进程负责:
- 窗口管理
- 系统级 IPC 处理
- 文件系统访问
- 原生对话框
- 自动更新
- 菜单管理

### 渲染进程 (Renderer Process)

**入口**: [apps/electron/src/renderer/App.tsx](file:///workspace/apps/electron/src/renderer/App.tsx)

渲染进程负责:
- UI 渲染
- 用户交互
- 状态管理
- 与主进程通信

### Preload 脚本

**入口**: [apps/electron/src/preload/bootstrap.ts](file:///workspace/apps/electron/src/preload/bootstrap.ts)

提供安全的 IPC 桥接，将主进程 API 暴露给渲染进程。

### 目录结构

```
apps/electron/src/
├── main/                    # 主进程
│   ├── index.ts            # 入口
│   ├── handlers/          # IPC 处理器
│   │   ├── browser.ts
│   │   ├── settings.ts
│   │   ├── system.ts
│   │   └── workspace.ts
│   ├── browser-cdp.ts     # Chrome DevTools 协议
│   ├── browser-pane-manager.ts
│   ├── window-manager.ts
│   └── menu.ts
│
├── preload/                 # 预加载脚本
│   ├── bootstrap.ts       # 上下文桥接
│   └── browser-toolbar.ts
│
└── renderer/               # 渲染进程
    ├── App.tsx            # 应用入口
    ├── components/        # React 组件
    │   ├── app-shell/    # 主布局
    │   ├── ui/          # 基础 UI 组件
    │   ├── onboarding/  # 引导流程
    │   └── ...
    ├── hooks/            # React Hooks
    ├── atoms/           # Jotai 状态原子
    ├── context/         # React Context
    └── pages/           # 页面组件
```

### 核心 UI 组件

| 组件 | 路径 | 说明 |
|------|------|------|
| **AppShell** | [components/app-shell/AppShell.tsx](file:///workspace/apps/electron/src/renderer/components/app-shell/AppShell.tsx) | 主布局容器 |
| **LeftSidebar** | [components/app-shell/LeftSidebar.tsx](file:///workspace/apps/electron/src/renderer/components/app-shell/LeftSidebar.tsx) | 左侧边栏 |
| **ChatDisplay** | [components/app-shell/ChatDisplay.tsx](file:///workspace/apps/electron/src/renderer/components/app-shell/ChatDisplay.tsx) | 聊天显示 |
| **SessionList** | [components/app-shell/SessionList.tsx](file:///workspace/apps/electron/src/renderer/components/app-shell/SessionList.tsx) | 会话列表 |

---

## Agent 系统

### Agent 架构

```
                    ┌─────────────────────────────────┐
                    │         Agent Factory            │
                    │        (createAgent)             │
                    └───────────────┬───────────────────┘
                                    │
              ┌─────────────────────┼─────────────────────┐
              │                     │                     │
              ▼                     ▼                     ▼
    ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
    │  Claude Backend │   │    Pi Backend   │   │  (Future...)    │
    │   (Anthropic)   │   │  (Pi Coding)    │   │                 │
    └────────┬────────┘   └────────┬────────┘   └─────────────────┘
             │                     │
             └──────────┬──────────┘
                        │
                        ▼
              ┌─────────────────┐
              │   BaseAgent     │
              │  (Shared Logic) │
              └────────┬────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
  ┌───────────┐ ┌───────────┐ ┌───────────┐
  │  Tools    │ │ Permissions│ │  Session  │
  │  Manager  │ │  Manager   │ │  Manager  │
  └───────────┘ └───────────┘ └───────────┘
```

### 核心类

#### BaseAgent

基础 Agent 类，所有 Agent 后端的父类。

```typescript
// packages/shared/src/agent/base-agent.ts
export abstract class BaseAgent {
  // 核心方法
  abstract sendMessage(): Promise<void>;
  abstract cancel(): void;

  // 工具管理
  protected tools: AgentTool[];
  protected registerTool(tool: AgentTool): void;
}
```

#### ClaudeAgent

基于 Anthropic Claude Agent SDK 的实现。

```typescript
// packages/shared/src/agent/claude-agent.ts
export class ClaudeAgent extends BaseAgent {
  // Claude SDK 特定实现
}
```

#### PiAgent

基于 Pi Coding Agent SDK 的实现。

```typescript
// packages/shared/src/agent/pi-agent.ts
export class PiAgent extends BaseAgent {
  // Pi SDK 特定实现
}
```

### 权限模式 (Permission Mode)

三种权限级别:

| 模式 | 标识 | 行为 |
|------|------|------|
| **Explore** | `safe` | 只读，阻止所有写入操作 |
| **Ask to Edit** | `ask` | 写入操作需要用户确认 (默认) |
| **Auto** | `allow-all` | 自动批准所有操作 |

```typescript
// packages/shared/src/agent/mode-manager.ts
export type PermissionMode = 'safe' | 'ask' | 'allow-all';

export const PERMISSION_MODE_ORDER = ['safe', 'ask', 'allow-all'] as const;
```

### 思考级别 (Thinking Level)

| 级别 | 说明 |
|------|------|
| **off** | 禁用扩展思考 |
| **think** | 标准思考模式 |
| **max** | 最大思考深度 |

```typescript
// packages/shared/src/agent/thinking-levels.ts
export type ThinkingLevel = 'off' | 'think' | 'max';

export const DEFAULT_THINKING_LEVEL: ThinkingLevel = 'think';
```

---

## 通信协议

### RPC 通道定义

所有 IPC/RPC 通道在 [packages/shared/src/protocol/channels.ts](file:///workspace/packages/shared/src/protocol/channels.ts) 中定义。

#### 主要命名空间

| 命名空间 | 说明 |
|---------|------|
| `sessions` | 会话管理 (CRUD, 消息发送) |
| `workspaces` | 工作区管理 |
| `llmConnections` | LLM 连接配置 |
| `sources` | 外部源管理 |
| `skills` | 技能管理 |
| `labels` | 标签管理 |
| `statuses` | 状态管理 |
| `theme` | 主题配置 |
| `browserPane` | 浏览器面板控制 |

#### 示例通道

```typescript
// sessions
'sessions:create'      // 创建会话
'sessions:get'         // 获取会话
'sessions:sendMessage' // 发送消息
'sessions:cancel'      // 取消操作

// sources
'sources:create'       // 创建源
'sources:delete'      // 删除源
'sources:startOAuth'   // OAuth 认证

// theme
'theme:getApp'        // 获取应用主题
'theme:setColorTheme' // 设置颜色主题
```

### 事件系统

```typescript
// 客户端订阅服务端事件
window.electronAPI.onSessionEvent((event: SessionEvent) => {
  switch (event.type) {
    case 'session_created':
    case 'session_deleted':
    case 'complete':
    case 'error':
    case 'interrupted':
      // 处理事件
  }
});
```

---

## 状态管理

### Jotai Atoms

使用 Jotai 进行前端状态管理，定义在 `apps/electron/src/renderer/atoms/` 目录。

#### 核心 Atoms

```typescript
// sessions.ts
export const sessionIdsAtom          // 会话 ID 列表
export const sessionMetaMapAtom      // 会话元数据 Map
export const sessionAtomFamily(id)   // 单个会话数据
export const loadedSessionsAtom      // 已加载会话集合

// sources.ts
export const sourcesAtom             // 源列表

// skills.ts
export const skillsAtom             // 技能列表

// panel-stack.ts
export const panelStackAtom          // 面板堆栈
export const focusedPanelIdAtom      // 焦点面板 ID
```

#### 状态流

```
User Action
    │
    ▼
React Component (useSetAtom)
    │
    ▼
Jotai Atom (Source of Truth)
    │
    ├──▶ UI Re-render
    │
    └──▶ IPC to Main Process
              │
              ▼
         Server Core
              │
              ▼
         Backend (Claude/Pi SDK)
```

---

## 配置与存储

### 配置目录结构

```
~/.craft-agent/
├── config.json              # 主配置 (工作区, LLM 连接)
├── credentials.enc          # 加密凭证 (AES-256-GCM)
├── preferences.json         # 用户偏好
├── theme.json               # 应用级主题
├── permissions/            # 权限配置
│   └── default.json
└── workspaces/
    └── {workspace-id}/
        ├── config.json      # 工作区配置
        ├── theme.json       # 工作区主题
        ├── automations.json # 自动化规则
        ├── sessions/       # 会话数据 (JSONL)
        ├── sources/        # 源配置
        ├── skills/        # 技能文件
        └── statuses/      # 状态配置
```

### 会话存储格式

会话使用 JSONL 格式存储:

```
Line 1: SessionHeader (元数据)
Line 2+: StoredMessage (消息)
```

```typescript
// packages/shared/src/sessions/types.ts
export interface SessionHeader {
  id: string;
  sdkSessionId?: string;
  workspaceRootPath: string;
  name?: string;
  createdAt: number;
  lastUsedAt: number;
  messageCount: number;
  tokenUsage: SessionTokenUsage;
  // ...
}

export interface StoredMessage {
  id: string;
  role: 'user' | 'assistant' | 'plan' | 'tool' | 'error';
  content: string;
  timestamp: number;
  // ...
}
```

---

## 开发指南

### 开发环境搭建

```bash
# 克隆仓库
git clone https://github.com/lukilabs/craft-agents-oss.git
cd craft-agents-oss

# 安装依赖
bun install

# 启动 Electron 开发服务器
bun run electron:dev

# 类型检查
bun run typecheck:all

# 运行测试
bun run test
```

### 项目命令

| 命令 | 说明 |
|------|------|
| `bun run electron:dev` | 启动开发服务器 |
| `bun run electron:start` | 构建并启动 |
| `bun run server:dev` | 启动服务器开发模式 |
| `bun run typecheck:all` | 运行所有类型检查 |
| `bun run test` | 运行测试 |
| `bun run lint` | 运行 ESLint |

### 添加新功能

1. **UI 修改**: 修改 `apps/electron/src/renderer/components/`
2. **业务逻辑**: 修改 `packages/shared/src/`
3. **后端处理**: 修改 `packages/server-core/src/handlers/`
4. **IPC 通道**: 在 `packages/shared/src/protocol/channels.ts` 添加新通道

### 关键文件速查

| 功能 | 文件路径 |
|------|----------|
| 主进程入口 | [apps/electron/src/main/index.ts](file:///workspace/apps/electron/src/main/index.ts) |
| 渲染进程入口 | [apps/electron/src/renderer/App.tsx](file:///workspace/apps/electron/src/renderer/App.tsx) |
| 主布局组件 | [apps/electron/src/renderer/components/app-shell/AppShell.tsx](file:///workspace/apps/electron/src/renderer/components/app-shell/AppShell.tsx) |
| RPC 通道定义 | [packages/shared/src/protocol/channels.ts](file:///workspace/packages/shared/src/protocol/channels.ts) |
| Agent 工厂 | [packages/shared/src/agent/backend/factory.ts](file:///workspace/packages/shared/src/agent/backend/factory.ts) |
| 会话管理 | [packages/server-core/src/sessions/SessionManager.ts](file:///workspace/packages/server-core/src/sessions/SessionManager.ts) |
| 配置存储 | [packages/shared/src/config/storage.ts](file:///workspace/packages/shared/src/config/storage.ts) |
| 凭证管理 | [packages/shared/src/credentials/manager.ts](file:///workspace/packages/shared/src/credentials/manager.ts) |

---

## 相关资源

- [项目 README](file:///workspace/README.md)
- [CLAUDE.md (开发指南)](file:///workspace/packages/shared/CLAUDE.md)
- [Electron 文档](https://www.electronjs.org/)
- [React 文档](https://react.dev/)
- [Jotai 文档](https://jotai.org/)
- [shadcn/ui](https://ui.shadcn.com/)
