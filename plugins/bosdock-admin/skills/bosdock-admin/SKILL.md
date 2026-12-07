---
name: bosdock-admin
description: Struktur einer BOSdock-Instanz (Klassen, Attribute, Domains, Lookups, Rollen, Rechte, Menü, Prozesse, Regeln, Konfiguration) über den Admin-MCP lesen und mit Plan und Bestätigung ändern.
---

# BOSdock Admin-MCP

Der Server `bosdock-admin` zeigt auf `<Instanz>/mcp/admin`. Er ist nur für Benutzer mit Admin-Recht offen (sonst 403) und hat genau die Rechte der Admin-API. Er liefert keine Kartendaten, Benutzer, Tokens oder Passwörter; danach nicht suchen, dafür gibt es `bosdock-daten`.

## Grundregel: lesen, planen, zeigen, bestätigen

1. **Immer erst lesen:** `list_<art>` und `get_<art>` für das, was sich ändern soll (und für Abhängiges), dazu bei Bedarf `get_configuration`, `get_settings`, `list_packages`.
2. **Dann `plan_change`:** `tool` (z. B. `save_class`, `delete_attribute`) und `arguments` wie für den echten Aufruf. Der Plan ändert nichts und nennt Aktion (`anlegen`, `aendern`, `loeschen`, `keine`), Feldänderungen mit Alt- und Neuwert, `datenverlust` (mit `grund` und `anzahl`) und `blockiert`.
3. **Plan dem Menschen zeigen** (verständlich, mit Altwert/Neuwert und Datenverlust) und auf ausdrückliche Zustimmung warten.
4. **Erst dann** `save_*` bzw. `delete_*` mit `confirm: true`. Ohne `confirm` geschieht nichts. Nie `confirm: true` ohne vorherige Zustimmung für genau diese Änderung.

## Datenverlust

Hängen Daten an einer Änderung (Karten, Werte, Referenzen), meldet die Admin-API 409 `datenverlust` mit `grund` und `anzahl`. Das ist Absicht. Nicht umgehen: weder mit `force: true` auf eigene Faust noch durch Umwege (leeren, umbenennen, anderes Werkzeug). `force: true` (nur zusammen mit `confirm: true`) setzt man nur, wenn der Mensch den Verlust nach Nennung von Grund und Anzahl ausdrücklich bestätigt hat. Andere 409 (z. B. „noch verwendet“) erst beheben, nicht übergehen.

## Werkzeuge

- Je Art `list_<art>`, `get_<art>`, `save_<art>` (anlegen oder ändern, ersetzt alle Felder, `data` = Felder wie in der Admin-API), `delete_<art>`.
- Arten: `class`, `attribute`, `attribute_group`, `unique_constraint`, `lookup_type`, `lookup_value`, `domain`, `domain_attribute`, `network_zone`, `zone_right`, `role`, `grant`, `menu_item`, `tile`, `template`, `report`, `script`, `process`, `process_task`, `rule`, `schedule`, `http_target`.
- Schlüssel: `name` des Objekts, bei untergeordneten Arten zusätzlich das Elternobjekt (`class_name`, `lookup_type`, `domain`, `zone`, `role`, `process`); bei `grant` zusätzlich `class_name`.
- Einzelobjekte: `get_configuration`, `save_configuration`, `get_settings`, `save_settings`; dazu `list_packages` (Fachpakete).
- `plan_change` plant nur `save_*` und `delete_*`.

## Schicht und Pakete

Neue Objekte landen in der Schicht `kunde`, im Fachpaket `eigene` oder dem mit `fachpaket` genannten (unbekanntes Paket: 400; vorhandene Namen mit `list_packages` prüfen). Objekte eines Fachpakets lassen sich nur als Kunde überschreiben (sonst 409). Admin-Schreiben hängt nicht am Schalter für das Schreiben von Karten.

## Arbeitsweise

- Namen, Typen und Lookups nie raten: vorhandene Objekte lesen und deren Form übernehmen.
- Eine Änderung nach der anderen planen und bestätigen lassen; bei Abhängigkeiten in sinnvoller Reihenfolge (erst Klasse, dann Attribute, dann Rechte).
- Fehlermeldungen der API wörtlich wiedergeben.
- Änderungen sind im Audit als „über Admin-MCP“ gekennzeichnet.
- Zugangsdaten und Tokens nie ausgeben oder speichern.
