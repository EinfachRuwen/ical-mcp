# Deploy on macOS with launchd

Run ical-mcp as a background service on an always-on Mac, so that several clients can share it over HTTP. ical-mcp talks to the CalDAV server over HTTPS and does not need Calendar.app.

Replace these placeholders everywhere:

| Placeholder | Meaning |
|---|---|
| `<user>` | macOS account the service runs as |
| `<host>` | IP address the server binds to and clients connect to, e.g. the Mac's LAN or VPN address |
| `<port>` | HTTP port, e.g. `8093` |

> [!WARNING]
> Always set `ICAL_MCP_API_KEY` when `<host>` is anything other than `127.0.0.1`. Without it, everyone who can reach the port can read your calendars and change the writable ones.

## 1. Install

[uv](https://docs.astral.sh/uv/) must be installed. Find its path with `which uv`; this guide assumes `/Users/<user>/.local/bin/uv`.

```bash
mkdir -p /Users/<user>/apps
cd /Users/<user>/apps
git clone https://github.com/EinfachRuwen/ical-mcp.git
cd ical-mcp
uv sync
uv run ical-mcp --help
```

## 2. Configure

Create `/Users/<user>/apps/ical-mcp/.env`:

```bash
ICAL_MCP_URL=https://caldav.icloud.com
ICAL_MCP_USERNAME=your@icloud.com
ICAL_MCP_PASSWORD=xxxx-xxxx-xxxx-xxxx
ICAL_MCP_TIMEZONE=Europe/Berlin
ICAL_MCP_WRITABLE_CALENDARS=
ICAL_MCP_API_KEY=your-generated-token
```

Generate the token with `openssl rand -hex 32`, then make the file readable only for you:

```bash
chmod 600 .env
```

All variables are explained in [`.env.example`](../.env.example). The file is ignored by git; never commit it.

## 3. Test in the foreground

```bash
cd /Users/<user>/apps/ical-mcp
set -a && source .env && set +a
uv run ical-mcp --transport http --host <host> --port <port>
```

From a second terminal:

```bash
curl -X POST http://<host>:<port>/mcp \
  -H "Authorization: Bearer your-generated-token" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
```

The response contains `serverInfo`. Without the `Authorization` header the server answers `401`. Stop the server with Ctrl+C.

## 4. Create the service

Create the wrapper script `/Users/<user>/apps/ical-mcp/run.sh`. It loads the credentials from `.env`, so the plist contains no secrets:

```bash
#!/bin/bash
set -a
source /Users/<user>/apps/ical-mcp/.env
set +a
exec /Users/<user>/.local/bin/uv --directory /Users/<user>/apps/ical-mcp run ical-mcp --transport http --host <host> --port <port>
```

```bash
chmod +x /Users/<user>/apps/ical-mcp/run.sh
```

Create `/Library/LaunchDaemons/com.ical-mcp.plist` (needs `sudo`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.ical-mcp</string>
    <key>UserName</key>
    <string><user></string>
    <key>ProgramArguments</key>
    <array>
        <string>/Users/<user>/apps/ical-mcp/run.sh</string>
    </array>
    <key>EnvironmentVariables</key>
    <dict>
        <key>HOME</key>
        <string>/Users/<user></string>
        <key>PATH</key>
        <string>/Users/<user>/.local/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin</string>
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
    <string>/Users/<user>/apps/ical-mcp</string>
</dict>
</plist>
```

Create the log files and start the service:

```bash
sudo touch /var/log/ical-mcp.log /var/log/ical-mcp.err
sudo chown <user>:staff /var/log/ical-mcp.log /var/log/ical-mcp.err
sudo launchctl bootstrap system /Library/LaunchDaemons/com.ical-mcp.plist

# check status and log
sudo launchctl list | grep ical-mcp
tail -f /var/log/ical-mcp.err
```

If `<host>` is a VPN address that is not up yet at boot, the first starts fail. `KeepAlive` makes launchd restart the server until the address is available.

To stop and remove the service:

```bash
sudo launchctl bootout system/com.ical-mcp
sudo rm /Library/LaunchDaemons/com.ical-mcp.plist
```

## 5. Connect clients

```json
{
  "mcpServers": {
    "ical-mcp": {
      "url": "http://<host>:<port>/mcp",
      "headers": { "Authorization": "Bearer your-generated-token" }
    }
  }
}
```

## Notes

- All calendars are read-only by default. `list_calendars` shows the ID and access of each one; put the IDs you want to change into `ICAL_MCP_WRITABLE_CALENDARS`, separated by commas.
- Every update and delete first writes the full iCal data to stderr, i.e. to `/var/log/ical-mcp.err`. That log therefore contains calendar contents.
- For iCloud, use an app-specific password. It is revoked when the main Apple Account password changes; if logins fail with `401`, create a new one at [account.apple.com](https://account.apple.com).
