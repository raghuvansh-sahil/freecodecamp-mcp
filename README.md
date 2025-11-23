# Model Context Protocol (MCP) Server

This is a simple **Model Context Protocol (MCP)** server that allows AI assistants to search **FreeCodeCamp articles and YouTube tutorials** using RSS feeds.

It exposes 3 tools:

| Tool Name            | Description                                               |
| -------------------- | --------------------------------------------------------- |
| `fcc_news_search`    | Search FreeCodeCamp News articles by title or description |
| `fcc_youtube_search` | Search FreeCodeCamp YouTube channel videos by title       |
| `fcc_secret_message` | Returns a fun hidden message                              |


## 📦 Installation

1. **Clone the repository**
    ```bash
    git clone https://github.com/raghuvansh-sahil/mcp-server
    cd freecodecamp-mcp
    ```

2. **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

## 🚀 Run the MCP Server

```bash
python3 freecodecamp_mcp.py
```

## 🔍 Test the MCP Server

```bash
npx @modelcontextprotocol/inspector python3 freecodecamp_mcp.py
```

## 🔧 VS Code Integration

1. **Create a** `.vscode` **folder in your project root**:
    ```bash
    mkdir .vscode
    ```

2. **Create an** `mcp.json` **file inside the** `.vscode` **folder with this template**:
    ```json
    {
        "servers": {
            "FreeCodeCamp": {
                "command": "/Users/sahil/Projects/mcp-server/venv/bin/python3",
                "args": [
                    "freecodecamp_mcp.py"
                ]
            }
        }
    }
    ```
