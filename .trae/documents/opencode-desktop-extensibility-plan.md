# OpenCode Desktop 界面二开方案评估

## 摘要

针对 **"OpenCode Desktop 界面二次开发，采用挂载模式，不魔改源码"** 的需求，经对 `packages/desktop`、`packages/app`、`packages/opencode`（Server/CLI）、`packages/plugin`、`packages/core` 的源码与架构进行深度调研，结论如下：

> **OpenCode 当前架构没有为 Desktop GUI 提供官方、不侵入源码的插件/挂载扩展机制。**
>
> Server 端（CLI/Backend）拥有成熟的 V1 Hooks 与 V2 Effect Plugin 系统；TUI 端拥有终端界面插件系统；但 Desktop Electron 前端（`packages/app` + `packages/desktop`）的所有路由、页面、布局、Context 均为硬编码，未暴露组件插槽、路由扩展、前端挂载点等 API。

本计划提供 **现状分析**、**为什么不可行**、以及 **5 条可行的变通路径**。

---

## 当前状态分析

### 1. Desktop 架构分层

| 层级 | 包路径 | 职责 | 可扩展性 |
|------|--------|------|----------|
| Electron Shell | `packages/desktop/src/main` | 窗口管理、Menu、IPC、Sidecar 启动 | 无插件系统 |
| Preload | `packages/desktop/src/preload` | `contextBridge` 暴露 `window.api` | 无动态扩展 |
| Renderer 入口 | `packages/desktop/src/renderer/index.tsx` | 实例化 `Platform`，注入 `AppInterface` | 仅能通过 `Platform` 传参 |
| 前端应用 | `packages/app/src/app.tsx` | SolidJS 路由、页面、Layout、全局 Context | **全部硬编码** |
| UI 组件库 | `packages/ui` | 主题、通用组件、Dialog、Marked | 可被导入使用，但无挂载点 |
| Sidecar/Server | `packages/opencode` | HTTP API、Session、Agent、Tool | **有插件系统** |

### 2. 已有的插件系统（与 Desktop GUI 无关）

#### V1 Server Plugin（`packages/plugin/src/index.ts`）
- 通过 `opencode.json` 的 `plugin` 字段配置 npm 包或本地路径。
- 插件导出 `server` 函数，返回 `Hooks`。
- 支持挂载到 `chat.message`、`tool.execute.before/after`、`shell.env`、`permission.ask`、`command.execute.before` 等**服务端生命周期**。
- **局限**：只影响后端逻辑与 LLM 交互，无法改变前端界面。

#### V2 Effect Plugin（`packages/core/src/plugin.ts` + `plugin/host.ts`）
- 基于 Effect 的 Layer/Context 系统。
- `PluginHost` 暴露 `agent`、`aisdk`、`catalog`、`command`、`integration`、`reference`、`skill` 的 `transform`/`reload` 接口。
- **局限**：属于服务端/核心层扩展，同样不触及前端渲染。

#### TUI Plugin（`packages/opencode/specs/tui-plugins.md`）
- 针对终端界面（`@opencode-ai/plugin/tui`）。
- 可定制主题（`oc-themes`）、快捷键、TUI 组件。
- **局限**：仅作用于 CLI 的终端 UI（Ink-based），与 Desktop Electron GUI 完全无关。

### 3. Desktop GUI 为什么无法直接挂载

- **路由硬编码**：`packages/app/src/app.tsx` 的 `Routes()` 函数直接写死了 `LegacyLayout`、`NewLayout`、`SessionPage`、`NewHome`、`DirectoryLayout` 等组件，没有任何 `routes.push()` 或 `routePlugins` 的入口。
- **Layout 硬编码**：`NewAppLayout`、`LegacyServerScopedShell`、`ServerScopedProviders` 都是内部闭合组件，不接受外部插槽（slot）注入。
- **Context 树封闭**：`AppInterface` 的 JSX 树从 `ServerProvider` → `GlobalProvider` → `SettingsProvider` → `TabsProvider` → `NotificationProvider` → `Layout` 一路闭合，没有给外部组件预留 `children` 或 `inject` 点。
- **Desktop 壳无扩展 API**：`packages/desktop/src/renderer/index.tsx` 创建 `Platform` 对象后，直接传入 `AppInterface`，没有读取外部插件或动态导入 UI 模块的逻辑。

---

## 可行变通方案

### 方案 A：Fork `@opencode-ai/app` 并添加扩展点（推荐，成本可控）

**思路**：不修改 `packages/desktop` 和 `packages/opencode` 的源码，只 Fork `packages/app`，在关键位置增加 `children` / `slots` / `plugins` props，然后通过 monorepo workspace 依赖替换指向你的 Fork。

**具体改动点**：
1. `AppInterface` props 增加 `extraRoutes?: RouteConfig[]`、`layoutSlots?: { sidebar?: Component; header?: Component }`。
2. `Routes()` 函数合并外部路由。
3. `NewLayout` / `LegacyLayout` 在合适位置渲染外部传入的 slot 组件。
4. `package.json` 中保持包名仍为 `@opencode-ai/app`，workspace 自动链接。

**优点**：
- 不触碰 Electron Shell 与 Server 核心，升级时只需要 rebase `app` 包。
- 可以利用现有的 `@opencode-ai/ui` 组件、SolidJS Context、QueryClient。

