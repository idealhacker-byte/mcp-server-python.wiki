Welcome to the mcp-server-python wiki!
# DevTools-MCP-Server — Documentation Wiki

Welcome to the documentation wiki for **`idealhacker-byte/mcp-server-python`**, a Python-based Model Context Protocol (MCP) server built with `FastMCP` and paired with a browser-based JSON-RPC 2.0 inspector.

- **Repository:** https://github.com/idealhacker-byte/mcp-server-python
- **Live Protocol Inspector:** https://idealhacker-byte.github.io/mcp-server-python/
- **Container Image (GHCR):** `ghcr.io/idealhacker-byte/mcp-server-python:latest`

---

## Architecture Overview

The server implements the `MCP 2024-11-05` specification over JSON-RPC 2.0 and exposes two core MCP primitives:

| Primitive | Control Model | Implemented Entries |
| :--- | :--- | :--- |
| **Tools** | Model-controlled executable functions | `calculate_cgpa`, `get_weather`, `analyze_text`, `search_knowledge` |
| **Resources** | Application-controlled read-only URIs | `resource://server/status`, `resource://docs/mcp-guide` |

**Transport:** `stdio` (default for local desktop clients such as Claude Desktop and Cursor).

---

## Tools Reference

### 1. `calculate_cgpa`
Calculates cumulative CGPA and equivalent percentage from semester SGPAs.
- **Parameters:**
  - `sgpas` (`list[float]`): Semester SGPA values (e.g., `[8.1, 7.97]`).
  - `formula` (`str`, default `"aktu"`): Use `"aktu"` (`CGPA × 10`) or `"standard"` (`CGPA × 9.5`).
- **Output:** Semester count, CGPA, equivalent percentage, applied formula label, and academic standing.

### 2. `get_weather`
Returns structured weather telemetry for supported cities (`Delhi`, `Greater Noida`, `Tokyo`, `Bangalore`, `New York`) with a default fallback response for other cities.
- **Parameters:** `city` (`str`)

### 3. `analyze_text`
Computes word count, character count, sentence count, and estimated reading time (based on ~200 words/min).
- **Parameters:** `text` (`str`)

### 4. `search_knowledge`
Queries the built-in engineering knowledge base covering `mcp`, `rag`, `json-rpc`, and `fastmcp`.
- **Parameters:** `query` (`str`)

---

## Resources Reference

| URI | Description |
| :--- | :--- |
| `resource://server/status` | Server name, protocol version, health status, timestamp, and active primitive counts. |
| `resource://docs/mcp-guide` | Quick architectural summary of MCP tools, resources, and transport modes. |

---

## Running Options

**Local (Official MCP Inspector):**
```bash
pip install -r requirements.txt
mcp dev server.py
```

**Local (`stdio` mode):**
```bash
python server.py
```

**Docker (GHCR):**
```bash
docker pull ghcr.io/idealhacker-byte/mcp-server-python:latest
docker run -i --rm ghcr.io/idealhacker-byte/mcp-server-python:latest
```

---

## Roadmap

- Replace mock weather data with a live external weather API.
- Add input validation and automated unit tests (`pytest`).
- Explore SSE / Streamable HTTP transport for remote client deployments.