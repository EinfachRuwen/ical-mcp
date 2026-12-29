<p align="center"><b>English</b> · <a href="README.de.md">Deutsch</a></p>

<p align="center">
  <img src="assets/logo.svg" alt="ical-mcp logo" width="96" height="96">
</p>

<h1 align="center">ical-mcp</h1>

<p align="center"><b>MCP server for Apple Calendar and CalDAV providers.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/EinfachRuwen/ical-mcp?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/github/languages/top/EinfachRuwen/ical-mcp?style=flat-square" alt="Top language">
  <a href="https://github.com/EinfachRuwen/ical-mcp/commits"><img src="https://img.shields.io/github/last-commit/EinfachRuwen/ical-mcp?style=flat-square" alt="Last commit"></a>
  <a href="https://github.com/EinfachRuwen/ical-mcp/actions/workflows/docker.yml"><img src="https://img.shields.io/github/actions/workflow/status/EinfachRuwen/ical-mcp/docker.yml?style=flat-square&label=docker" alt="Docker status"></a>
</p>

Works with iCloud, Fastmail, Nextcloud and any CalDAV-compatible calendar. No macOS needed: it runs headless anywhere, including Docker on a Raspberry Pi.

## Features

| Feature | Details |
|---|---|
| 📅 **Full event control** | List, create, update (partial patch) and delete events, check free/busy for a time range |
| 🕐 **Correct time zones** | Events are stored with a proper `TZID` (e.g. `Europe/Berlin`) instead of raw UTC, so Apple Calendar shows the right label |
| 🔒 **Read-only by default** | Writes are allowed only for the calendars you list |
| 🔑 **Token auth** | With `ICAL_MCP_API_KEY` set, the HTTP transport rejects every request without that bearer token |
| 🧯 **Safety nets** | ETag concurrency checks, a backup of the full iCal data in the log before every update or delete, clear error messages |
| 🐳 **Docker** | Images for AMD64 and ARM64 (Raspberry Pi) at `ghcr.io/einfachruwen/ical-mcp` |

## Tools

| Tool | Description |
|---|---|
| `list_calendars` | All calendars, with read or read-write access per calendar |
| `get_events` | Events in a date range |
| `create_event` | Create an event |
| `update_event` | Update an event (only the changed fields) |
| `delete_event` | Delete an event |
| `get_freebusy` | Busy / free status for a time range |

## Quick start

```bash
# run this repository directly with uv
uvx --from git+https://github.com/EinfachRuwen/ical-mcp ical-mcp

# or from a local clone
uv sync
uv run ical-mcp
```

## Configuration

Set these environment variables (a template with comments is in [`.env.example`](.env.example)):

| Variable | Required | Description |
|---|---|---|
| `ICAL_MCP_URL` | yes | CalDAV server URL, e.g. `https://caldav.icloud.com` |
| `ICAL_MCP_USERNAME` | yes | Your email or account ID |
| `ICAL_MCP_PASSWORD` | yes | Password or app-specific password |
| `ICAL_MCP_TIMEZONE` | recommended | Your IANA time zone, e.g. `Europe/Berlin`. Default: `UTC` |
| `ICAL_MCP_WRITABLE_CALENDARS` | no | Calendars that allow writes: `home`, `home,Work` or `*` for all |
| `ICAL_MCP_API_KEY` | for HTTP | Bearer token for the HTTP transport |

<details>
<summary><b>iCloud setup</b></summary>

1. Go to [account.apple.com](https://account.apple.com) → Sign-In and Security → App-Specific Passwords.
2. Create a new password (label it “ical-mcp”).
3. Set `ICAL_MCP_URL=https://caldav.icloud.com`.
4. Set `ICAL_MCP_USERNAME` to your Apple ID email and `ICAL_MCP_PASSWORD` to the app-specific password.

</details>

## Connect a client

<details open>
<summary><b>Local (stdio), e.g. Claude Code or Claude Desktop</b></summary>

```json
{
  "mcpServers": {
    "ical-mcp": {
      "command": "uvx",
      "args": ["--from", "git+https://github.com/EinfachRuwen/ical-mcp", "ical-mcp"],
      "env": {
        "ICAL_MCP_URL": "https://caldav.icloud.com",
        "ICAL_MCP_USERNAME": "your@icloud.com",
        "ICAL_MCP_PASSWORD": "xxxx-xxxx-xxxx-xxxx",
        "ICAL_MCP_TIMEZONE": "Europe/Berlin",
        "ICAL_MCP_WRITABLE_CALENDARS": "your-calendar-id"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Remote (HTTP with a token)</b></summary>

```bash
uv run ical-mcp --transport http --host 0.0.0.0 --port 8093   # default: 127.0.0.1:8093
```

```json
{
  "mcpServers": {
    "ical-mcp": {
      "url": "https://your-domain.example.com/mcp",
      "headers": { "Authorization": "Bearer your-generated-token" }
    }
  }
}
```

</details>

> [!WARNING]
> When the HTTP transport is reachable from outside (e.g. through Cloudflare Tunnel), **always set `ICAL_MCP_API_KEY`**. Without it, anyone who finds the URL can read and change your calendar. Generate a token with `openssl rand -hex 32`.

## Self-hosting with Docker

```yaml
services:
  ical-mcp:
    image: ghcr.io/einfachruwen/ical-mcp:latest
    container_name: ical-mcp
    ports:
      - "8093:8093"
    environment:
      ICAL_MCP_URL: "https://caldav.icloud.com"
      ICAL_MCP_USERNAME: "your@icloud.com"
      ICAL_MCP_PASSWORD: "xxxx-xxxx-xxxx-xxxx"
      ICAL_MCP_TIMEZONE: "Europe/Berlin"
      ICAL_MCP_WRITABLE_CALENDARS: "*"
      ICAL_MCP_API_KEY: "your-secure-token-here"
    restart: unless-stopped
```

Then run `docker compose up -d`. The image is rebuilt on every push to `main`.

## Tech stack

Python 3.10+ · FastMCP · httpx · Starlette / Uvicorn · Docker

## Credits

Originally created by Matthew Aberham, continued independently by Ruwen Hohnholz since 2026. See [NOTICE](NOTICE) for details.

## License

MIT, see [LICENSE](LICENSE) and [NOTICE](NOTICE).

---

<p align="center"><sub>Like it? You can <a href="https://ko-fi.com/ruwig">support me on Ko-fi</a> ☕</sub></p>
