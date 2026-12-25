# DSH 0.3.0-rc.2 / Android 适配记录

本仓库基于上游 `toujianjian/dsh-do` 0.1.0，版本号提升为 0.2.0。适配目标为当前手机本机引擎：DSH 0.3.0-rc.2（dsh-go Android）。

## 变更清单

| 方面 | 0.1.0 写法 | 0.3.0-rc.2 写法 |
| --- | --- | --- |
| 版本准入 | 仅 peerDependencies 0.1/0.2 | `engines.dsh: ">=0.3.0-rc.2 <0.4.0-0"`，peer/dev 依赖补齐 0.3 |
| 会话恢复唤醒 | `agent/session-start` | `agent/created`（0.3.0 携带 startup/resume/clear/compact） |
| 顶层 agent 判定 | `ctx.agents.roots()` | `agent.session.header.origin !== 'subagent'` |
| loop 会话投影 | `{ schema, view }` | `{ stateSchema, wire: { viewSchema, view } }` |
| dsh-settings 辅助函数 | 从 `@deepseek-ai/dsh-settings` 导入 | 插件内联最小兼容实现；0.3.0 走 `Config.volatile()` + `describe`/`mutate` |
| 客户端上下文类型 | `@deepseek-ai/dsh-client-runtime/client` | `@deepseek-ai/cordis` + `dsh-api-workspace-controller/client` + `dsh-client-ui-renderer/client` |
| 客户端注入清单 | 含 `dsh-client-runtime` | 仅 `dsh-client-ui-primitives`（不存在的包名已移除） |
| 测试夹具 | `Inbox` 实体类、旧服务构造器 | 最小 Inbox 替身、真实 0.3.0 服务组合 |

## 兼容性行为

- 读取设置：0.3.0 的 `schemastery` 对 volatile 根 schema 返回带 `get()` 的活引用。插件继续用 `plainSettings()` 每次读取时解包，因此设置面板、`/do-config` 与循环驱动仍能即时看到配置变更。
- 设置服务：`ctx.settings.describe()` / `mutate()` 保留；`installDoSettings` 在 0.3.0 下不再注册 0.1.x 命名空间，直接依赖插件 `Config` 的活引用。旧 0.1.x 分支以本地实现的 `installSettingsSection` 保留，遇到带 `register` 的服务时仍可工作。
- loop 投影：`stateSchema` 使用原有 `parse()` 校验器，`wire.viewSchema` 提供客户端可见值；已在真实 `SessionProjectionRegistry` 上验证 `loop` 键注册成功。
- 循环工具：`loop_start` / `loop_status` / `loop_done` / `loop_cancel` 注册成功；顶层 agent 判定改用 0.3.0 的 session origin，避免依赖已删除的 `roots()`。
- 卸载：循环工具、系统提示 section、loop 投影与 `loops` 服务随插件 fiber 释放；测试与真实服务激活验证均确认卸载后工具清空。

## 验证记录

在本机 DSH 0.3.0-rc.2 依赖下执行：

```sh
npm run typecheck
npm run build
node --test test/*.test.mjs
```

- typecheck：通过。
- build：Host（ESM）与 Client（CJS）产物构建成功。
- 测试：219 项，0 失败，194 通过，25 项真实 Loader/运行时可选测试跳过。
- 额外集成验证：在真实 `Context` 中挂载 `PersistedSessionDataService`、`SessionProjectionRegistry`、`SystemPrompt`、`AgentRegistry`、`ToolsService`、原生工具根注册表后加载本插件，确认 fiber 激活、四个 loop 工具、`loops` 服务与 `loop` 投影全部就绪，卸载后工具清空。

## 已知边界

- Android 端（dsh-go 本机引擎）使用 Web profile 的插件加载链；本适配遵循该链。原生 Flutter 界面不使用 Web 插件 UI，因此侧边栏 GitHub 入口与设置页在 Web 视图内生效，原生 App 界面仍由 dsh-go 自己的页面提供。
- 侧边栏 GitHub 搜索面板直接请求 `api.github.com`；网络受限时可能不可用，但不影响 loop 工具。
- 上游的 0.1.x / 0.2.x 兼容依赖与测试假设已随 API 变化更新；本版本主要面向 0.3.0-rc.2，不再承诺 0.1.x 界面兼容。
