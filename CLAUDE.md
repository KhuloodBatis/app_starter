# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Start the MCP server
uv run main.py

# Run all tests
uv run pytest

# Run a single test
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_binary_document_to_markdown_with_pdf
```

## Architecture

This project exposes Python functions as MCP (Model Context Protocol) tools via `FastMCP`. The entry point is `main.py`, which instantiates the MCP server, registers tools with `mcp.tool()(function)`, and runs it.

Tool implementations live in the `tools/` package (e.g., `tools/math.py`, `tools/document.py`). Each tool is a plain Python function — registered in `main.py`, not inside the tool module itself.

`tools/document.py` provides `binary_document_to_markdown`, a helper that converts binary document data (PDF, DOCX) to markdown using `markitdown`. It is not yet registered as an MCP tool in `main.py`.

## Defining MCP Tools

Tools are plain Python functions registered via `mcp.tool()(fn)` in `main.py`. Use `Field` from pydantic for parameter descriptions:

```python
from pydantic import Field

def my_tool(
    param1: str = Field(description="Detailed description of this parameter"),
    param2: int = Field(description="Explain what this parameter does"),
) -> ReturnType:
    """One-line summary.

    Detailed explanation of functionality.

    When to use:
    - ...

    Examples:
    >>> my_tool("foo", 1)
    "result"
    """
    # implementation
```

Then register it in `main.py`:

```python
from tools.my_module import my_tool
mcp.tool()(my_tool)
```

Tool docstrings should: begin with a one-line summary, explain functionality in detail, describe when to use (and not use) the tool, and include usage examples with expected input/output.
