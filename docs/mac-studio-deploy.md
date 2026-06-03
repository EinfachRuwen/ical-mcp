# Deploying ical-mcp on Mac Studio (ms-128g-bln)

Handoff doc for the MCP management agent on the Mac Studio.

## What this is

ical-mcp is a CalDAV-based MCP server for Apple Calendar (iCloud). It provides 6 tools: `list_calendars`, `get_events`, `create_event`, `update_event`, `delete_event`, `get_freebusy`. It talks to iCloud over HTTPS — no macOS Calendar.app dependency, fully headless.

**Repo:** https://github.com/aberhamm/ical-mcp

## Target deployment

- **Host:** ms-128g-bln (Mac Studio M4 Max, 128GB)
- **Tailscale IP:** <host-ip>
- **SSH:** matthew@<host-ip>
- **Transport:** HTTP (streamable-http) on port 8093
- **Bind address:** <host-ip> (Tailscale only — not 0.0.0.0)

## Installation

```bash
ssh matthew@<host-ip>

# Clone and install
cd ~/projects  # or wherever projects live on the Studio
git clone https://github.com/aberhamm/ical-mcp.git
cd ical-mcp
uv sync

# Verify it runs
uv run ical-mcp --help
```

## Configuration

Create `~/projects/ical-mcp/.env` with:

```bash
ICAL_MCP_URL=https://caldav.icloud.com
ICAL_MCP_USERNAME=<apple-id-email>
ICAL_MCP_PASSWORD=<app-specific-password>
ICAL_MCP_TIMEZONE=Europe/Berlin
ICAL_MCP_WRITABLE_CALENDARS=<writable-calendar-id>
```

The writable calendar ID is "Claude Calendar" — the only calendar that accepts writes. All others (Matthew, Matthew Other, Bene and Matt Events, No Conflicts) are read-only by default.

## Running in HTTP mode

```bash
# Test manually first
cd ~/projects/ical-mcp
set -a && source .env && set +a
uv run ical-mcp --transport http --host <host-ip> --port 8093
```

Verify from another machine on the tailnet:
```bash
curl -X POST http://<host-ip>:8093/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test"}},"id":1}'
```

## LaunchDaemon setup

Create `/Library/LaunchDaemons/com.ical-mcp.server.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.ical-mcp.server</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Users/matthew/.local/bin/uv</string>
        <string>--directory</string>
        <string>/Users/matthew/projects/ical-mcp</string>
        <string>run</string>
        <string>ical-mcp</string>
        <string>--transport</string>
        <string>http</string>
        <string>--host</string>
        <string><host-ip></string>
        <string>--port</string>
        <string>8093</string>
    </array>
    <key>EnvironmentVariables</key>
    <dict>
        <key>ICAL_MCP_URL</key>
        <string>https://caldav.icloud.com</string>
        <key>ICAL_MCP_USERNAME</key>
        <string><apple-id-email></string>
        <key>ICAL_MCP_PASSWORD</key>
        <string><app-specific-password></string>
        <key>ICAL_MCP_TIMEZONE</key>
        <string>Europe/Berlin</string>
        <key>ICAL_MCP_WRITABLE_CALENDARS</key>
        <string><writable-calendar-id></string>
    </dict>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/var/log/ical-mcp.log</string>
    <key>StandardErrorPath</key>
    <string>/var/log/ical-mcp.err</string>
    <key>WorkingDirectory</key>
    <string>/Users/matthew/projects/ical-mcp</string>
</dict>
</plist>
```

**Important:** Verify the path to `uv` on the Mac Studio (`which uv`) and the projects directory before deploying. Adjust `ProgramArguments` accordingly.

Load it:
```bash
sudo launchctl load /Library/LaunchDaemons/com.ical-mcp.server.plist
sudo launchctl start com.ical-mcp.server

# Check status
sudo launchctl list | grep ical-mcp
tail -f /var/log/ical-mcp.err
```

### Ordering note

This service must start AFTER tailscaled since it binds to the Tailscale IP. If it fails on boot, add a dependency or use a LaunchAgent instead (the Mac Studio should have auto-login configured).

## How agents connect

Any agent or service on the tailnet can connect to the MCP server:

```json
{
  "mcpServers": {
    "ical-mcp": {
      "url": "http://<host-ip>:8093/mcp"
    }
  }
}
```

For n8n: use the CalDAV community node (`n8n-nodes-caldav-calendar`) pointed at `https://caldav.icloud.com` with the same credentials, OR make HTTP requests to the MCP server.

## Write protection

- All calendars are **read-only by default**
- Only "Claude Calendar" (`<writable-calendar-id>`) accepts writes
- `list_calendars` tool shows `"access": "read-only"` or `"read-write"` per calendar
- Every update/delete logs a full iCal backup to stderr before mutating
- ETag-based concurrency prevents overwriting events modified elsewhere
- To add more writable calendars: comma-separate IDs in `ICAL_MCP_WRITABLE_CALENDARS`
- To make all writable: `ICAL_MCP_WRITABLE_CALENDARS=*` (not recommended)

## Available calendars

| Calendar | ID | Access |
|---|---|---|
| Matthew | `home` | read-only |
| Matthew Other | `<calendar-id-2>` | read-only |
| No Conflicts | `<calendar-id-3>` | read-only |
| Claude Calendar | `<writable-calendar-id>` | **read-write** |
| Bene and Matt Events | `<calendar-id-4>` | read-only |

## Credential notes

- The password is an iCloud **app-specific password**, not the main Apple ID password
- It does NOT expire on its own, but is revoked instantly if the main Apple ID password is changed
- If auth starts failing (401), a new app-specific password must be generated at https://account.apple.com
- The password has access to CalDAV (calendar) only — it cannot access iCloud Drive, Photos, or make purchases
