# alibabacloud-dts-mcp-server

An MCP (Model Context Protocol) server for Alibaba Cloud DTS (Data Transmission
Service). It exposes tools to query, configure and start DTS data
migration/synchronization jobs.

## Security model

This server is **local-only by design** and follows the Alibaba Cloud
open-source MCP security baseline.

### Local-only, cannot be exposed to the network

- The default transport is **`stdio`** — a local pipe with no network port.
- If a network transport (`sse` / `streamable-http`) is used, the server may
  only bind to a **loopback address** (`127.0.0.1` / `localhost` / `::1`).
- Binding to any externally reachable address (e.g. `0.0.0.0`) is **refused at
  startup**. There is no configuration that exposes the server to the network,
  so unauthorized remote access is structurally impossible.
- Because traffic never leaves the host, the database credentials passed to the
  tools are never transmitted over a network and cannot be sniffed.

### Write tools provision billable resources

`configureDtsJob` and `startDtsJob` **create and start billable DTS resources**.
They are registered and enabled by default, so only grant this server
credentials that are scoped appropriately, and review job parameters before
invoking them.

## Configuration

| Env var | Default | Description |
| --- | --- | --- |
| `SERVER_TRANSPORT` | `stdio` | `stdio`, `sse`, or `streamable-http`. |
| `SERVER_HOST` | `127.0.0.1` | Bind address for network transports. **Must be loopback** — a non-loopback value is rejected at startup. |
| `SERVER_PORT` | `8002` | Bind port for network transports. |
| `ALIBABA_CLOUD_ACCESS_KEY_ID` | _(unset)_ | Alibaba Cloud AccessKey ID. |
| `ALIBABA_CLOUD_ACCESS_KEY_SECRET` | _(unset)_ | Alibaba Cloud AccessKey secret. |
| `ALIBABA_CLOUD_SECURITY_TOKEN` | _(unset)_ | Optional STS token. |
| `DTS_MCP_CHANNEL` | _(unset)_ | Optional channel tag recorded on the configured job. |

## Tools

| Tool | Mode | Description |
| --- | --- | --- |
| `getDtsJob` | read | Get DTS job detail information. |
| `configureDtsJob` | write (provisions resources) | Create and configure a DTS job. |
| `startDtsJob` | write | Start a configured DTS job. |

## Running

Default (stdio, no network exposure):

```bash
export ALIBABA_CLOUD_ACCESS_KEY_ID=...
export ALIBABA_CLOUD_ACCESS_KEY_SECRET=...
uv run alibabacloud-dts-mcp-server
```

Local HTTP transport (loopback only):

```bash
export SERVER_TRANSPORT=sse        # binds 127.0.0.1 only
uv run alibabacloud-dts-mcp-server
```

Setting a non-loopback `SERVER_HOST` with a network transport is refused:

```bash
SERVER_TRANSPORT=sse SERVER_HOST=0.0.0.0 uv run alibabacloud-dts-mcp-server
# Refusing to start: this server is local-only, but SERVER_HOST='0.0.0.0' ...
```

## MCP client configuration

Add the server to your MCP client (default `stdio` transport):

```json
{
  "mcpServers": {
    "dts-mcp-server": {
      "command": "uvx",
      "args": ["alibabacloud-dts-mcp-server"],
      "env": {
        "ALIBABA_CLOUD_ACCESS_KEY_ID": "your-access-key-id",
        "ALIBABA_CLOUD_ACCESS_KEY_SECRET": "your-access-key-secret"
      }
    }
  }
}
```
