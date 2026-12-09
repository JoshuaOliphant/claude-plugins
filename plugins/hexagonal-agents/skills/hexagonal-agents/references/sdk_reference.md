# Claude Agent SDK Reference

This document details the Claude Agent SDK APIs used in hexagonal agent applications.

---

## Installation

```bash
# With pip
pip install claude-agent-sdk

# With uv
uv add claude-agent-sdk

# Pin a recent release; run `pip show claude-agent-sdk` to see the installed version.
```

**Prerequisites:**
- Python 3.10+
- `ANTHROPIC_API_KEY` environment variable set

The package bundles the Claude Code CLI (`claude_agent_sdk/_bundled/claude`), so
no separate install is needed. To use a different CLI binary, pass
`ClaudeAgentOptions(cli_path="/path/to/claude")`.

---

## Core Classes

### ClaudeSDKClient

The main client for interacting with Claude.

```python
from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions

options = ClaudeAgentOptions(
    model="claude-sonnet-5-5",  # or "claude-opus-5-5" for harder reasoning
    system_prompt="Your skill file content here",
    mcp_servers={"server_name": mcp_server},
    allowed_tools=["mcp__server_name__tool_name"],
    tools=[],  # no built-in Claude Code tools (Read, Bash, ...); allowed_tools only auto-approves
)

client = ClaudeSDKClient(options=options)
await client.connect()
```

### Prompt caching

The skill file (the system prompt) and the tool definitions are large and
**static** — identical on every turn. The SDK applies prompt caching to this
prefix automatically, so the cost you pay to teach the agent the entire UI
vocabulary is incurred once, then read from cache on every following turn.

To actually benefit:

- **Connect once, reuse the client.** Build `ClaudeAgentOptions` and call
  `connect()` a single time, then route every request through the same client.
  Recreating the client per request re-sends the full prefix uncached and throws
  away the conversation context.
- **Keep the prefix stable.** Don't rebuild or mutate `system_prompt` between
  turns. A single changed byte near the start invalidates the cache.
- **Scaling note:** one shared client means one shared conversation. For a
  multi-user app, hold one connected client *per session* rather than one
  globally — each session still gets cache hits on the shared static prefix.

**ClaudeAgentOptions parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `system_prompt` | `str` | The skill file content (UI vocabulary, tool docs) |
| `mcp_servers` | `dict[str, MCPServer]` | MCP servers keyed by name |
| `tools` | `list[str]` | Built-in Claude Code tools the agent gets. Pass `[]`: a web-facing agent must not have Read, Write, Edit or Bash |
| `allowed_tools` | `list[str]` | Tools that run without a permission prompt. It does **not** restrict what the agent can see or call; `tools` does that |
| `permission_mode` | `str` | Leave unset. `"acceptEdits"` auto-approves file edits, which hands built-in file writes to whoever types into the UI |
| `model` | `str` | Model ID, e.g. `claude-sonnet-5-5`; `None` (the default) uses the CLI's default model |

**Methods:**

```python
# Connect to Claude
await client.connect()

# Send a user message
await client.query("show my books")

# Receive response (async generator)
async for message in client.receive_response():
    # Process messages

# Disconnect
await client.disconnect()
```

---

## Message Types

### AssistantMessage

Model's response containing text and/or tool calls.

```python
from claude_agent_sdk import AssistantMessage, TextBlock, ToolUseBlock

async for msg in client.receive_response():
    if isinstance(msg, AssistantMessage):
        for block in msg.content:
            if isinstance(block, TextBlock):
                print(f"Text: {block.text}")
            elif isinstance(block, ToolUseBlock):
                print(f"Tool: {block.name}")
                print(f"Input: {block.input}")
                print(f"ID: {block.id}")
```

### TextBlock

Contains text content from the model.

```python
class TextBlock:
    type: str = "text"
    text: str  # The actual text content
```

### ToolUseBlock

Represents a tool call by the model.

```python
class ToolUseBlock:
    type: str = "tool_use"
    id: str           # Unique identifier for this tool call
    name: str         # Tool name (e.g., "mcp__app_tools__list_books")
    input: dict       # Arguments passed to the tool
```

### ToolResultBlock

The output of a tool call. It arrives as a content block inside a `UserMessage`,
matched to its call by `tool_use_id`.

```python
from claude_agent_sdk import ToolResultBlock, UserMessage

if isinstance(msg, UserMessage) and isinstance(msg.content, list):
    for block in msg.content:
        if isinstance(block, ToolResultBlock):
            print(f"Tool use ID: {block.tool_use_id}")
            print(f"Tool result: {block.content}")
            if block.is_error:
                print("Tool returned an error")
```

```python
class ToolResultBlock:
    tool_use_id: str                              # Matches ToolUseBlock.id
    content: str | list[dict[str, Any]] | None = None
    is_error: bool | None = None
```

### ResultMessage

The end-of-turn summary. `receive_response()` yields it last, after every
`AssistantMessage` and `UserMessage` of the turn.

```python
from claude_agent_sdk import ResultMessage

if isinstance(msg, ResultMessage):
    print(f"Outcome: {msg.subtype}")            # e.g. "success"
    print(f"Final text: {msg.result}")
    print(f"Cost: ${msg.total_cost_usd}")
    print(f"Turns: {msg.num_turns}, took {msg.duration_ms} ms")
    if msg.is_error:
        print(f"Turn failed: {msg.errors}")
```

Main fields: `subtype`, `is_error`, `num_turns`, `duration_ms`,
`duration_api_ms`, `session_id`, `result`, `total_cost_usd`, `usage`,
`stop_reason`, `errors`.

---

## Tool Definition

### @tool Decorator

Defines an MCP tool.

