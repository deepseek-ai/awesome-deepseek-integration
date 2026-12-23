# web-notebook-mcp

<div align="center">
  <img src="./assets/logo.svg" width="96" alt="web-notebook-mcp logo" />
</div>

**[web-notebook-mcp](https://github.com/EthYusuf/web-notebook-mcp)** 是一个轻量级开源 **Model Context Protocol (MCP)** 服务与可溯源网页学习工作流，内置 **DeepSeek API**（`https://api.deepseek.com`）客户端集成。

它能够安全抓取公开网页、自动移除脚本/样式/导航栏/广告/Cookie 横幅等噪音 HTML，将正文切分为带编号的段落（`[1]`、`[2]`…），并驱动 DeepSeek 基于精确段落 ID 输出严格可溯源的问答结果。

## 核心特性

- **节省 Token 的正文提取：** 在内容进入 DeepSeek 上下文前过滤噪音元素并转换为精简 Markdown。
- **SSRF 安全防护：** 校验协议与 DNS/重定向目标，阻止回环、内网、链路本地与保留 IP，并限制单页响应不超过 2 MiB。
- **精确 `[n]` 行内引用：** `query_notebook` 采用轻量级 IDF 加权词法检索，并附加严格基于来源作答的提示约束。
- **双传输模式：** 同时支持 `stdio`（零服务部署）和 Streamable HTTP（`/mcp`）。
- **交互式学习卡片：** 附带零外部 CDN 依赖的三标签学习卡片（核心摘要、关键概念、交互自测），兼容 OpenAI Apps SDK 与 MCP Apps（SEP-1865）。

## 快速开始（DeepSeek API）

```bash
git clone https://github.com/EthYusuf/web-notebook-mcp.git
cd web-notebook-mcp
pip install -e ".[deepseek]"

export DEEPSEEK_API_KEY="your-deepseek-api-key"
# 可选：
# export DEEPSEEK_MODEL="deepseek-chat"
# export DEEPSEEK_BASE_URL="https://api.deepseek.com"

python examples/deepseek_client/deepseek_notebook.py \
  --url https://docs.python.org/3/tutorial/introduction.html \
  --question "本页介绍了哪些内置序列类型？"
```

添加 `--crawl-sublinks` 可同时抓取同域名最多 3 个子页面；使用 `--server-url http://127.0.0.1:8000/mcp` 可连接已启动的 Streamable HTTP 服务。

## 相关链接

- 项目仓库：[https://github.com/EthYusuf/web-notebook-mcp](https://github.com/EthYusuf/web-notebook-mcp)
- DeepSeek 集成文档：[examples/deepseek_client/README_cn.md](https://github.com/EthYusuf/web-notebook-mcp/blob/main/examples/deepseek_client/README_cn.md)
- 开源协议：MIT
