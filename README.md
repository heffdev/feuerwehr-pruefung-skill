# Feuerwehr-Prüfung · Wachendienst und Einsätze

Dieser deutschsprachige Skill hilft Freiwilligen mit der [Feuerwehr-Prüf-App](https://feuerwehr-pruefung.de). Er unterstützt unter anderem eigene Einladungen, Übungslisten, Fahrzeugreservierungen, Kleiderkammer, Wartung, Fahrten, Mängel, Geräteprüfungen und diktierte Einsatzentwürfe. Der Skill enthält Anleitungen. Den Zugang zu den Daten stellt der separat eingerichtete MCP-Connector bereit.

Im Wachendienst antwortet der Skill kurz und kollegial. Er greift die Bezeichnungen der eigenen Wache auf und nennt bei Fristen zuerst Sperren und überfällige Prüfungen. Einsatzberichte bleiben sachlich. Vor einer Bestätigung zeigt er die vollständigen Angaben und Folgen der Änderung.

## Neu in v0.9.1

„Verwirf bitte meinen aktuellen Prüfentwurf.“ Claude findet mit `pruefung_list_inspection_drafts` eigene offene, verwerfbare Entwürfe. Du musst keine ID heraussuchen. Bei mehreren Treffern fragt Claude nach, welchen du meinst. Vor dem Verwerfen zeigt Claude eine Vorschau und wartet auf dein Ja. Bei älteren Verbindungen ohne Suche kann Claude nur einen bereits eindeutig bekannten Entwurf verwenden.

## v0.9.0

„Verwirf meinen Prüfentwurf für ARM-01.“ Claude zeigt Wache, Gerät, Prüfart, Zeitpunkt und Anzahl der gespeicherten Punkte. Erst nach deiner Bestätigung verwirft Claude diesen einen Entwurf. Änderungen erfordern eine neue Vorschau.

Das setzt `pruefung_discard_inspection_draft` im verbundenen MCP-Server voraus. Du brauchst weiterhin Schreibrecht und die passende Beauftragung. Fremde Entwürfe, Entwürfe mit Unterschriftsnamen, Freigaben und eingereichte Prüfungen bleiben geschützt.

## v0.8.0

- Für eine Geräteprüfung die passende Prüfart und den Vorschlag zum Prüfaufbau aus dem verbundenen System abrufen.
- Den letzten Prüfpunkt aus den erfassten Antworten zusammenfassen. Eigene Ergänzungen erhalten und Änderungen vor der persönlichen Freigabe prüfen.
- Diese Funktionen setzen die erweiterten MCP-Werkzeuge voraus. Bei älteren Verbindungen bleibt die manuelle Erfassung verfügbar.

## Neu in v0.7.0

- Eigene Erreichbarkeit, Kontaktpflege in der Jugendfeuerwehr und wachenweite Verwaltung gezielt unterscheiden.
- Mitglieder direkt in der Kleiderkammer suchen. Größen, persönliches Soll und Ausgaben im zugewiesenen Bereich bearbeiten.
- Bei fehlenden Rechten oder einem Gruppenwechsel stoppen und den Speicherstand klar benennen.

## Bisherige Funktionen

- Geräte suchen, auf Fahrzeuge verlasten, Sitzpläne pflegen und Wartungen, Reparaturen sowie Begehungen dokumentieren.
- Eigene Kontakte ändern, Ausbildungsnachweise korrigieren, Standortstunden und Fristen prüfen.
- Kleiderausgaben bündeln, Bedarf prüfen und Teillieferungen erfassen.
- Jahresberichte vergleichen, Hilfe durchsuchen und geschützte Links zu Originaldokumenten und Datenübernahme öffnen.

Die neuen Abläufe sind zuerst in Preprod verfügbar. Nur die benötigten Aufgaben neu freigeben. Die App prüft Wache, Funktion, Gruppe und Datensatz bei jedem Vorgang. Eine Vorschau erfordert vor dem Speichern eine eigene Bestätigung. Prüfungsfreigabe, Versand, Import und Wiederherstellung bleiben in der App.

## Fahrzeug reservieren

„Reserviere den MTW am 18.12.2026 von 18 bis 21 Uhr für den Übungsdienst.“ Der Skill prüft die Belegung, zeigt die Buchung und wartet auf deine Bestätigung. Eine Einladung blockiert kein Fahrzeug. Für Buchungen in Preprod brauchst du die Adminrolle der Wache, Schreibzugriff und die OAuth-Freigabe „Fahrzeuge reservieren“ (`pruefung.bookings.manage`). Bestehende Verbindungen bei Bedarf neu autorisieren. Ein Skill-Update erweitert keine Rechte.

## In Claude installieren

1. Lade das [Claude-Plugin als ZIP](https://github.com/heffdev/feuerwehr-pruefung-skill/releases/latest/download/feuerwehr-pruefung-claude-plugin.zip) herunter. Lass die Datei gepackt.
2. Öffne [Plugins](https://claude.ai/plugins) und wähle **Add → Upload plugin**. Lade das ZIP hoch und aktiviere den Eintrag. Falls deine Oberfläche **Customize → Skills** zeigt, verwende stattdessen das [portable Skill-ZIP](https://github.com/heffdev/feuerwehr-pruefung-skill/releases/latest/download/feuerwehr-pruefung-skill.zip) unter **+ → Create skill → Upload a skill**. Installiere nur eine Variante.
3. Aktiviere in einem neuen Chat den Skill und den gewünschten Connector. Verwende für Tests ausschließlich Preprod mit dafür vorgesehenen Testdaten. Ein bereits verbundener Zugang kann weiterverwendet werden, sofern die benötigten Werkzeuge angeboten werden.

[Claude-Anleitung zur Installation](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Releases und Prüfsummen](https://github.com/heffdev/feuerwehr-pruefung-skill/releases)

## Codex und andere Agenten

Installiere den vollständigen Ordner `feuerwehr-pruefung/` aus dem portablen ZIP mit `SKILL.md` und allen Dateien unter `references/` über die Skill-Funktion deines Clients. Der Quellordner im Repository ist [skills/feuerwehr-pruefung](skills/feuerwehr-pruefung). Richte die MCP-Verbindung separat ein.

## Verbindung und Rechte

| Umgebung | MCP-Adresse |
| --- | --- |
| Preprod | `https://pp.feuerwehr-pruefung.de/mcp` |
| Anwendung | `https://feuerwehr-pruefung.de/mcp` |

Verwende einen Web-Connector mit OAuth, automatischer Client-Registrierung und PKCE. Melde dich auf der Seite der gewünschten Umgebung an. Wähle nur die benötigten Berechtigungen. Die verfügbaren Werkzeuge können sich je nach Umgebung, freigegebenen Rechten und Servereinstellungen unterscheiden. Die neuen Wachenaufgaben werden zuerst auf Preprod angeboten.

- Eigene Einladungen erfordern **Meine Termine**, Zu- oder Absagen zusätzlich **Meine Antworten**. Das Konto muss mit dem eigenen aktiven Mitglied verknüpft sein.
- Bei neuen Aufgaben zuerst prüfen, welche Werkzeuge in dieser Verbindung verfügbar sind. Fehlende OAuth-Rechte erfordern eine neue Zustimmung. Wenn die gewünschten Rechte bei der Anmeldung fehlen, kann eine neue Registrierung der Verbindung nötig sein.
- Der Skill vergibt keine Rollen oder Qualifikationen. Die Anwendung prüft Wache, Zuständigkeit und konkrete Datensätze. Geräteprüfungen bestätigt die prüfende Person selbst in der Anwendung.

## Ausprobieren

> Nutze nur Preprod. Welche Aufgaben darf ich an meiner Wache erledigen? Bitte nur lesen.

> Zeig mir meine nächste Übung und bereite eine Zusage vor.

> Welche Fahrzeuge und Geräte sind in den nächsten 30 Tagen fällig?

> Öffne meinen Einsatzentwurf und zeige mir vor dem Speichern die Änderungen aus meinem Diktat.

Kontrolliere bei Änderungen die Wache, die betroffenen Personen, Zeiten und Folgen. Bestätige erst nach der Vorschau in einer eigenen Nachricht. Rundmails bleiben Entwürfe. Der Skill schließt keine Einsatzberichte ab und importiert keine Leitstellen-PDFs. Übermittle nur erforderliche Daten und prüfe die Datenschutz- und Aufbewahrungseinstellungen deines Clients.

## Pakete prüfen und bauen

Mit Python ab 3.10 ohne zusätzliche Pakete im Repository ausführen.

```console
python scripts/build_skill.py
```

Der Build erzeugt beide ZIP-Dateien und `dist/SHA256SUMS`. Die Pakete enthalten nur die freigegebenen Anleitungen und die MIT-Lizenz, beim Claude-Plugin zusätzlich das Manifest. Sie enthalten keine Zugangsdaten, MCP-Konfiguration, Hooks oder ausführbaren Skripte. [Testszenarien](evals/scenarios.md) verwenden erfundene Daten. Paketprüfungen allein belegen keinen erfolgreichen Zugriff im jeweiligen Client.

## Lizenz

Die [MIT-Lizenz](LICENSE) gilt für die Inhalte dieses Repositorys. Anwendung, Marken, Dienstdaten und externe Regelwerke sind davon ausgenommen. Melde Fehler ohne personenbezogene Daten, Passwörter oder Tokens.
