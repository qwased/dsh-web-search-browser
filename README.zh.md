# dsh-web-search-browser

面向 **DeepSeek Harness (DSH)** 的浏览器网页搜索技能。

不走 DSH 内置的 `web_search` 接口，而是通过 Playwright MCP 驱动本机 **Edge** 浏览器打开 **必应（Bing）** 真实搜索，把页面快照导回 DSH 上下文，再按「🔒 可信 / ⚠️ 可疑 / 🚫 拦截」三级安全规则逐条过滤后输出中文结果。

## 功能特性

- 🖥️ 真实浏览器搜索：`--browser msedge` 直接调用本机 Edge，无需下载 Chromium。
- 🔍 必应结果页抓取：标题 / 域名 / URL / 简介。
- 🛡️ 三级安全过滤：可信（可打开详情深入阅读）、可疑（只列标题网址不进入）、拦截（标红不采纳），纯规则过滤、无外部库。
- 🚫 硬性铁律：绝不自动下载任何文件；绝不给出可疑站下载链接；软件只推荐官方渠道。
- 📋 中文输出：按「可信结果 / 仅供参考 / 已拦截」固定格式分组。

## 安装

详见 [SKILL.md](./SKILL.md) 第 1 节，简版如下：

1. 安装 Playwright MCP：
   ```powershell
   npm install -g @playwright/mcp@latest --no-audit --no-fund
   ```
2. 在 DSH 的 profile / preset 的 `cordis.yml` 注册 MCP 客户端（每个 MCP server 一条）：
   ```yaml
   - id: mcp-playwright
     name: '@deepseek-ai/dsh-mcp-client'
     config:
       serverName: playwright
       transport: stdio
       command: npx.cmd
       args: ['-y', '@playwright/mcp@latest', '--browser', 'msedge']
   ```
3. 重启 DSH 生效；把本 `SKILL.md` 放入 DSH 技能目录（如 `.agents/skills/web-search/SKILL.md`）。

## 使用

触发词：联网搜索、浏览器搜索、web search、playwright MCP、edge 搜索、搜索安全过滤。
搜索流程、安全分级与输出格式见 [SKILL.md](./SKILL.md)。

## License

MITNC-1.0 —— 见 [LICENSE](LICENSE)。
