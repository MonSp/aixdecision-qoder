# aiXdecision Qoder 插件

把 aiXdecision 的重复性软件工程决策接进 [Qoder](https://qoder.com)：钩子适配器 + MCP 证据服务器以插件形式分发，让决策模型帮你选下一个该读的文件、评估输出保留价值、审查测试断言、判断代码行为、挑选下一个只读工具，并在交付前做完成验证硬门禁。

本插件只是 **Qoder 客户端侧**。aiXdecision 决策服务与模型权重单独部署（服务代码，含组批/NF4/Windows 修复：[MonSp/aiXdecision-4b](https://github.com/MonSp/aiXdecision-4b)；模型：[aiXcoder/aiXdecision-261115](https://huggingface.co/aiXcoder/aiXdecision-261115)）；钩子只负责调用 `POST <服务>/v1/decisions`。TRAE 版客户端在 [aixdecision-trae-hook](https://github.com/MonSp/aixdecision-trae-hook)。

## 组成

| 路径 | 说明 |
| --- | --- |
| `hooks/hooks.json` | 插件钩子声明：`UserPromptSubmit`（goal 捕获）、`PreToolUse`/`PostToolUse`（`Read`/`Grep`/`Glob`/`Bash`/`Shell` 与 `mcp__*`），全部指向 `bin/qoder-hook.mjs` |
| `bin/qoder-hook.mjs` | Qoder 适配器：goal 捕获（agent `aix_goal` 上报与 `Decision goal:` 行）、MCP `mcp_context` 解析、内置工具的宿主证据合成、按会话分派运行时 |
| `bin/runtime/` | aiXdecision hook 运行时（证据信封、工作树身份、回执、一次性交付门禁） |
| `bin/mcp/aix-evidence-server.mjs` | stdio MCP 证据服务器，经 `.mcp.json` 注册为 `aix-evidence`：`aix_goal` / `aix_navigate` / `aix_behavior` / `aix_test_rule` / `aix_retention` / `aix_tool_choice` / `aix_verify_handoff` / `aix_handoff` |
| `skills/aixdecision-setup/` | 项目接线 skill：写项目级绑定配置并验证链路 |

## 前置条件

- Windows、Qoder Desktop、Node.js 20+ 在 `PATH` 上（钩子命令用 `node` 运行；MCP 服务器用 Qoder 自带的 Node 运行时，不依赖 `PATH`）
- 可访问的 aiXdecision 决策服务（`POST /v1/decisions`）；服务启用 `--require-api-key` 时自备 API key
- 项目必须是 git 工作树——worktree 身份是证据链的一部分；非 git 项目只有读门禁可用

## 安装

源码目录打成 ZIP（根目录直接含 `.qoder-plugin/plugin.json`），在 Qoder 中通过插件本地 ZIP 导入安装；或从源码目录安装。装完在 **Extensions → Installed** 确认 `aiXdecision` 已启用——`hooks/hooks.json` 与 `.mcp.json` 随插件自动加载，无需手工合并任何 JSON。

## 项目接线

决策策略是**按项目**的：项目没写绑定前，任何工具都不会触发决策。在会话中使用 `aixdecision-setup` skill（输入 `/` 选择）让它接线项目，或手工写 `<项目>\.claude\aixdecision\bindings.json`（模板：`skills/aixdecision-setup/assets/bindings-full.json`，字段参考：`bin/runtime/harness/claude-code/bindings.example.json`），同目录放一个只留本地的 `.gitignore`。

| 场景 | 绑定事件 | 触发 | 模式 |
| --- | --- | --- | --- |
| 代码导航 | `navigation.choose_next_file` | Grep/Glob 后置 + Read 前置 | 建议（可选硬拦） |
| 输出保留 | `context.before_compact_output` | Bash 输出超 `minOutputChars` | 建议 |
| 测试断言审查 | `review.check_test_assertion` | MCP `aix_test_rule` | 建议 |
| 代码行为判断 | `code.check_concrete_behavior` | MCP `aix_behavior` | 建议 |
| 下一步工具选择 | `dispatch.select_read_tool` | MCP `aix_tool_choice` | 建议 |
| 完成交付 | `delivery.before_handoff` | MCP `aix_verify_handoff` → `aix_handoff` | **硬门禁** |

只有交付门禁硬拦截，且同一 `verification_ref` 最多放行一次。

## 运行机制

- **goal（双层）**：目标随对话逐渐梳理——agent 通过 MCP `aix_goal` 上报**任务目标**（`scope=task`）与**当前步骤意图**（`scope=step`）。步骤单独记录、不覆盖任务目标，随下一条用户发言失效。最近一次任务声明（agent 上报或用户消息里的 `Decision goal:` 行）是任务目标；完全没有声明时，适配层用"初始请求 + 最近一条发言"复合回退。证据 goal 合成"任务: X；当前步骤: Y"。agent 未上报前，决策反馈会提示它上报（每轮一次、每会话最多 5 次）。
- **回执**：每次决策一条 JSON，落在 `<项目>\.claude\aixdecision\receipts\<会话>\`，含 outcome（`continue`/`advisory`/`deny`/`fail-open`）与模型判定；单次 token 用量在 `result.usage`。
- **确定性跳过是设计如此**：候选单位是**文件**——只有命中分布在 ≥2 个文件的跨文件检索才触发导航决策；候选文件 <2 或输出低于 `minOutputChars` 时不会调用模型。
- **fail-open**：读门禁永不堵死读取，适配器或模型失败一律回退正常执行（交付门禁除外——它 deny）。
- **排查**：`bin\transcripts\tool-names.log` 记录每次钩子派发的工具名、命中的绑定和 `tool_input` 形状。设 `AIXDECISION_RESP_LOG=1` 会附带截断的 `tool_response` 采样（`resp` 字段）。

## 配置

决策端点（`POST /v1/decisions` 的地址）按优先级取自：

1. **环境变量**（跨版本推荐）：`AIXDECISION_URL`，服务开 `--require-api-key` 时另设 `AIXDECISION_API_KEY`——设为**用户级**环境变量后**重启 Qoder**，钩子进程只继承启动时的环境。
2. **`<插件根>\bin\config.json`**：`{"url": "...", "apiKey": "..."}`，UTF-8 无 BOM，由 `aixdecision-setup` 接线时写入（手工创建亦可）。插件根这样定位：**Settings → Hooks** 里钩子命令 `node` 之后的脚本路径所在目录，或 **Extensions → Installed → aiXdecision → ⋯** 打开插件文件夹；路径形如 `~\.qoder-cn\plugins\cache\local\aixdecision-qoder\<版本>\`（国际版 `~\.qoder\`）。
3. 两者都没有时默认 `http://127.0.0.1:8090/v1/decisions`，只对本机服务有效。

**局域网服务**：服务端须监听 `0.0.0.0`（只绑 `127.0.0.1` 局域网访问不到）并放行端口；先 `curl http://<主机>:8090/health` 确认返回 `{"status":"ok"}`，再把该地址配进去并跑接线。**插件升级会换版本目录**，留在旧缓存里的 `config.json` 随之失效——长期配置请用环境变量。

其它可选环境变量：`AIXDECISION_TIMEOUT_MS`（决策超时，默认 20000 毫秒）、`AIXDECISION_RESP_LOG`（设为 `1` 时每次派发在 `tool-names.log` 附带 `tool_response` 采样）。

> 为什么钩子用 PATH 上的 `node` 而 MCP 用 `${QODER_NODE_RUNTIME}`：实测 Qoder 的 hooks 命令**不展开**该占位符——重载后钩子以字面量 `${QODER_NODE_RUNTIME}` 作为命令执行并报错（见 App 日志 `Hook execution completed` 的 `hookName`/`outcome`），而 `.mcp.json` 正常展开。这是宿主差异，不是配置错误。

## 排障

- **钩子不触发**：Settings → Hooks 查看本插件条目是否加载；确认 **Extensions → Installed** 里插件已启用。项目未接线（无 `bindings.json`）时静默是设计如此。
- **MCP 工具缺失**：Extensions → Connectors 检查 `aix-evidence` 是否已连接；未加载时重载插件。
- **决策没跑/没有建议**：读 `bin\transcripts\tool-names.log` 末尾——`matched` 为空说明没命中绑定，`inputKeys` 可核对入参形状；单文件检索（候选 <2）不触发是设计如此。
- **决策服务连不上/超时**：核对 `AIXDECISION_URL` 或 `config.json` 的地址（去掉 `/v1/decisions` 后 `GET .../health` 应返回 `{"status":"ok"}`）；局域网主机检查服务监听地址与防火墙。
- **`state.json` 有 `candidates`/`reads` 却始终没有 `firstLine`/`lastLine`**：`UserPromptSubmit` 钩子没起来——进程起不来时连 `tool-names.log` 都不会写。先跑 `node --version` 确认 PATH 上的 Node 可用（钩子命令依赖它；nvm 等版本管理器未激活版本时常见），修复后下一条发言即自愈。
- **回执写不进项目**：确认项目路径可写；回执目录是 `<项目>\.claude\aixdecision\receipts\`。
- **Node 相关错误**：钩子依赖 `PATH` 上的 Node.js 20+；`node --version` 确认。

## 卸载

**Extensions → Installed → aiXdecision → ⋯ → Delete**；再删除各项目的 `.claude\aixdecision\bindings.json`（没有绑定就不会触发决策）。`config.json` 随插件目录一起删除。

## 许可证

Apache-2.0。`bin/runtime/` 目录为 [aiXcoder](https://huggingface.co/aiXcoder) 的 aiXdecision hook 运行时，按同一许可证再分发。
