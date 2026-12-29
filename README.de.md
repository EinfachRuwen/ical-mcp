<p align="center"><a href="README.md">English</a> · <b>Deutsch</b></p>

<p align="center">
  <img src="assets/logo.svg" alt="Logo von ical-mcp" width="96" height="96">
</p>

<h1 align="center">ical-mcp</h1>

<p align="center"><b>MCP-Server für Apple Kalender und CalDAV-Anbieter.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/EinfachRuwen/ical-mcp?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/github/languages/top/EinfachRuwen/ical-mcp?style=flat-square" alt="Top language">
  <a href="https://github.com/EinfachRuwen/ical-mcp/commits"><img src="https://img.shields.io/github/last-commit/EinfachRuwen/ical-mcp?style=flat-square" alt="Last commit"></a>
  <a href="https://github.com/EinfachRuwen/ical-mcp/actions/workflows/docker.yml"><img src="https://img.shields.io/github/actions/workflow/status/EinfachRuwen/ical-mcp/docker.yml?style=flat-square&label=docker" alt="Docker status"></a>
</p>

Funktioniert mit iCloud, Fastmail, Nextcloud und jedem CalDAV-kompatiblen Kalender. Kein macOS nötig: Der Server läuft ohne Oberfläche überall, auch in Docker auf dem Raspberry Pi.

## Funktionen

| Funktion | Details |
|---|---|
| 📅 **Termine voll im Griff** | Termine auflisten, anlegen, ändern (nur geänderte Felder) und löschen, Frei/Belegt für einen Zeitraum abfragen |
| 🕐 **Richtige Zeitzonen** | Termine werden mit echter `TZID` (z. B. `Europe/Berlin`) statt als rohe UTC-Zeit gespeichert, damit Apple Kalender die richtige Zeitzone anzeigt |
| 🔒 **Standardmäßig nur lesen** | Schreiben ist nur in den Kalendern erlaubt, die du freigibst |
| 🔑 **Token-Schutz** | Ist `ICAL_MCP_API_KEY` gesetzt, lehnt der HTTP-Transport jede Anfrage ohne dieses Bearer-Token ab |
| 🧯 **Sicherheitsnetze** | ETag-Prüfung gegen gleichzeitige Änderungen, Sicherung der kompletten iCal-Daten im Log vor jedem Ändern oder Löschen, verständliche Fehlermeldungen |
| 🐳 **Docker** | Images für AMD64 und ARM64 (Raspberry Pi) unter `ghcr.io/einfachruwen/ical-mcp` |

## Werkzeuge

| Werkzeug | Beschreibung |
|---|---|
| `list_calendars` | Alle Kalender, jeweils mit Lese- oder Schreibzugriff |
| `get_events` | Termine in einem Zeitraum |
| `create_event` | Termin anlegen |
| `update_event` | Termin ändern (nur die geänderten Felder) |
| `delete_event` | Termin löschen |
| `get_freebusy` | Frei/Belegt für einen Zeitraum |

## Schnellstart

```bash
# dieses Repository direkt mit uv starten
uvx --from git+https://github.com/EinfachRuwen/ical-mcp ical-mcp

# oder aus einem lokalen Klon
uv sync
uv run ical-mcp
```

## Konfiguration

Diese Umgebungsvariablen setzen (eine kommentierte Vorlage liegt in [`.env.example`](.env.example)):

| Variable | Pflicht | Beschreibung |
|---|---|---|
| `ICAL_MCP_URL` | ja | URL des CalDAV-Servers, z. B. `https://caldav.icloud.com` |
| `ICAL_MCP_USERNAME` | ja | Deine E-Mail-Adresse oder Konto-ID |
| `ICAL_MCP_PASSWORD` | ja | Passwort oder app-spezifisches Passwort |
| `ICAL_MCP_TIMEZONE` | empfohlen | Deine IANA-Zeitzone, z. B. `Europe/Berlin`. Standard: `UTC` |
| `ICAL_MCP_WRITABLE_CALENDARS` | nein | Kalender mit Schreibzugriff: `home`, `home,Work` oder `*` für alle |
| `ICAL_MCP_API_KEY` | für HTTP | Bearer-Token für den HTTP-Transport |

