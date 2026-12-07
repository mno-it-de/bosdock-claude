---
name: bosdock-daten
description: Daten einer BOSdock-Instanz über den Daten-MCP lesen und, wenn freigeschaltet, ändern. Verwenden bei Fragen zu Karten, Klassen, Prozessen, Aufgaben, Lookups und Reports in BOSdock.
---

# BOSdock Daten-MCP

Der Server `bosdock-daten` zeigt auf `<Instanz>/mcp`. Jeder Aufruf hat genau die Rechte des angemeldeten Benutzers wie in App und API. Es gibt kein eigenes Rechtemanagement. Was der Benutzer nicht sehen darf, fehlt in den Antworten oder liefert einen Fehler. Das ist richtig und wird nicht umgangen.

## Vorgehen

1. Zuerst orientieren: `whoami` (Benutzer, Rollen, Rechte), `list_classes` (lesbare Klassen mit Rechten).
2. Vor dem ersten Zugriff auf eine Klasse `get_class_schema` mit `class_name`: Attribute, Typ, Pflicht, Lookup, Ziel. Attributnamen und Lookup-Typen nie raten.
3. Karten mit `search_cards` suchen, mit `get_card` einzeln lesen. Auswahllisten stehen in `list_lookup_types` und `list_lookup_values`.
4. Antworten kurz und fachlich zusammenfassen; Ids und Codes nennen, wenn der Benutzer sie braucht.

## Werkzeuge (lesen)

- `whoami`, `list_classes`, `get_class_schema`
- `search_cards` (`class_name`; optional `filter`, `sort`, `limit`, `start`), `get_card` (`class_name`, `card_id`)
- `get_card_relations`, `get_card_history` (wer änderte was; `_via` = `mcp` bei Änderungen über MCP)
- `list_domains` (optional `class_name`), `get_domain`, `list_domain_relations`
- `list_lookup_types`, `list_lookup_values`, `list_roles`
- `list_processes`, `get_process` (Attribute, Startaktivitäten mit Schritten und Formularen), `list_process_instances`, `list_process_activities`
- `list_tasks`: offene Aufgaben des Benutzers
- `list_reports`, `run_report` (`code`, `extension` pdf, html oder csv, `parameters`; Inhalt kommt Base64 bzw. als Text)

## Filter

`filter` ist ein Objekt wie in der REST-API:

```json
{"attribute": {"and": [{"simple": {"attribute": "Mangelstatus", "operator": "equal", "value": ["offen"]}}]}, "query": "Freitext"}
```

- Operatoren: `equal`, `notequal`, `in`, `contain`, `notcontain`, `begin`, `end`, `isnull`, `isnotnull`, `greater`, `less`, `between`.
- Bei Lookups darf der Wert die Id oder der Code sein.
- `query` ist eine Volltextsuche über Code, Beschreibung und Textfelder.
- `sort`: `[{"property": "Code", "direction": "DESC"}]`. Systemfelder zum Sortieren: `angelegt_am`, `geaendert_am`, `geaendert_von`; bei Prozessinstanzen zusätzlich `gestartet_am`, `beendet_am`, `status`. Die CMDBuild-Namen (`_beginDate` u. a.) gibt es hier nicht.
- Ein Filter auf ein Attribut, das der Benutzer nicht sehen darf, verhält sich wie ein unbekanntes Attribut (Fehler 400).
- Bei Superklassen enthalten die Treffer die Karten der Unterklassen. Große Mengen mit `limit` und `start` seitenweise holen.

## Schreiben

`create_card`, `update_card` und `delete_card` gibt es nur, wenn der Betreiber das Schreiben an der Instanz freigeschaltet hat. Fehlen sie in der Werkzeugliste, ist die Instanz schreibgeschützt; das nicht umgehen.

- Vor jeder Änderung die Karte mit `get_card` lesen und dem Benutzer sagen, was sich ändert. Löschen und Massenänderungen nur nach ausdrücklicher Zustimmung.
- `update_card` ändert nur die genannten Attribute. Pflichtfelder und Lookup-Werte vorher mit `get_class_schema` bzw. `list_lookup_values` prüfen.
- Fehler (403, 400, 404) haben dieselbe Meldung wie in der App. Meldung wiedergeben, nicht mit anderen Mitteln umgehen.
- Änderungen sind in der Historie der Karte als „über MCP“ gekennzeichnet.

## Grenzen

Dieses Werkzeug ändert keine Struktur (Klassen, Attribute, Rechte). Dafür gibt es das Plugin `bosdock-admin`. Zugangsdaten und Tokens nie ausgeben oder speichern.
