# lanis

Zugriff auf das **[Schulportal Hessen (Lanis)](https://start.schulportal.hessen.de/)** aus dem
Terminal und aus KI-Assistenten: Vertretungsplan, Stundenplan, Kalender, Hausaufgaben,
Nachrichten, Dateien und mehr.

Das Image enthält die Kommandozeile `lanis` und den MCP-Server für KI-Assistenten wie Claude.
lanis liest nur, es verändert keine Daten im Schulportal.

> Inoffizielles Community-Projekt. Nicht mit dem Land Hessen oder dem Schulportal Hessen
> verbunden, nicht von ihnen unterstützt oder autorisiert.

- Quellcode und vollständige Dokumentation: [github.com/udondan/lanis](https://github.com/udondan/lanis)
- Python-Paket mit SDK: [pylanis auf PyPI](https://pypi.org/project/pylanis/)
- MCP Registry: `io.github.udondan/lanis` in der [MCP Registry](https://registry.modelcontextprotocol.io/)

## Schnellstart

Die Schul-ID deiner Schule findest du ohne Anmeldung:

```bash
docker run --rm udondan/lanis --format markdown schools | grep -i "musterstadt"
```

Das Image führt den Befehl `lanis` aus. `-e NAME` ohne Wert übernimmt die Variable aus deiner
Shell:

```bash
docker run --rm -e LANIS_SCHOOL_ID -e LANIS_USERNAME -e LANIS_PASSWORD udondan/lanis substitutions
```

Ohne Argument startet das Image den MCP-Server (stdio).

## Anmeldung

Die Zugangsdaten kommen aus Umgebungsvariablen. Es gibt drei Arten, sich anzumelden:

| Art                                 | Umgebungsvariablen                                                           |
| ----------------------------------- | ---------------------------------------------------------------------------- |
| Benutzername & Passwort (empfohlen) | `LANIS_SCHOOL_ID`, `LANIS_USERNAME`, `LANIS_PASSWORD`                        |
| Schule nach Name & Stadt            | `LANIS_SCHOOL_NAME`, `LANIS_SCHOOL_CITY`, `LANIS_USERNAME`, `LANIS_PASSWORD` |
| Session-Cookie (kein Passwort)      | `LANIS_SCHOOL_ID`, `LANIS_SESSION_ID`                                        |

Mit Benutzername und Passwort meldet sich lanis automatisch neu an, wenn die Session abläuft.
Ein Session-Cookie läuft irgendwann ab und muss dann ersetzt werden.

`LANIS_DATA_DIR` (optional) speichert die Session in `session.json` in diesem Verzeichnis,
sodass nach einem Neustart keine neue Anmeldung nötig ist. Im Image gehört `/data` dem
unprivilegierten Benutzer, dort kann ein Volume eingehängt werden.

## Kommandozeile

Mit einem Volume für die Session und einem Alias verhält sich das Image wie ein installiertes
`lanis`:

```bash
alias lanis='docker run --rm -e LANIS_SCHOOL_ID -e LANIS_USERNAME -e LANIS_PASSWORD -e LANIS_DATA_DIR=/data -v lanis-data:/data udondan/lanis'

lanis --format markdown tasks
lanis calendar --start 2026-11-01 --end 2026-11-30
```

Die Ausgabe ist JSON, mit `--format markdown` lesbarer Text. `lanis --help` und
`lanis <befehl> --help` zeigen alle Optionen. Fehler werden als `Error: …` auf stderr
ausgegeben, der Befehl endet dann mit Exit-Code 1.

## Verfügbare Daten

Kommandozeile und MCP-Server bieten dieselben Daten:

| Daten                               | Kommandozeile (`lanis`)            | MCP-Tool                                       |
| ----------------------------------- | ---------------------------------- | ---------------------------------------------- |
| Schulen mit ID (ohne Anmeldung)     | `schools`                          | `get_schools`                                  |
| Vertretungsplan                     | `substitutions`                    | `get_substitution_plan`                        |
| Stundenplan                         | `timetable`                        | `get_timetable`                                |
| Lerngruppen/Kurse                   | `learning-groups`                  | `get_learning_groups`                          |
| Kalender für einen Zeitraum         | `calendar --start … --end …`       | `get_calendar`                                 |
| Kalender des aktuellen Monats       | `calendar`                         | `get_calendar_of_month`                        |
| Aufgaben aus „Mein Unterricht"      | `tasks`                            | `get_tasks`                                    |
| Nachrichten                         | `conversations [--number N]`       | `get_conversations`                            |
| Dateispeicher                       | `files [--folder ID]`              | `get_file_storage`                             |
| Dateiverteilung                     | `file-distribution`                | `get_file_distribution`                        |
| Aktive Wahlen                       | `votes`                            | `get_votes`                                    |
| App-Kacheln und Ordner im Dashboard | `apps`, `folders`                  | `get_apps`, `get_folders`                      |
| Unterstützte Apps der Schule        | `available-apps`, `check-app NAME` | `get_available_apps`, `check_app_availability` |

Mit `--responsible` (Kommandozeile) bzw. `include_responsible` (MCP) enthalten
Kalendertermine die verantwortliche Person; das braucht pro Termin eine zusätzliche Anfrage.
`--number -1` lädt alle Nachrichten und belastet den Lanis-Server stark.

## MCP-Server

Eintrag für Claude Desktop. `-e NAME` ohne Wert reicht die Variable aus `env` an den
Container weiter:

```json
{
  "mcpServers": {
    "lanis": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "-e", "LANIS_SCHOOL_ID", "-e", "LANIS_USERNAME", "-e", "LANIS_PASSWORD", "udondan/lanis"],
      "env": {
        "LANIS_SCHOOL_ID": "1234",
        "LANIS_USERNAME": "vorname.nachname",
        "LANIS_PASSWORD": "dein-passwort"
      }
    }
  }
}
```

Die meisten Tools haben einen Parameter `response_format`: `markdown` (Standard) oder `json`.
Antworten sind auf 25.000 Zeichen begrenzt, längere Ergebnisse werden gekürzt.

### Docker MCP Toolkit

Mit dem [Docker MCP Toolkit](https://docs.docker.com/ai/mcp-catalog-and-toolkit/toolkit/)
liegen die Zugangsdaten als Secrets in Docker Desktop statt im Klartext in der
Client-Konfiguration:

```bash
mkdir -p ~/.docker/mcp/catalogs
curl -fsSL https://raw.githubusercontent.com/udondan/lanis/main/docker-mcp.yml -o ~/.docker/mcp/catalogs/lanis.yml
docker mcp profile create --name lanis --id lanis --server "file://$HOME/.docker/mcp/catalogs/lanis.yml"

docker mcp secret set lanis.school_id=1234
docker mcp secret set lanis.username=vorname.nachname
docker mcp secret set lanis.password=dein-passwort

docker mcp client connect claude-desktop --profile lanis
```

`docker mcp gateway run --profile lanis --dry-run --verbose` prüft die Einrichtung. Am Ende
sollte `lanis: (15 tools)` stehen. Details im
[README](https://github.com/udondan/lanis#docker-mcp-toolkit).

## Tags

- `latest`: neuestes Release
- `X.Y.Z`: genau diese Version
- `X.Y`, `X`: neuestes Release dieser Minor- bzw. Major-Version

Plattformen: `linux/amd64` und `linux/arm64`.

## Signatur

Die Images sind mit [cosign](https://github.com/sigstore/cosign) signiert, über den
Release-Workflow auf GitHub:

```bash
cosign verify udondan/lanis:latest \
  --certificate-identity-regexp '^https://github\.com/udondan/(py)?lanis/\.github/workflows/publish\.yml@refs/(tags/v[0-9]+\.[0-9]+\.[0-9]+|heads/main)$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Jedes Image enthält außerdem SBOM und Provenance-Attestierungen.

## Sicherheit

Der Container läuft als unprivilegierter Benutzer (UID 10001). Das Image basiert auf dem
offiziellen Python-Image für Alpine, ohne pip. Sicherheitslücken bitte wie in
[SECURITY.md](https://github.com/udondan/lanis/blob/main/SECURITY.md) beschrieben melden.

## Lizenz

[MIT](https://github.com/udondan/lanis/blob/main/LICENSE). Teile basieren auf
[LanisAPI](https://github.com/lanis-mobile/LanisAPI) 0.4.1 von Dacjan Gapinski (MIT).
Schulportal Hessen und LANIS sind Angebote des Landes Hessen; die Namen werden nur zur
Beschreibung der Kompatibilität verwendet. Die Nutzung erfolgt auf eigenes Risiko.
