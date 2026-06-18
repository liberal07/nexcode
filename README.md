# Nex Code

Nex Code is a terminal AI coding assistant implemented in Python. It focuses on an explicit Agent runtime: model streaming, tool execution, permission checks, context management, memory, MCP integration, skills, and multi-agent collaboration.

## Features

- Terminal UI based on Textual.
- Multi-provider LLM client.
- Streaming Agent loop.
- Tool registry and structured tool execution.
- File reading, editing, searching, shell execution, task tools, and team tools.
- Permission and sandbox policy layer.
- Context compaction for long conversations.
- Session and memory modules.
- MCP client integration and MCP tool wrapper.
- Hook engine.
- Skill loading and execution.
- Subagent and team collaboration.
- Git worktree support.

## Project Structure

```text
nexcode/
|-- __main__.py
|-- app.py
|-- agent.py
|-- client.py
|-- config.py
|-- conversation.py
|-- context/
|-- memory/
|-- tools/
|-- permissions/
|-- mcp/
|-- hooks/
|-- skills/
|-- agents/
|-- teams/
`-- worktree/

tests/
pyproject.toml
uv.lock
```

## Install

```powershell
pip install -e .
```

## Run

Configure a provider key through environment variables or local config, then run:

```powershell
python -m nexcode
```

or:

```powershell
nexcode
```

## Development

Run tests:

```powershell
pytest
```

Compile check:

```powershell
python -m compileall nexcode tests
```

## Notes

Runtime data and local configuration should not be committed. Keep `.nexcode/`, `.env`, and provider credentials out of Git.
