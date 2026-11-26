# Personal Synaptic Network (PSN)

Build a local associative memory that stores text and retrieves related entries from a cue. The default network uses 200 neurons in four blocks and runs on CPU.

## Quick Start

```bash
# Clone and build
git clone https://github.com/luislozanogmia/personal_synaptic_network.git
cd personal_synaptic_network
bash buildpsn.sh

source .venv/bin/activate

# Try a synthetic example
python -m psn store "The blue triangle is in the square box."
python -m psn recall "blue triangle"

# Status
python -m psn status

# List stored thoughts
python -m psn list
```

## Feed Your Conversations

```bash
# Feed a ChatGPT export
python -m psn ingest --chatgpt path/to/chatgpt-export.zip

# Feed a Claude export
python -m psn ingest --claude-json path/to/conversations.json

# Dry run (count thoughts without storing)
python -m psn ingest --chatgpt export.zip --dry-run
```

ChatGPT exports: Settings → Data Controls → Export Data.
Claude exports: Settings → Account → Export Data.

## MCP Server: Connect to Your Chat

The PSN includes an MCP (Model Context Protocol) server so you can use your personal compass directly from Claude Desktop, Claude Code, Cursor, Cline, or any MCP-compatible client.

### Setup

**1. Build the PSN first** (see Quick Start above), then feed it your thoughts.

**2. Add to your MCP client config:**

For **Claude Desktop** (`claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "psn": {
      "command": "python",
      "args": ["-m", "psn.mcp_server"],
      "cwd": "/path/to/personal_synaptic_network",
      "env": {
        "PSN_CHECKPOINT": "/path/to/personal_synaptic_network/psn/checkpoints/psn_latest.pt"
      }
    }
  }
}
```

For **Claude Code** (`.claude/settings.json`):
```json
{
  "mcpServers": {
    "psn": {
      "command": "python",
      "args": ["-m", "psn.mcp_server"],
      "cwd": "/path/to/personal_synaptic_network",
      "env": {
        "PSN_CHECKPOINT": "/path/to/personal_synaptic_network/psn/checkpoints/psn_latest.pt"
      }
    }
  }
}
```

For **Cursor** (`~/.cursor/mcp.json`):
```json
{
  "mcpServers": {
    "psn": {
      "command": "python",
      "args": ["-m", "psn.mcp_server"],
      "cwd": "/path/to/personal_synaptic_network"
    }
  }
}
```

Replace `/path/to/personal_synaptic_network` with your actual clone path. Use the venv Python if needed (e.g., `/path/to/personal_synaptic_network/.venv/bin/python`).

**3. Restart your client.** You should see 4 new tools available.

### MCP Tools

| Tool | What it does |
|------|-------------|
| `recall` | Query the network with a natural language cue. Returns associated thought patterns with similarity scores. |
| `store` | Add a new thought to the network. Hebbian learning fires immediately. |
| `compass` | Decision validation: surfaces your own thought patterns most relevant to a decision or dilemma. Returns a signal strength (STRONG/MODERATE/WEAK). |
| `status` | Network metrics: neuron count, stored patterns, weight norms, memory usage. |

### HTTP Mode

For remote or multi-client access:

```bash
python -m psn.mcp_server --http --port 8430
```

This starts a streamable-HTTP MCP server at `http://localhost:8430/mcp`.

### Environment Variables

| Variable | Description |
|----------|-------------|
| `PSN_CHECKPOINT` | Path to checkpoint file (overrides auto-detection) |

## Project Structure

```
psn/
    __init__.py         # Package init
    config.py           # All hyperparameters
    encoder.py          # Text → 384d embedding (sentence-transformers)
    projection.py       # 384d → sparse activation (k-Winners-Take-All)
    hopfield.py         # Hopfield network: blocks, weights, attractor dynamics
    hebbian.py          # Hebbian learning: co-activation strengthening + decay
    memory_store.py     # Thought metadata index
    psn_core.py         # Orchestrator: store / recall / status / save / load
    persistence.py      # Checkpoint save/load
    cli.py              # Command-line interface
    ingest.py           # Conversation extraction and chunking
    mcp_server.py       # MCP server (stdio + HTTP transports)
buildpsn.sh             # One-command setup
requirements.txt        # Dependencies
```

## Requirements

- Python 3.10+
- PyTorch 2.0+ (CPU only, no GPU needed)
- FastMCP 1.0+ (for MCP server)

## License

MIT. See [LICENSE](LICENSE).
