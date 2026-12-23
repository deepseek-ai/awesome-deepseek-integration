# web-notebook-mcp

<div align="center">
  <img src="./assets/logo.svg" width="96" alt="web-notebook-mcp logo" />
</div>

**[web-notebook-mcp](https://github.com/EthYusuf/web-notebook-mcp)** is a lightweight, open-source **Model Context Protocol (MCP)** server and grounded web-learning workflow with a built-in **DeepSeek API** client (`https://api.deepseek.com`).

It fetches public webpages safely, strips boilerplate HTML (scripts, styles, navbars, cookie banners, ads), indexes numbered passages (`[1]`, `[2]`, …), and drives strictly grounded DeepSeek Q&A where every factual claim cites exact source chunk IDs.

## Key Features

- **Token-efficient extraction:** Converts noisy HTML into clean Markdown chunks before sending context to DeepSeek.
- **SSRF-hardened fetcher:** Validates URL schemes and DNS targets across redirects, blocking loopback, private, link-local, multicast, and reserved IPs with a 2 MiB size cap.
- **Verifiable `[n]` citations:** `query_notebook` uses IDF-weighted lexical retrieval and attaches strict inline-citation grounding instructions.
- **Multiple transports:** Works over both `stdio` (zero server setup) and Streamable HTTP (`/mcp`).
- **Interactive MCP Apps UI:** Also includes a self-contained single-file 3-tab study card (Executive Summary, Key Concepts, Interactive Self-Quiz) compatible with OpenAI Apps SDK and MCP Apps (SEP-1865).

## Quick Start with DeepSeek API

```bash
git clone https://github.com/EthYusuf/web-notebook-mcp.git
cd web-notebook-mcp
pip install -e ".[deepseek]"

export DEEPSEEK_API_KEY="your-deepseek-api-key"
# Optional:
# export DEEPSEEK_MODEL="deepseek-chat"
# export DEEPSEEK_BASE_URL="https://api.deepseek.com"

python examples/deepseek_client/deepseek_notebook.py \
  --url https://docs.python.org/3/tutorial/introduction.html \
  --question "Which sequence types are introduced on this page?"
```

Pass `--crawl-sublinks` to include up to 3 same-domain internal links, or `--server-url http://127.0.0.1:8000/mcp` to connect to an already-running Streamable HTTP instance.

## Links

- Repository: [https://github.com/EthYusuf/web-notebook-mcp](https://github.com/EthYusuf/web-notebook-mcp)
- DeepSeek guide: [examples/deepseek_client/README.md](https://github.com/EthYusuf/web-notebook-mcp/blob/main/examples/deepseek_client/README.md)
- License: MIT
