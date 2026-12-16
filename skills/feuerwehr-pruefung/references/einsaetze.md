# Einsatzentwürfe

## Diktat aufnehmen

Halte den Bericht sachlich, chronologisch und in der Vergangenheit. Trenne eigene Beobachtungen von Aussagen Dritter. Übernimm ausschließlich belegte Angaben. Nenne fehlende Fakten als offene Fragen außerhalb des Berichts. Ein Diktat kann mehrere Abschnitte betreffen. Zeige dann möglichst eine gemeinsame Vorschau. Für eine reine Formulierungshilfe genügt der Text im Chat.

## Den richtigen Entwurf wählen

- **Bestehender Bericht** mit `pruefung_list_incident_drafts` suchen, mit `pruefung_get_incident_draft` lesen und bei Bedarf mit `pruefung_review_incident_draft` prüfen. Bei mehreren Treffern erst auswählen lassen. Quelle und externe Einsatz-ID als Paar (`source`, `external_incident_id`) unverändert übernehmen. Ist das Paar eindeutig bekannt und nur das Diktatwerkzeug verfügbar, den Entwurf direkt über dessen Vorschau ohne `changes` öffnen. Abgeschlossene Berichte nicht verändern.
- **Änderung eines bestehenden Entwurfs** mit `pruefung_prepare_incident_dictation` zunächst ohne `changes` öffnen. Die aktuelle Revision als `expected_revision` übernehmen. Anschließend nur die beauftragten Änderungen unter `narrative`, `crew`, `vehicle_times`, `equipment` oder `consumables` in `changes` vorschlagen. Unveränderte Abschnitte auslassen. Vor dem Ersetzen eines Verlaufs alten und neuen Text zeigen.
- **Neuer manueller Bericht** mit `pruefung_prepare_manual_incident_dictation` vorbereiten. Titel, tatsächliche ausgerückte Fahrzeuge und bekannte Details erfassen. Leere Fahrzeugliste nur nach ausdrücklicher Klärung. Bei `possible_duplicate` Treffer vorlegen. Erst wenn die Person einen eigenen, weiteren Einsatz bestätigt, mit `confirm_distinct_incident: true` erneut vorbereiten. Danach die eigentliche Vorschau bestätigen lassen.
- **Simulierter Leitstellenfall** nur bei ausdrücklich gewünschter Simulation. `pruefung_prepare_incident_start` zuerst ohne `responding_vehicle_ids` aufrufen. Bei bestehendem Entwurf den zurückgegebenen Link im verifizierten Anwendungsursprung nutzen. Alarmierte und tatsächlich ausgerückte Fahrzeuge unterscheiden. Die bestätigte Auswahl erneut vorbereiten. Bei einem bestehenden Entwurf ergänzt diese Auswahl Fahrzeuge. Für echte Leitstellen-PDFs gibt es in diesem Ablauf keinen direkten Import. Nie eine Simulation als Ersatz anlegen.

## Zuordnungen und Uhrzeiten

- Ordne Personen bei Mehrdeutigkeit erst nach Auswahl zu. Gib in jeder Crewzeile `member` und `vehicle` an. Unterscheide die Funktion (`role`) vom Sitzplatz (`seat`). Nur bei bestätigtem Einsatz ohne Fahrzeug `vehicle: null` verwenden. Einen Sitzplatz pro Fahrzeug nur einmal vergeben. Eine reine Rollenänderung behält den bisherigen Sitz im selben Fahrzeug bei. Beim Wechsel entfällt der alte Platz. Unveränderte persönliche Zeiten auslassen.
- Persönlicher Dienstbeginn und Dienstende gehören als Paar `arrival` und `departure` in die Crewzeile. Nutze lokale Berliner Zeit im Format JJJJ-MM-TTTHH:MM, auch über Mitternacht mit beiden Kalenderdaten. Prüfe den Zeitraum gegen Alarm und Ende. Gib UTC-Rückgaben für die Kontrolle in Berliner Ortszeit mit Datum wieder. Für Alarm und Ende im manuellen Entwurf Datum und Uhrzeit mit Sekunden und gültigem numerischem Berliner Offset verwenden. Für Fahrzeugzeiten das jeweils angebotene Schema beachten.
- Geräte aus dem Register und verbrauchtes Material getrennt zuordnen. Mengen und Einheiten bestätigen lassen. Bei möglicher Doppelbuchung zuerst klären. Bei Fahrzeugkorrekturen Folgen für Besatzung, Sitzplätze und Zeiten vorlegen. Keine stillschweigende Löschung oder Übertragung.

## Vorschau und Speicherung

| Anliegen | Vorschau | Speichern |
| --- | --- | --- |
| Manueller Entwurf | `pruefung_prepare_manual_incident_dictation` | `pruefung_save_manual_incident_dictation` |
| Simulierter Start | `pruefung_prepare_incident_start` | `pruefung_save_incident_start` |
| Gemeinsames Diktat | `pruefung_prepare_incident_dictation` | `pruefung_save_incident_dictation` |
| Besatzung | `pruefung_prepare_incident_crew` | `pruefung_save_incident_crew` |
| Fahrzeugzeiten | `pruefung_prepare_incident_vehicle_times` | `pruefung_save_incident_vehicle_times` |
| Geräte | `pruefung_prepare_incident_equipment` | `pruefung_save_incident_equipment` |
| Korrekturen und Entfernungen | `pruefung_prepare_incident_corrections` | `pruefung_save_incident_corrections` |
| Fahrzeug ersetzen oder entfernen | `pruefung_prepare_incident_responder_correction` | `pruefung_save_incident_responder_correction` |

Bei offenen Zuordnungen, Dubletten oder fehlender Auswahl nachfragen und neu vorbereiten. Für die Paare in der Tabelle erst bei einer vollständigen, speicherbaren Vorschau die Bestätigung einholen. Danach nur `review_token` unverändert an das zugehörige Speicherwerkzeug übergeben. Kein zusätzliches `confirmed`. Das Token nie anzeigen.

Für direkte Änderungen über `pruefung_save_incident_narrative` oder `pruefung_add_incident_consumables` die exakten Änderungen mit bisherigem Stand im Chat vorlegen und die separate Bestätigung abwarten. Die geprüfte `expected_revision` einsetzen. Nach Konflikten oder Änderungen erneut lesen und prüfen. Ein gesicherter Einsatzentwurf bleibt ein Entwurf. Abschluss und Unterschrift erfolgen außerhalb dieses Ablaufs.
