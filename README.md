# Nex Code

> 终端 AI 编程助手：用 ReAct + Plan-Execute 驱动大模型完成代码理解、修改、验证与多 Agent 协作。

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Textual](https://img.shields.io/badge/TUI-Textual-00A3FF?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-Tool%20Protocol-222222?style=flat-square)
![Agent](https://img.shields.io/badge/Agent-ReAct%20%2B%20Plan--Execute-6A5ACD?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)

Nex Code 是一个轻量级终端 AI Coding Agent。它把模型流式输出、工具调用、权限控制、上下文压缩、跨会话记忆、MCP 工具接入、Skill 工作流和多 Agent 协作整合在同一套 Agent Runtime 中，让大模型可以在终端内自主完成较长链路的软件工程任务。

## 项目亮点

| 能力 | 设计重点 |
| --- | --- |
| 上下文压缩 | 工具输出预算控制 + 自动触发式对话压缩，降低长会话上下文膨胀 |
| 多协议适配 | 将不同 LLM API 统一抽象为内部流式事件，上层 Agent 循环无需感知协议差异 |
| 权限拦截 | Hook、规则引擎、路径沙箱、危险命令检测、用户确认多层防护 |
| 跨会话记忆 | JSONL 会话持久化 + 可复用知识提取，保留项目上下文和修正经验 |
| 多 Agent 协作 | Git worktree 文件级隔离 + 邮箱式消息传递，支持并行处理任务 |
| MCP 延迟加载 | 按需发现工具，减少工具 schema 对上下文窗口的占用 |
| Skill 工作流 | 通过内置 Skill 把常见开发、Review、Commit 等流程标准化 |

## 架构概览

```mermaid
flowchart LR
    User[用户 / 终端输入] --> TUI[Textual TUI]
    TUI --> Agent[Agent Runtime]

    Agent --> Planner[Plan / ReAct Loop]
    Agent --> Context[Context Manager]
    Agent --> Memory[Session & Memory]
    Agent --> Permission[Permission Layer]
    Agent --> Registry[Tool Registry]

    Registry --> FS[文件读写 / 搜索 / 编辑]
    Registry --> Shell[Shell 执行]
    Registry --> MCP[MCP Tools]
    Registry --> Skills[Skills]
    Registry --> Teams[Subagent / Team Tools]

    Agent --> Client[LLM Client]
    Client --> API1[OpenAI Responses]
    Client --> API2[Chat Completions]
    Client --> API3[Compatible Providers]

    Teams --> Worktree[Git Worktree 隔离]
    Teams --> Mailbox[Mailbox 通信]
```

## Agent 执行流程

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent
    participant P as Permission
    participant T as Tools
    participant M as Model
    participant C as Context

    U->>A: 输入任务
    A->>C: 注入项目上下文 / 记忆
    A->>M: 请求规划或下一步动作
    M-->>A: 文本 / 工具调用
    A->>P: 检查权限与沙箱规则
    P-->>A: allow / ask / deny
    A->>T: 执行工具
    T-->>A: 返回结果
    A->>C: 压缩或持久化长结果
    A->>M: 带结果继续推理
    A-->>U: 输出最终结果
```

## 核心模块

```text
nexcode/
|-- __main__.py          # CLI 入口，交互 / 非交互模式分发
|-- app.py               # Textual 终端界面
|-- agent.py             # Agent 循环、流式事件、工具调用编排
|-- client.py            # LLM 客户端，多协议适配
|-- config.py            # 本地配置加载与合并
|-- context/             # 上下文预算、压缩、工具结果持久化
|-- memory/              # 会话记录、长期记忆、项目指令
|-- tools/               # 文件、Shell、任务、团队等工具
|-- permissions/         # 权限模式、规则引擎、沙箱、危险命令检测
|-- mcp/                 # MCP 客户端、服务管理、工具包装
|-- hooks/               # 生命周期 Hook
|-- skills/              # Skill 加载、解析、执行
|-- agents/              # 子 Agent 定义、任务管理、轨迹追踪
|-- teams/               # 多 Agent 协作、消息传递、后端检测
`-- worktree/            # Git worktree 创建、进入、退出和清理
```

## 快速开始

### 1. 安装

```powershell
git clone https://github.com/liberal07/nexcode.git
cd nexcode
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
```

### 2. 配置模型

创建 `.nexcode/config.local.yaml`：

```yaml
providers:
  - name: deepseek-v4-pro
    protocol: openai-compat
    base_url: https://api.deepseek.com
    model: deepseek-v4-pro
    api_key: ${OPENAI_API_KEY}
    context_window: 1000000
    max_output_tokens: 8192

permission_mode: default
enable_fork: false
enable_verification_agent: false
teammate_mode: ""
enable_coordinator_mode: false
```

设置环境变量：

```powershell
$env:OPENAI_API_KEY="your_api_key_here"
```

### 3. 运行

交互式终端：

```powershell
.\.venv\Scripts\nexcode.exe
```

非交互式执行：

```powershell
.\.venv\Scripts\nexcode.exe -p "阅读这个项目并总结核心架构"
```

## 常用能力

| 场景 | 说明 |
| --- | --- |
| 代码理解 | 自动搜索文件、读取上下文、梳理调用链 |
| 代码修改 | 通过工具完成文件编辑，并保留变更历史 |
| 计划模式 | 先产出实现计划，再进入执行阶段 |
| 权限控制 | 写文件、Shell、危险命令等操作按模式拦截 |
| 上下文管理 | 大输出自动持久化，长对话自动压缩 |
| 会话恢复 | JSONL 记录对话，支持跨会话继续开发 |
| MCP 接入 | 将外部工具服务包装为 Agent 可调用工具 |
| 多 Agent | 通过任务、邮箱和 worktree 支持并行协作 |

## 配置说明

| 字段 | 作用 |
| --- | --- |
| `providers` | 模型服务列表，当前默认使用第一个 provider |
| `protocol` | 支持 `openai`、`openai-compat` 等协议 |
| `base_url` | 模型 API 地址 |
| `model` | 模型 ID |
| `api_key` | API key，推荐使用环境变量引用 |
| `permission_mode` | 权限模式，如 `default`、`plan`、`bypassPermissions` |
| `mcp_servers` | MCP 服务配置 |
| `enable_fork` | 是否开启会话 fork 子 Agent |
| `teammate_mode` | 多 Agent 协作模式 |

## 开发与验证

```powershell
.\.venv\Scripts\python.exe -m compileall nexcode tests
.\.venv\Scripts\python.exe -m pytest
```

快速连通性测试：

```powershell
.\.venv\Scripts\nexcode.exe -p "只回复 OK"
```

## 安全提示

- 不要提交 `.nexcode/`、`.env`、`.venv/`、`.pytest_cache/`。
- API key 建议通过环境变量注入，不要硬编码到仓库。
- 上传前可以执行 `git grep "sk-"` 检查是否误提交密钥。
