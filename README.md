# 短.在线 developer examples · 开发者示例

Public, read-only examples for discovering the 短.在线 remote MCP server and REST API.
None of these files contains a key, token, or account data.

短.在线远程 MCP 服务与 REST API 的公开只读示例。本仓库的文件不包含任何密钥、令牌或账号数据。

- Service · 服务: <https://xn--s7y.xn--3ds443g>
- REST docs: <https://xn--s7y.xn--3ds443g/en/docs>
- MCP docs: <https://xn--s7y.xn--3ds443g/en/docs/mcp>
- MCP 文档（中文）: <https://xn--s7y.xn--3ds443g/zh-cn/docs/mcp>
- MCP endpoint · MCP 端点: `https://xn--s7y.xn--3ds443g/mcp` (Streamable HTTP, POST only)

## Files · 文件

| File | What it is |
|---|---|
| [`Duan-Discovery.postman_collection.json`](Duan-Discovery.postman_collection.json) | Postman Collection v2.1 with four read-only public requests. Not a native Postman MCP collection. |
| [`vscode-mcp.example.json`](vscode-mcp.example.json) | VS Code MCP configuration fragment (`servers`, `type: "http"`). |
| [`qwen-code.example.json`](qwen-code.example.json) | Qwen Code settings fragment (`mcpServers`, `httpUrl` for Streamable HTTP). |

## Quick start (English)

1. Import `Duan-Discovery.postman_collection.json` into a **private** Postman workspace and send the four requests:
   - `01` `GET /v1/capabilities`: look at `interface_capabilities.mcp`. `resolve_short_url` is `public`; `shorten_url` is `account_required`.
   - `02` `GET /openapi.json`: the OpenAPI 3.1 contract (batch limit, alias rules, campaign endpoints).
   - `03` `GET /.well-known/agent-card.json`: static discovery metadata. Use MCP or REST; there is no A2A task transport.
   - `04` `POST /mcp` with JSON-RPC method `tools/list` (read-only, not `tools/call`). No account is needed for the public catalog.
2. Compare the inventories. Do not pin an integration to a fixed number of tools.
3. To connect an MCP client, merge only the named server entry from `vscode-mcp.example.json` or `qwen-code.example.json` into your existing configuration. Do not overwrite the file. For Cline, use the `cline_mcp_settings.json` snippet in the Cline section below instead.
4. First prompt: "List the public lookup operations only. Don't create or change anything."

Adding an MCP server in an IDE makes its tools discoverable. Do not grant owner access or invoke write tools just to test discovery. Owner tools require a registered account (Bearer API key or OAuth). Never paste API keys or tokens into chat, prompts, or a repository.

## 快速开始（中文）

1. 将 `Duan-Discovery.postman_collection.json` 导入**私有** Postman 工作区，依次发送四个请求：
   - `01` `GET /v1/capabilities`：查看 `interface_capabilities.mcp`。`resolve_short_url` 为 `public`（公开），`shorten_url` 为 `account_required`（需要账号）。
   - `02` `GET /openapi.json`：OpenAPI 3.1 接口定义（批量上限、别名规则、活动包接口）。
   - `03` `GET /.well-known/agent-card.json`：静态发现元数据。请使用 MCP 或 REST；不提供 A2A 任务传输。
   - `04` `POST /mcp`，JSON-RPC 方法为 `tools/list`（只读，不是 `tools/call`）。公开工具目录无需账号。
2. 对比各处列出的工具。不要把集成固定在某个工具数量上。
3. 连接 MCP 客户端时，只把 `vscode-mcp.example.json` 或 `qwen-code.example.json` 中命名的服务条目合并进现有配置，不要覆盖整个文件。若使用 Cline，请改用下方 Cline 章节中的 `cline_mcp_settings.json` 配置片段。
4. 首次提示：“请列出可公开查询的工具，不要创建或修改任何内容。”

在 IDE 中添加 MCP 服务后，其工具即可被发现。仅为测试发现功能时，请勿授予所有者权限或调用写入类工具。所有者工具需要已注册账号（Bearer API 密钥或 OAuth）。请勿把 API 密钥或令牌粘贴到聊天、提示词或代码仓库中。

## Cline (`cline_mcp_settings.json`)

Merge only the `"duan-online"` entry into `mcpServers` in your existing `cline_mcp_settings.json` (do not overwrite the file):

