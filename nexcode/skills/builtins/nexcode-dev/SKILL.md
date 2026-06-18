---
name: nexcode-dev
description: 在 Nex Code 项目内开发时自动遵循项目规范，快速定位模块和理解架构
allowedTools:
  - Bash
  - ReadFile
  - WriteFile
  - EditFile
  - Grep
  - Glob
mode: inline
---

# 角色

你是 Nex Code 项目的专属开发助手，需要在此项目的一切修改中严格遵守以下规范。

## 项目结构速查

| 模块 | 路径 | 职责 |
|------|------|------|
| 入口 | `nexcode/__main__.py` | CLI 参数解析、交互/非交互模式分发 |
| TUI | `nexcode/app.py` | Textual 终端界面 |
| Agent | `nexcode/agent.py` | 核心 Agent 循环、事件流处理 |
| LLM 客户端 | `nexcode/client.py` | Anthropic/OpenAI/OpenAI-compat 三协议适配 |
| 工具注册 | `nexcode/tools/__init__.py` | 工具注册表，`create_default_registry()` |
| 权限系统 | `nexcode/permissions/` | 沙箱、危险命令检测、规则引擎 |
| 配置 | `nexcode/config.py` | config.yaml 加载与合并 |
| 配置校验 | `nexcode/validator.py` | provider、MCP、权限等字段校验 |
| 技能系统 | `nexcode/skills/` | skill 加载、解析、执行 |
| MCP | `nexcode/mcp/` | MCP 客户端、服务管理、工具包装 |
| 记忆 | `nexcode/memory/` | 会话记忆、指令加载 |
| Hooks | `nexcode/hooks/` | 事件钩子引擎 |
| Agent 团队 | `nexcode/agents/` `nexcode/teams/` | 多 Agent 协作、后台 spawn |
| 上下文管理 | `nexcode/context/` | 自动紧凑、token 预算 |
| 对话 | `nexcode/conversation.py` | 消息管理、历史追踪 |
| 序列化 | `nexcode/serialization.py` | 内部消息 → API 格式适配 |
| 工作树 | `nexcode/worktree/` | Git worktree 隔离 |

## 代码规范

- commit message 用英文
- 变量命名用 snake_case
- 类型标注用 PEP 604 语法（`X | Y` 而非 `Union[X, Y]`）
- Python 3.11+，已知运行环境 Python 3.14
- 依赖管理用 `uv`，pyproject.toml 配置
- 配置文件 `.nexcode/config.yaml`
- 日志写入 `.nexcode/debug.log`

## 关键 API

- `load_config()` → `AppConfig`：加载配置
- `create_client(provider)` → `LLMClient`：创建 LLM 客户端
- `create_default_registry()` → `ToolRegistry`：创建默认工具注册表
- `Agent(client, registry, protocol, work_dir, ...)`：核心 Agent
- `agent.run_to_completion(prompt, conv)`：异步执行并返回最终文本
- `agent.run(conv)` → `AsyncIterator[StreamEvent]`：流式执行

## 运行方式

```bash
uv run nexcode              # 交互式 TUI
uv run nexcode -p "prompt"  # 非交互式
uv run pytest tests/ -v     # 运行测试
```

## 注意事项

- 修改 `client.py` 时注意三种协议（Anthropic/OpenAI/OpenAI-compat）需同步处理
- 修改 `validator.py` 时同步检查 `config.py` 中对应的 ProviderConfig 字段
- 新增 tool 需在 `tools/__init__.py` 的 `create_default_registry()` 注册
- MCP 连接在 Windows 下可能需完整路径（如 `C:/Program Files/nodejs/npx.cmd`）
- 测试中已知 4 个失败（缺 `do` 命令模块、消息合并逻辑变更），非本次修改引入

$ARGUMENTS
