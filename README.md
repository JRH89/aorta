# aorta

**Pure-Blood HTTP Router, Middleware Pipeline & OpenAPI 3.1 Framework + CLI + MCP Server** (*Hono / Axum for [Blood](https://github.com/anomalyco/blood)*) — written in pure, dependency-free Blood (`std` only, `499 KB` native binary, 0 external deps, 0 lint findings, 6/6 tests passing).

[![CI](https://github.com/JRH89/aorta/actions/workflows/ci.yml/badge.svg)](https://github.com/JRH89/aorta/actions/workflows/ci.yml)
[![Release](https://github.com/JRH89/aorta/actions/workflows/release.yml/badge.svg)](https://github.com/JRH89/aorta/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-dc2626.svg)](LICENSE)

🌐 **Live Site:** https://jrh89.github.io/aorta/ · 📖 **Live Generated API Docs:** https://jrh89.github.io/aorta/demo/

## Demo

<div align="center">
  <img src="docs/assets/aorta-preview.gif" alt="aorta Demo" width="840">
  <br>
  <sub>Full 1080p launch video with audio: <a href="docs/assets/aorta-demo.mp4"><code>docs/assets/aorta-demo.mp4</code></a> · Interactive site: <a href="https://jrh89.github.io/aorta/">jrh89.github.io/aorta</a> · Live <code>/docs</code> UI: <a href="https://jrh89.github.io/aorta/demo/">jrh89.github.io/aorta/demo</a></sub>
</div>

## Features

- **Typed Routing (`:param` & `*wildcard`):** Register routes and grouped prefixes (`add_grouped_route`), extract URL-decoded path parameters and query strings, and automatically return `405 Method Not Allowed` with accurate `Allow` headers when a path matches another method.
- **Composable Middleware Pipeline:** Built-in CORS preflight (`OPTIONS -> 204`) and response headers, Bearer token authentication (`401 Unauthorized` + `WWW-Authenticate: Bearer`) with configurable exempt prefixes (`/health`, `/openapi.json`, `/docs`), and hardened security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `X-Powered-By: aorta/1.0.0`).
- **Automatic OpenAPI 3.1.0 & Interactive `/docs` UI:** Every registered route automatically populates `GET /openapi.json` and a self-contained dark-obsidian `GET /docs` API explorer — also exportable to static files via `aorta openapi` and `aorta docs`.
- **Zero-Socket Testing & HTTP/1.1 Wire Codec:** Dispatch in-memory `Request` structs in unit tests or pipe raw HTTP/1.1 wire bytes through `parse_http_request`, `dispatch`, and `serialize_http_response` (`aorta dispatch-raw`).
- **Built-in MCP Server (`aorta mcp`):** Exposes `aorta_openapi` and `aorta_test_request` over JSON-RPC 2.0 stdio for coding agents.
- **Zero Dependencies:** Pure Blood `v0.0.25+` using only `std` (`std.bytes`, `std.text`, `std.json`, `std.sys.Fs`, `std.sys.Stdio`) in a `499 KB` native binary.

## Quick Install

### Blood Library Dependency

```sh
blood pkg add github:JRH89/aorta@v1.0.0
```

### Standalone CLI via `bloodbank`

```sh
bloodbank install aorta
```

### Prebuilt Binary (`install.sh` — Linux x86_64 / Linux arm64 / macOS arm64)

```sh
curl -fsSL https://raw.githubusercontent.com/JRH89/aorta/main/install.sh | sh
```

### Build from Source

```sh
git clone https://github.com/JRH89/aorta.git
cd aorta
blood test && blood check && blood lint && blood build -o aorta
```

## Blood Library Usage

```blood
let app = aorta.App {
    config: aorta.AppConfig {
        title: "Blood Package Registry API"
        api_version: "1.0.0"
        cors: aorta.CorsConfig { enabled: true }
        auth: aorta.AuthConfig {
            enabled: true
            bearer_token: "sk_live"
            exempt_prefixes: ["/health", "/openapi.json", "/docs"]
        }
        security_headers: true
        enable_openapi: true
    }
}

aorta.add_grouped_route(mut app, "/api/v1", aorta.RouteDef {
    method: .Get
    pattern: "/packages/:name"
    handler_id: "get_package"
    meta: aorta.RouteMeta { summary: "Fetch package metadata by name", tag: "packages" }
})

aorta.add_route(mut app, aorta.RouteDef {
    method: .Get
    pattern: "/static/*filepath"
    handler_id: "serve_static"
    meta: aorta.RouteMeta { summary: "Serve static asset", tag: "assets", response_type: "text/plain" }
})

// Zero-socket in-memory dispatch:
let res = aorta.dispatch(app, aorta.Request { method: .Get, path: "/api/v1/packages/ekg" }, my_handler)
let wire = aorta.serialize_http_response(res)
```

## CLI Reference

| Command | Aliases | Description |
|---|---|---|
| `aorta routes` | — | Print the registered route table (including `/openapi.json` and `/docs`). |
| `aorta openapi [-o openapi.json]` | — | Emit the auto-generated OpenAPI 3.1.0 JSON specification. |
| `aorta docs [-o docs.html]` | — | Emit the self-contained dark-obsidian interactive API Docs HTML page. |
| `aorta test-req <METHOD> <PATH>` | `req` | Dispatch an in-memory HTTP request through the router & middleware pipeline (`--body <TEXT>`). |
| `aorta dispatch-raw` | `raw` | Read a raw HTTP/1.1 request from stdin, dispatch it, and write the HTTP/1.1 response to stdout. |
| `aorta mcp` | — | Start the JSON-RPC 2.0 stdio MCP server for coding agents. |

### Examples

```sh
# Dispatch a request and inspect access log + HTTP/1.1 headers & JSON body
aorta test-req GET /api/v1/packages/ekg

# Verify automatic 405 Method Not Allowed + Allow header
aorta test-req PUT /api/v1/packages/ekg

# Pipe raw HTTP/1.1 wire bytes through the zero-socket codec
printf 'GET /health HTTP/1.1\r\nHost: localhost\r\n\r\n' | aorta dispatch-raw

# Generate OpenAPI 3.1.0 JSON & interactive dark-obsidian /docs HTML
aorta openapi -o docs/demo/openapi.json
aorta docs -o docs/demo/index.html
```

## MCP Configuration

Add `aorta` to your MCP client (Claude Code, Cursor, Antigravity, etc.):

```json
{
  "mcpServers": {
    "aorta": {
      "command": "aorta",
      "args": ["mcp"]
    }
  }
}
```

### Exposed MCP Tools

| Tool | Description |
|---|---|
| `aorta_openapi` | Generate the OpenAPI 3.1.0 JSON specification for the registered API. |
| `aorta_test_request` | Dispatch an in-memory HTTP request (`method`, `path`, optional `body`) through Aorta's router & middleware pipeline and return the serialized HTTP/1.1 response. |

## Architecture

| File | Purpose |
|---|---|
| `types.blood` | `Method`, `Request`, `Response`, `RouteDef`, `RouteMeta`, `CorsConfig`, `AuthConfig`, `AppConfig`, `App`, response builders & URL/query decoders |
| `router.blood` | `:param` / `*wildcard` pattern matcher, `add_route`, `add_grouped_route`, `resolve_route` (`405 Allow` vs `404`), and `dispatch` pipeline |
| `middleware.blood` | `apply_security_headers`, `apply_cors_headers`, `check_auth`, `parse_http_request`, `serialize_http_response`, `format_access_log` |
| `openapi.blood` | Automatic OpenAPI 3.1.0 JSON generator (`generate_openapi_json`) and dark-obsidian interactive `/docs` HTML generator (`generate_docs_html`) |
| `demo.blood` | Showcase Blood Package Registry API (`demo_app`, `demo_handler`) |
| `mcp.blood` | JSON-RPC 2.0 stdio MCP server (`aorta_openapi`, `aorta_test_request`) |
| `main.blood` | CLI (`routes`, `openapi`, `docs`, `test-req`, `dispatch-raw`, `mcp`, `--help`, `--version`) |
| `aorta_tests.blood` | Unit & integration test suite (6/6 passing) |

## Blood DevTools Suite

Aorta is part of a pure-Blood, zero-dependency developer tooling suite:

| Tool | Purpose | Links |
|---|---|---|
| **[aorta](https://jrh89.github.io/aorta/)** | Pure-Blood HTTP router, middleware pipeline & OpenAPI 3.1 framework *(this repo)* | [GitHub](https://github.com/JRH89/aorta) · [Landing Page](https://jrh89.github.io/aorta/) · [Live `/docs`](https://jrh89.github.io/aorta/demo/) |
| **[ekg](https://jrh89.github.io/ekg/)** | Pure-Blood SVG & terminal charting library + CLI + MCP server | [GitHub](https://github.com/JRH89/ekg) · [Landing Page](https://jrh89.github.io/ekg/) |
| **[bloodbank](https://jrh89.github.io/bloodbank/)** | Zero-recipe CLI tool installer & manager (`cargo install` for Blood) | [GitHub](https://github.com/JRH89/bloodbank) · [Landing Page](https://jrh89.github.io/bloodbank/) |
| **[lancet](https://jrh89.github.io/lancet/)** | Incremental mutation testing, interactive TUI & MCP server | [GitHub](https://github.com/JRH89/lancet) · [Landing Page](https://jrh89.github.io/lancet/) · [blood.so](https://blood.so/project/jrh89--lancet/) |
| **[vein](https://jrh89.github.io/vein/)** | Semantic Git diff, typed `needs`/`fails` effect-drift auditor & MCP server | [GitHub](https://github.com/JRH89/vein) · [Landing Page](https://jrh89.github.io/vein/) · [blood.so](https://blood.so/project/jrh89--vein/) |
| **[serum](https://jrh89.github.io/serum/)** | Effect-aware static API docs, `llms.txt` exporter & MCP server | [GitHub](https://github.com/JRH89/serum) · [Landing Page](https://jrh89.github.io/serum/) · [blood.so](https://blood.so/project/jrh89--serum/) |
| **[coagulate](https://jrh89.github.io/coagulate/)** | Zod-style runtime schema validator & JSON Schema 2020-12 generator | [GitHub](https://github.com/JRH89/coagulate) · [Landing Page](https://jrh89.github.io/coagulate/) |
| **[plasma](https://jrh89.github.io/plasma/)** | Pure-Blood UI component kit & design system (`shadcn/ui` for Blood) | [GitHub](https://github.com/JRH89/plasma) · [Landing Page](https://jrh89.github.io/plasma/) |

## License

MIT — Copyright (c) 2026 Jared Hooker.