<details>
<summary><b>iCloud einrichten</b></summary>

1. [account.apple.com](https://account.apple.com) öffnen → Anmeldung und Sicherheit → App-spezifische Passwörter.
2. Ein neues Passwort erstellen (z. B. „ical-mcp“ nennen).
3. `ICAL_MCP_URL=https://caldav.icloud.com` setzen.
4. `ICAL_MCP_USERNAME` auf die E-Mail-Adresse deiner Apple-ID und `ICAL_MCP_PASSWORD` auf das app-spezifische Passwort setzen.

</details>

## Client verbinden

<details open>
<summary><b>Lokal (stdio), z. B. Claude Code oder Claude Desktop</b></summary>

```json
{
  "mcpServers": {
    "ical-mcp": {
      "command": "uvx",
      "args": ["--from", "git+https://github.com/EinfachRuwen/ical-mcp", "ical-mcp"],
      "env": {
        "ICAL_MCP_URL": "https://caldav.icloud.com",
        "ICAL_MCP_USERNAME": "deine@icloud.com",
        "ICAL_MCP_PASSWORD": "xxxx-xxxx-xxxx-xxxx",
        "ICAL_MCP_TIMEZONE": "Europe/Berlin",
        "ICAL_MCP_WRITABLE_CALENDARS": "deine-kalender-id"
      }
    }
  }
}
```

</details>

<details>
<summary><b>Entfernt (HTTP mit Token)</b></summary>

```bash
uv run ical-mcp --transport http --host 0.0.0.0 --port 8093   # Standard: 127.0.0.1:8093
```

```json
{
  "mcpServers": {
    "ical-mcp": {
      "url": "https://deine-domain.example.com/mcp",
      "headers": { "Authorization": "Bearer dein-erzeugtes-token" }
    }
  }
}
```

</details>

> [!WARNING]
> Ist der HTTP-Transport von außen erreichbar (z. B. über Cloudflare Tunnel), **immer `ICAL_MCP_API_KEY` setzen**. Ohne Token kann jeder, der die URL kennt, deinen Kalender lesen und ändern. Ein Token erzeugst du mit `openssl rand -hex 32`.

## Mit Docker selbst hosten

```yaml
services:
  ical-mcp:
    image: ghcr.io/einfachruwen/ical-mcp:latest
    container_name: ical-mcp
    ports:
      - "8093:8093"
    environment:
      ICAL_MCP_URL: "https://caldav.icloud.com"
      ICAL_MCP_USERNAME: "deine@icloud.com"
      ICAL_MCP_PASSWORD: "xxxx-xxxx-xxxx-xxxx"
      ICAL_MCP_TIMEZONE: "Europe/Berlin"
      ICAL_MCP_WRITABLE_CALENDARS: "*"
      ICAL_MCP_API_KEY: "dein-sicheres-token"
    restart: unless-stopped
```

Danach `docker compose up -d`. Das Image wird bei jedem Push auf `main` neu gebaut.

## Technik

Python 3.10+ · FastMCP · httpx · Starlette / Uvicorn · Docker

## Herkunft

Ursprünglich von Matthew Aberham entwickelt, seit 2026 unabhängig weitergeführt von Ruwen Hohnholz. Einzelheiten stehen in [NOTICE](NOTICE).

## Lizenz

MIT, siehe [LICENSE](LICENSE) und [NOTICE](NOTICE).

---

<p align="center"><sub>Gefällt's dir? Du kannst mich <a href="https://ko-fi.com/ruwig">auf Ko-fi unterstützen</a> ☕</sub></p>
