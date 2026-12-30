<p align="center">
  <a href="https://ajel.sa"><img src="https://ajel.sa/icon-512.png" alt="Ajel News" width="96" height="96"></a>
</p>

<h1 align="center">Ajel News MCP Server</h1>

<p align="center">
  Official Model Context Protocol server of <strong>Ajel News (صحيفة عاجل)</strong> — read-only access to Saudi and global news, the archive and public-service guides in 10 languages.
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=sa.ajel/news"><img alt="MCP Registry" src="https://img.shields.io/badge/MCP%20Registry-sa.ajel%2Fnews-EE1D3F"></a>
  <img alt="Transport" src="https://img.shields.io/badge/transport-streamable--http-231F20">
  <img alt="Auth" src="https://img.shields.io/badge/auth-none%20%7C%20OAuth%202.0-231F20">
  <img alt="Read only" src="https://img.shields.io/badge/tools-read--only-2ECC71">
</p>

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=Ajel%20News&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.ajel.sa%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

[Privacy policy](https://ajel.sa/privacy-policy)


> [!NOTE]
> This repository holds the **public documentation and registry manifest** of a hosted server. The server itself is operated by Ajel at `https://mcp.ajel.sa/mcp`; its source code is not published here.

| | |
|---|---|
| **Registry name** | `sa.ajel/news` |
| **MCP endpoint** | `https://mcp.ajel.sa/mcp` (alternate: `https://ajel.sa/api/agents/mcp`) |
| **Transport** | Streamable HTTP |
| **Protocol versions** | `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05` |
| **Authentication** | None required. Optional OAuth 2.0 (`news:read`) for higher limits |
| **Languages** | `ar` (default), `en`, `ur`, `es`, `fr`, `id`, `bn`, `hi`, `ru`, `tr` |
| **Server card** | <https://ajel.sa/.well-known/mcp/server-card.json> |
| **REST equivalent** | <https://ajel.sa/api/agents/openapi.json> |

## Contents

- [Available on](#available-on)
- [What it does](#what-it-does)
- [Tools](#tools)
- [Connect](#connect) — [GitHub Copilot](#github-copilot-vs-code) · [Claude Code](#claude-code) · [Cursor](#cursor) · [Codex](#openai-codex)
- [Authentication and rate limits](#authentication-and-rate-limits)
- [Usage examples](#usage-examples)
- [Usage policy and content rights](#usage-policy-and-content-rights)
- [Docs and support](#docs-and-support)
- [بالعربية](#بالعربية)

## Available on

| Platform | Listing |
|---|---|
| ChatGPT (OpenAI) | [Ajel Wire in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b18b70bdee88191b2955fed900d914e) |
| Claude (Anthropic) | [Ajel Wire in the Claude Directory](https://claude.ai/directory/ajel-wire) |
| Cursor | [Ajel in the Cursor Marketplace](https://cursor.com/marketplace/cursor/ajel) |
| Grok Bot (xAI) | [Ajel for Grok Bot](https://x.ai/bot/plugin/96811758) |
| Official MCP Registry | [`sa.ajel/news`](https://registry.modelcontextprotocol.io/v0/servers?search=sa.ajel/news) · [`sa.ajel/wire`](https://registry.modelcontextprotocol.io/v0/servers?search=sa.ajel/wire) |

## What it does

Ajel News gives AI assistants a citation-friendly view of what Ajel has **published**: latest headlines per section, archive search, full article text as clean Markdown, and evergreen explainers of Saudi government programs (أدلة الخدمات). Every tool is read-only, idempotent and returns only published content — drafts and scheduled items never leave the newsroom.

Need breaking-news flags, article translations, topics or cursor pagination for an application? Use [**Ajel Wire**](https://github.com/ajel-sa/ajel-wire-mcp) (`sa.ajel/wire`), the developer-account tier.

## Tools

All tools are annotated `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`.

| Tool | Purpose | Parameters |
|---|---|---|
| `get_latest_news` | Newest published headlines in one edition, optionally one section | `lang` (default `ar`), `section` (slug or path from `list_sections`), `limit` 1–50 (default 10) |
| `search_news` | Archive search on headline and summary, newest first | `query` (3–100 chars, required), `lang`, `limit` 1–50 |
| `list_sections` | Active sections of an edition: `slug`, `path`, localized `name`, `nameEn`, `url` | `lang` |
| `get_article` | One published article with its full body as clean Markdown | `url` (required: canonical URL, relative path or `/md/...md` URL), `include_body` (default `true`) |
| `list_guides` | Catalog of published Saudi public-service guides | — |
| `get_guide` | One guide: key facts (with values computed for today, e.g. next payout date), official sources, verification dates, FAQ and related news | `slug` (required, kebab-case) |

Notes that help models use the tools well:

- `search_news` matches **headline and summary only**, within one edition. Use 1–3 word terms in that edition's language (Arabic for `lang: "ar"`), and broaden the phrase if `count` is 0.
- Invalid input returns an MCP `isError` result with a readable message instead of silently clamping (e.g. `limit` outside 1–50).
- Responses are cached briefly (30 s to 5 min depending on the tool).

The full JSON Schemas are in [`docs/TOOLS.md`](docs/TOOLS.md).

## Connect

No key is needed. Pick your client:

### GitHub Copilot (VS Code)

`.vscode/mcp.json` in your workspace (or *MCP: Add Server…* from the command palette):

```json
{
  "servers": {
    "ajel-news": {
      "type": "http",
      "url": "https://mcp.ajel.sa/mcp"
    }
  }
}
```

Open Copilot Chat in **Agent** mode and enable the `ajel-news` tools.

### Claude Code

```bash
claude mcp add --transport http ajel-news https://mcp.ajel.sa/mcp
```

Add `--scope user` to make it available in every project.

### Cursor

`~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "ajel-news": {
      "url": "https://mcp.ajel.sa/mcp"
    }
  }
}
```

### OpenAI Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.ajel-news]
url = "https://mcp.ajel.sa/mcp"
```

Ready-to-copy files for each client are in [`examples/`](examples/).

## Authentication and rate limits

| Tier | Limit | How |
|---|---|---|
| Anonymous | 300 requests/minute per IP | Nothing to configure |
| OAuth 2.0 | 600 requests/minute per client | `Authorization: Bearer <token>` with scope `news:read` |
| Trusted platforms and partners | 3,000 requests/minute (configurable) | Verified OAuth client or partner key — contact us |

OAuth endpoints (authorization code requires PKCE S256; client credentials also supported):

- Authorize: `https://ajel.sa/api/agents/oauth/authorize`
- Token: `https://ajel.sa/api/agents/oauth/token`

An invalid token or partner key receives `401` with a `WWW-Authenticate` header; it is never silently downgraded to anonymous. Over the limit, requests get `429` with `Retry-After`.

## Usage examples

Ask your assistant things like:

- "What are the latest local headlines on Ajel?" → `get_latest_news { "section": "local" }`
- "ابحث في عاجل عن أخبار موسم الرياض" → `search_news { "query": "موسم الرياض" }`
- "Give me Ajel's English coverage of the Saudi economy" → `search_news { "query": "economy", "lang": "en" }`
- "When is the next Citizen Account payment?" → `list_guides` → `get_guide { "slug": "citizen-account" }`
- "Summarize this story: https://ajel.sa/local/…" → `get_article { "url": "https://ajel.sa/local/…" }`

A raw JSON-RPC session (useful for testing):

```bash
curl -s https://mcp.ajel.sa/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_latest_news","arguments":{"limit":3,"lang":"en"}}}'
```

## Usage policy and content rights

The documentation and configuration snippets in this repository are licensed separately from the news. Please read [**CONTENT-RIGHTS.md**](CONTENT-RIGHTS.md); in short:

- All articles, headlines, summaries, images and guides returned by the server are **© Ajel News (صحيفة عاجل)**. The open-source license of this repository does **not** apply to them.
- Ajel's [Open News Syndication & AI Citation Policy](https://ajel.sa/syndication) grants an open, non-exclusive license to index, summarize, translate and republish Ajel's news, subject to one condition:
- **Mandatory attribution:** clear credit to "Ajel News" (صحيفة عاجل) alongside a direct link to the original article URL (returned in every result) or <https://ajel.sa>.
- Institutional partnerships and custom feeds: `contactus@ajel.sa`.

## Docs and support

- Agent API docs: <https://ajel.sa/api/agents/docs>
- OpenAPI: <https://ajel.sa/api/agents/openapi.json>
- AI hub: <https://ajel.sa/ai> · English: <https://english.ajel.sa/ai>
- Syndication and licensing: <https://ajel.sa/syndication>
- Issues with this documentation: [open an issue](../../issues)
- Server problems, partnerships and security reports: `contactus@ajel.sa` (see [SECURITY.md](SECURITY.md))

---

## بالعربية

خادم **عاجل للأخبار** هو الخادم الرسمي لصحيفة عاجل وفق بروتوكول MCP، يتيح لمساعدات الذكاء الاصطناعي قراءة ما **نُشر** في عاجل: آخر الأخبار في كل قسم، والبحث في الأرشيف، ونص الخبر كاملًا، وأدلة الخدمات الحكومية السعودية، بعشر لغات. كل أدواته للقراءة فقط، ولا يخرج منه أي خبر غير منشور.

- **العنوان:** `https://mcp.ajel.sa/mcp` — لا يحتاج مفتاحًا.
- **المعرّف في السجل الرسمي:** `sa.ajel/news`.
- **حقوق المحتوى:** الأخبار ملك لصحيفة عاجل، وتمنح الصحيفة ترخيصًا مفتوحًا لفهرستها وتلخيصها وترجمتها وإعادة نشرها بشرط واحد: ذكر «صحيفة عاجل» مع رابط مباشر للخبر الأصلي. ترخيص هذا المستودع يخص التوثيق والأمثلة فقط، لا المحتوى الصحفي. التفاصيل في [CONTENT-RIGHTS.md](CONTENT-RIGHTS.md) و<https://ajel.sa/syndication>.
- **التواصل:** `contactus@ajel.sa`.
