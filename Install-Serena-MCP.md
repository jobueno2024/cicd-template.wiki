~/.kiro/settings/mcp.json

```json
    "serena": {
      "type": "stdio",
      "command": "uvx",
        "args": [
        "--from", "git+https://github.com/oraios/serena",
        "serena",
        "start-mcp-server",
        "--context", "ide-assistant",
        "--project", "."
    ],
      "autoStart": true
    }
```