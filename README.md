# readyscan

Agent-readiness scan for a live storefront, plus Expanding Web engagement tiers, prices and offers. readyscan is a local forwarding client for the hosted MCP service at expandingweb.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_catalog`** — UCP 2026-04-08 catalog search over the engagement tiers.
- **`lookup_catalog`** — UCP 2026-04-08 catalog lookup: resolve engagement ids (e.g. Required: `ids`.
- **`list_offers`** — List every Expanding Web engagement tier with id, price, currency and what it includes.
- **`get_offer`** — Full record for one engagement tier: price, turnaround, deliverables, pricing policy and limits. Required: `id`.
- **`scan_store`** — Run the free eight-check agent-readiness scan against a live storefront and return the verdicts. Required: `domain`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/readyscan mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "readyscan": {
      "command": "npx",
      "args": ["-y", "@reneturcios/readyscan", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/readyscan
docker run --rm ghcr.io/cloudcorprecords/readyscan search_catalog '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
readyscan search_catalog '{}'
readyscan lookup_catalog '{"ids":["a","b"]}'
readyscan --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `READYSCAN_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://expandingweb.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so readyscan sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `readyscan error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