```python
from claude_agent_sdk import tool

@tool(
    "tool_name",           # Name (verb_noun format recommended)
    "Description",         # When to use this tool
    {"param": type}        # Parameter schema
)
async def tool_name(args: dict[str, Any]) -> dict[str, Any]:
    # Implementation
    return {"content": [{"type": "text", "text": "..."}]}
```

**Parameter Schema Types:**

```python
# Required string
{"name": str}

# Required integer
{"count": int}

# Required float
{"price": float}

# Required boolean
{"active": bool}

# Optional (can be None)
{"description": str | None}

# Lists (documented in description)
{"items": list}
```

**Return Format:**

```python
# Success
{
    "content": [
        {"type": "text", "text": json.dumps(data)}
    ]
}

# Error
{
    "content": [
        {"type": "text", "text": json.dumps({"error": "message"})}
    ],
    "is_error": True
}
```

### create_sdk_mcp_server

Creates an MCP server from decorated tool functions.

```python
from claude_agent_sdk import create_sdk_mcp_server

def create_tools_server():
    return create_sdk_mcp_server(
        name="app_tools",     # Server name (used in allowed_tools)
        version="1.0.0",
        tools=[
            list_books,
            create_book,
            # ... all tool functions
        ]
    )
```

---

## MCP Server Naming Convention

Tool names in `allowed_tools` must follow this exact pattern:

```
mcp__{server_key}__{tool_name}
```

**Both separators are double underscores (`__`).**

**Example:**

```python
# Server created with name "app_tools"
server = create_sdk_mcp_server(name="app_tools", ...)

# Client uses "app_tools" as the key
client = ClaudeSDKClient(
    options=ClaudeAgentOptions(
        mcp_servers={"app_tools": server},  # ← Key matches
        allowed_tools=[
            "mcp__app_tools__list_books",   # ← mcp__{key}__{tool}
            "mcp__app_tools__create_book",
        ],
    )
)
```

**Debugging mismatches:**

```python
# Print registered tool names
server = create_tools_server()
print("Registered tools:", list(server.tools.keys()))

# Verify allowed tools format
for name in allowed_tools:
    parts = name.split("__")
    print(f"Format: mcp__{parts[1]}__{parts[2]}")
```

---

## Response Processing

### Extracting HTML

```python
async def process(self, message: str) -> str:
    await self.client.query(message)

    html_parts: list[str] = []

    async for msg in self.client.receive_response():
        if isinstance(msg, AssistantMessage):
            for block in msg.content:
                if isinstance(block, TextBlock):
                    html_parts.append(block.text)

    return "\n".join(html_parts)
```

### Tracking Tool Calls

```python
async def process_with_logging(self, message: str) -> tuple[str, list[dict]]:
    await self.client.query(message)

    html_parts: list[str] = []
    tool_calls: list[dict] = []

    async for msg in self.client.receive_response():
        if isinstance(msg, AssistantMessage):
            for block in msg.content:
                if isinstance(block, TextBlock):
                    html_parts.append(block.text)
                elif isinstance(block, ToolUseBlock):
                    tool_calls.append({
                        "name": block.name,
                        "input": block.input,
                        "id": block.id,
                    })

    return "\n".join(html_parts), tool_calls
```

---

## Error Handling

### Tool Errors

Return errors with `is_error: True`:

```python
@tool("get_book", "Get a book by ID", {"id": str})
async def get_book(args):
    book = find_book(args["id"])
    if not book:
        return {
            "content": [{"type": "text", "text": json.dumps({"error": "Book not found"})}],
            "is_error": True
        }
    return {"content": [{"type": "text", "text": json.dumps(book)}]}
```

### Client Errors

Wrap client operations in try/except:

```python
async def process(self, message: str) -> str:
    try:
        await self._ensure_connected()
        await self.client.query(message)
        # ... process response
    except Exception as e:
        return self._error_html(f"Error: {e}")
```

---

## Connection Management

### Lazy Connection

Connect only when first message arrives:

```python
class Agent:
    def __init__(self):
        self.client = None
        self._connected = False

    async def _ensure_connected(self):
        if self._connected:
            return

        self.client = ClaudeSDKClient(options=...)
        await self.client.connect()
        self._connected = True
```

### Cleanup

Always disconnect on shutdown:

```python
async def close(self):
    if self.client:
        await self.client.disconnect()
        self.client = None
        self._connected = False
```

With FastAPI:

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    yield
    await agent.close()

app = FastAPI(lifespan=lifespan)
```

---

## Best Practices

### 1. Single Responsibility Tools

Each tool does ONE thing:

```python
# Good
@tool("list_books", "Get all books", {})
@tool("search_books", "Search books by query", {"query": str})

# Bad
@tool("get_books", "Get books, optionally filtered", {"query": str | None})
```

### 2. Rich Tool Descriptions

Tell the agent WHEN to use the tool:

```python
# Good
@tool("create_book", "Create a new book. Use when user wants to add a book to their collection.", {...})

# Bad
@tool("create_book", "Creates book", {...})
```

### 3. Complete Return Data

Include everything needed for UI:

```python
# Good
return {"book": book, "message": "Book created", "total_books": len(books)}

# Bad
return {"id": book_id}
```

### 4. Consistent Error Format

Always use the same error structure:

```python
def _error(message: str) -> dict:
    return {
        "content": [{"type": "text", "text": json.dumps({"error": message})}],
        "is_error": True
    }
```

---

## Version

The examples here were checked against `claude-agent-sdk` 0.2.159. Every client takes its
configuration as `ClaudeSDKClient(options=ClaudeAgentOptions(...))`. Check what you have
installed with `uv pip show claude-agent-sdk`, and upgrade with:

```bash
uv add claude-agent-sdk --upgrade
```