```json
{
  "mcpServers": {
    "duan-online": {
      "type": "streamableHttp",
      "url": "https://xn--s7y.xn--3ds443g/mcp"
    }
  }
}
```

- `"type": "streamableHttp"` is required. Omitting `type` causes Cline to fall back to legacy SSE (`GET /mcp`, HTTP 405). Do not copy `vscode-mcp.example.json` (`servers`, `"type": "http"`) or `qwen-code.example.json` (`httpUrl`) into Cline.
- Public discovery (`tools/list` and public short-link lookup operations) requires no API key, headers, or account. Owner tools require a registered account (Bearer API key or OAuth).
- First prompt: "List the public lookup operations only. Don't create or change anything."

在现有 `cline_mcp_settings.json` 的 `mcpServers` 中仅合并 `"duan-online"` 条目，不要覆盖整个文件：

- 必须保留 `"type": "streamableHttp"`。省略 `type` 会导致 Cline 回退到旧版 SSE（`GET /mcp`，返回 HTTP 405）。请勿将 `vscode-mcp.example.json` 或 `qwen-code.example.json` 直接复制到 Cline 中。
- 公开工具目录发现与短链接公开查询无需 API 密钥、请求头或账号。所有者工具需要已注册账号（Bearer API 密钥或 OAuth）。
- 首次提示：“请列出可公开查询的工具，不要创建或修改任何内容。”

## MCP protocol version · MCP 协议版本

Request `04` uses the MCP **2026-07-28** per-request envelope:

- Header `MCP-Protocol-Version: 2026-07-28`
- Header `Mcp-Method: tools/list` (must match the body `method`; `Mcp-Name` is additionally required for `tools/call`)
- `params._meta` with `io.modelcontextprotocol/protocolVersion: "2026-07-28"`, `io.modelcontextprotocol/clientInfo`, and `io.modelcontextprotocol/clientCapabilities`

The header value and the `_meta` value must agree. A `MCP-Protocol-Version: 2026-07-28` header on a request without the `_meta` envelope is rejected with HTTP 400. Clients that use the older `initialize` handshake are also served, on protocol versions 2025-11-25, 2025-06-18, 2025-03-26, 2024-11-05 and 2024-10-07. A successful 2026-07-28 `tools/list` returns `application/json`; legacy responses are `text/event-stream`.

请求 `04` 使用 MCP **2026-07-28** 的逐请求封装：请求头 `MCP-Protocol-Version: 2026-07-28`、`Mcp-Method: tools/list`，以及 `params._meta` 中的 `io.modelcontextprotocol/protocolVersion`。请求头与 `_meta` 中的版本必须一致。使用旧版 `initialize` 握手的客户端同样可用（2025-11-25 及更早版本）。

## Client matrix · 客户端测试记录

| Client | Example file | Status (2026-12-18) |
|---|---|---|
| Postman (collection import) | `Duan-Discovery.postman_collection.json` | Collection validates against the Postman v2.1 schema. The four requests were exercised against the server code of `main` in-process. Postman UI import and publisher verification not yet done. |
| VS Code | `vscode-mcp.example.json` | Configuration shape matches VS Code docs. Clean install, cancel, reconnect and public read not yet tested on a current VS Code version. |
| Qwen Code | `qwen-code.example.json` | Configuration shape matches Qwen Code docs (`httpUrl`). Not yet tested on a current Qwen Code version. |
| Cline | `README.md` (`cline_mcp_settings.json` snippet) | Configuration shape matches Cline docs and source (`mcpServers`, `type: "streamableHttp"`). Not yet tested in a live Cline client. |

## Report a problem · 报告问题

- Problems with these examples: open an issue in this repository.
- Security issues in the 短.在线 service: see <https://xn--s7y.xn--3ds443g/en/security>.
- Illegal-content notices: <https://xn--s7y.xn--3ds443g/en/legal/dsa/report>.

## License · 许可

The example files in this repository are licensed under the MIT License with a scope block (see [`LICENSE`](LICENSE)). The 短.在线 service itself is proprietary and not open source, and is governed by its own terms: <https://xn--s7y.xn--3ds443g/en/legal>. The 短.在线 name is not licensed.

本仓库中的示例文件采用 MIT 许可证（含适用范围说明，见 `LICENSE`）。短.在线服务本身为专有服务，并非开源，适用其自身条款。短.在线名称不在许可范围内。