**缺点**：
- 严格来说修改了 `app` 源码，不满足"完全不魔改源码"的绝对定义；但属于"受控 Fork + 最小补丁"。

---

### 方案 B：基于 Web 版本自建外壳（完全自由）

**思路**：OpenCode 的 Web 版本（`packages/app/src/entry.tsx`）是一个纯前端应用，通过 HTTP 与 Sidecar 通信。你可以：
1. 保留 `packages/opencode` 作为 Sidecar 服务器运行。
2. 自己写一个前端应用（或 Fork `packages/app` 做大改），连接到 `http://localhost:4096`。
3. 自己包装 Electron / Tauri / Browser，完全控制 UI。

**优点**：
- 100% 自由定制界面，不受 OpenCode 前端架构约束。
- Server 端仍可用官方插件系统扩展能力。

**缺点**：
- 需要重新实现或大量复制 `packages/app` 中的业务逻辑（Server 同步、Tabs、Session、File、Permission 等 Context）。
- 维护成本高，随 OpenCode API 升级需要同步。

---

### 方案 C：Server Plugin 驱动现有 UI（零前端改动）

**思路**：利用已有的 V1/V2 Server Plugin 系统，在 `chat.message`、`tool.execute.before/after` 等 Hook 中返回自定义 Markdown、自定义 Tool Output、或系统消息，从而在现有 Desktop UI 中"间接"展示自定义内容。

**适用场景**：
- 在对话流中嵌入自定义卡片、报表、操作按钮（通过 Markdown + Tool Output）。
- 通过自定义 Tool 让用户与外部系统交互，UI 由 OpenCode 的现有 Tool Render 处理。
- 修改 System Prompt 或 Messages Transform 来改变前端显示的对话内容。

**优点**：
- 完全不需要修改任何前端源码。
- 官方支持的插件机制，可持续维护。

**缺点**：
- 无法修改布局、导航、主题（除 TUI 外）、添加新页面。
- 只能在现有聊天/工具/命令框架内做表达。

---

### 方案 D：Electron Browser Extension / 用户脚本注入（技术验证阶段）

**思路**：Desktop 本质是 Chromium（Electron）。如果重新打包 Desktop，可以通过以下方式注入：
1. **自定义 Preload**：在 `packages/desktop/src/preload/index.ts` 中增加暴露更多 IPC 通道，然后在 Renderer 中通过用户脚本动态加载外部模块。
2. **加载 Chrome Extension**：Electron 支持 `session.loadExtension()`，可以加载一个 Chrome 扩展来修改 DOM、注入脚本、覆盖样式。
3. **`--remote-debugging-port` + CDP**：通过 Chrome DevTools Protocol 在运行时注入 JS/CSS。

**优点**：
- 不需要 Fork `packages/app` 的业务逻辑。

**缺点**：
- 需要重新打包 `packages/desktop`，严格说属于修改源码。
- Chrome Extension 在 Electron 中支持有限，SolidJS 的 DOM 是动态的，注入脚本维护困难。
- 不属于官方支持的扩展模式，升级极易断裂。

---

### 方案 E：独立悬浮窗 / 伴随应用（完全外部挂载）

**思路**：不修改 OpenCode 任何代码，写一个独立的桌面应用（或 WebView 浮窗），通过 OpenCode 的 HTTP API（Sidecar 暴露的 `localhost:4096`）读取数据、触发命令。

**优点**：
- 零侵入，完全符合"不魔改源码"。
- 技术栈完全自主。

**缺点**：
- 不是"挂载"在 OpenCode 界面内，而是并行的独立窗口。
- 需要自行处理认证、Session 状态同步。

---

## 决策建议

| 你的需求 | 推荐方案 |
|----------|----------|
| 必须在 Desktop 界面内嵌入自定义页面/组件 | **A（Fork app + 最小扩展点）** |
| 想完全重制界面，保留 OpenCode 后端能力 | **B（Web 版本自建外壳）** |
| 只需要在聊天/工作流中展示自定义内容 | **C（Server Plugin）** |
| 必须零源码修改，接受独立窗口 | **E（独立伴随应用）** |
| 只想改样式/DOM，不新增功能 | **D（Extension 注入，风险高）** |

---

## 验证步骤（如选择方案 A）

1. 复制 `packages/app` 为 `packages/app-ext`（或在原包上开分支）。
2. 在 `app.tsx` 的 `AppInterface` props 中增加 `extraRoutes` 与 `layoutSlots`。
3. 在 `packages/desktop/src/renderer/index.tsx` 中向 `AppInterface` 传入自定义 slot 与路由。
4. 运行 `bun run dev` 于 `packages/desktop`，验证自定义组件是否正确渲染在 Layout 中。
5. 保持 `packages/opencode` 与 `packages/desktop/src/main` 不修改，验证 Sidecar 与 IPC 不受影响的正常工作。

---

## 假设与决策

- **假设**：你所说的 "Desktop 界面" 是指 Electron 版本的 GUI，而非 CLI/TUI。
- **假设**："不魔改源码" 的底线是可以接受 Fork 某个包并添加最小扩展点，但不能在每个版本升级时手动 patch 核心逻辑。
- **决策**：如果必须在 Desktop 内嵌自定义 UI，唯一可持续的路径是 **Fork `packages/app` 并增加声明式扩展点**；如果仅需要扩展功能而非界面，则 **V1/V2 Server Plugin** 是官方推荐路径。
