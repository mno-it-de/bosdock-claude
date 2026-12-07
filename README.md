# BOSdock für Claude

Claude-Plugins für BOSdock: Daten-MCP (`<Instanz>/mcp`) und Admin-MCP (`<Instanz>/mcp/admin`) einer Instanz, je mit einem Skill, der den richtigen Umgang mit den Werkzeugen erklärt.

| Plugin | Server | Inhalt |
|---|---|---|
| `bosdock-daten` | `<Instanz>/mcp` | Klassen, Karten, Prozesse, Aufgaben, Lookups, Reports lesen; Karten schreiben, wenn freigeschaltet |
| `bosdock-admin` | `<Instanz>/mcp/admin` | Struktur lesen und ändern: erst `plan_change`, Änderung nur mit Bestätigung |

## Voraussetzungen auf der Instanz

- Daten-MCP an (Chart `mcp.enabled`, Vorgabe an). Karten schreiben nur mit `mcp.write` (Vorgabe aus).
- Admin-MCP an (Chart `mcp.admin.enabled`, Vorgabe aus). Das Konto braucht das Admin-Recht.
- Ein Zugriffstoken `bdk_…` des Kontos. Der Server hat genau die Rechte dieses Benutzers.

## Claude Code

```bash
claude plugin marketplace add mno-it-de/bosdock-claude
claude plugin install bosdock-daten@bosdock
claude plugin install bosdock-admin@bosdock
```

Beim Aktivieren fragt Claude Code nach der Adresse der Instanz (z. B. `https://bosdock.example.org`, ohne Pfad) und nach dem Zugriffstoken. Das Token wird im Schlüsselspeicher abgelegt, nicht im Repo oder in den Einstellungen. Die Skills heißen `/bosdock-daten:bosdock-daten` und `/bosdock-admin:bosdock-admin` und laden sich bei passenden Fragen selbst.

### Anmeldung über OIDC statt Token

Instanzen mit OIDC liefern unter `/.well-known/oauth-protected-resource` die Metadaten für OAuth. Wer sich so anmelden will, schaltet den Server des Plugins unter `/mcp` ab und bindet die Instanz ohne Authorization-Kopf ein; der Skill bleibt wirksam:

```bash
claude mcp add --transport http bosdock-daten https://bosdock.example.org/mcp
```

Dann in `/mcp` anmelden. Ob das klappt, hängt vom OIDC-Anbieter ab (Dynamic Client Registration bzw. vorregistrierter Client, siehe Claude-Code-Doku „MCP“).

## claude.ai und Claude Desktop

- Connector selbst anlegen (Einstellungen, Connectors, eigener Connector): URL `https://bosdock.example.org/mcp` bzw. `…/mcp/admin`. Anmeldung über OAuth, wenn die Instanz OIDC hat.
- Skills: `plugins/bosdock-daten/skills/bosdock-daten/` und `plugins/bosdock-admin/skills/bosdock-admin/` jeweils als ZIP (Ordner `bosdock-daten` bzw. `bosdock-admin` mit `SKILL.md` an der Wurzel des Ordners) unter Einstellungen, Fähigkeiten hochladen.

## Sicherheit

Der Admin-MCP ändert die Struktur der Instanz. Der Skill verlangt Plan, Zustimmung des Menschen und `confirm: true`; Datenverlust (409) wird nie umgangen. Tokens nie in Chats, Repos oder Tickets einfügen.

## Lizenz

MIT, siehe `LICENSE`.
