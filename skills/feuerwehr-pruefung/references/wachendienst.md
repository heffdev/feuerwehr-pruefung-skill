# Wachendienst

## Termine und Anwesenheit

- **„Wann ist meine nächste Übung?“** Mit `pruefung_my_agenda` die Einladungen der angemeldeten Person abrufen. Den nächsten passenden, noch bevorstehenden Termin auswählen. Bei gleich plausiblen Treffern Datum, Uhrzeit und Titel zur Wahl stellen. `all_time_attendance` gilt für die gesamte Historie. Aus einer Einladung oder Antwort folgt keine Teilnahme.
- **„Sag für Freitag zu.“** Nur für das eigene verknüpfte aktive Mitglied. `can_reply` beachten. Für `my_reply` die genaue Kombination aus `kind` (event oder training), `id` und `reply` (yes oder no) verwenden. Auch bei gleichen IDs die Art beibehalten. Bei passender bestehender Antwort genügt ein Hinweis. Familienfreigaben bleiben in der App.
- **Veranstaltungen** mit `pruefung_list_events` suchen. Für `event` über `pruefung_event_groups` den zulässigen Kreis prüfen. Titel, Anfang, Ende, optional Ort und Art erfassen. Ohne `group_id` ist die ganze Wache angesprochen. Nur bei eindeutigem Auftrag und entsprechender Berechtigung wählen.
- **Veranstaltungsteilnahme** mit `pruefung_event_roll` ohne ID auf begonnene Veranstaltungen eingrenzen, dann mit ID die berechtigte Liste lesen. Für `event_attendance` nur ausdrücklich genannte Personen mit `member` und `present` eintragen. Bei Anwesenheit bleiben ausgelassene Zeiten erhalten. Abwesenheit entfernt Zeiten. „Nur Eva war da“ bei ungeklärtem Umfang nicht als Sammelabsage für alle anderen auslegen.
- **Übung planen** mit `pruefung_drill_calendar` Termine und Gruppen prüfen. Für `drill` den passenden angebotenen Ausbildungscode, Beginn, Dauer in Minuten und gegebenenfalls Gruppe, Thema und Leitung nutzen. Keine pauschale Auswahl für die ganze Wache.
- **Geplante Übung abschließen** mit `pruefung_open_drills` finden. Für `drill_attendance` den tatsächlichen Anbieter oder Ausbilder und die **vollständige** Teilnehmerliste bestätigen lassen. Die Buchung schließt die Teilnahmeerfassung für diesen Termin ab. Bei einer Teilliste nicht abschließen.
- **Eigenständiger Ausbildungsnachweis ohne Termin** ist ein separater Ablauf. Nur bei eindeutigem Auftrag `pruefung_prepare_training_attendance` mit Kurs, Datum, Anbieter und Teilnehmenden verwenden. Zuordnungen klären und vollständige Vorschau zeigen. Erst nach Bestätigung `pruefung_save_training_attendance` nur mit `review_token` aufrufen. Keinen Ersatznachweis anlegen, um eine fehlende Terminberechtigung zu umgehen.

Zeiten für Wachenaufgaben in Europe/Berlin verwenden. Relative Tage auf das aktuelle Berliner Datum beziehen. Für Zeitfenster `from` als JJJJ-MM-TT und `days` als Anzahl Kalendertage übergeben. `until_exclusive` gehört nicht mehr dazu. Für persönliche Zeiten `arrival` und `departure` zusammen als lokale `YYYY-MM-DDTHH:MM` mit dem tatsächlichen Datum angeben. Bei Zeitumstellung oder Tageswechsel Unklarheiten klären. Bei den beiden terminbezogenen Anwesenheitslisten und bei Fahrern den genauen Anzeigenamen oder eine bestätigte `#ID` verwenden. Bei Namensgleichheit nicht raten.

## Weitere Aufgaben

- **Fahrtenbuch** mit `pruefung_trip_vehicles` das Fahrzeug zuordnen. Für `trip` die abgeschlossene Fahrt mit Fahrer, Zweck, Ziel, Abfahrt und Rückkehr sowie beiden Kilometerständen prüfen. Eine Reservierung belegt keine Fahrt. `pruefung_trip_log` zeigt Zeiten und Kilometer, `pruefung_vehicle_bookings` Reservierungen und Werkstattblöcke.
- **Mängel** mit `pruefung_service_queue` offene Fälle und Wartungen prüfen. Die Seitennavigation betrifft die Mängel. Für `defect` Geräte-ID, bestätigte Schwere und Beschreibung verwenden. Kennung gegenprüfen. Bei kritischer Meldung vor Bestätigung ausdrücklich auf die Sperre hinweisen. Kein automatischer Abschluss und keine Prüfbestätigung.
- **Rundmail** über `pruefung_mail_audiences` Gruppen und Funktionen prüfen. Für `mail_draft` Betreff, vollständigen Text, Empfängerkreis und Gruppen zeigen. Ohne Gruppen gilt der gewählte Empfängerkreis wachenweit. Bei unklarem Umfang nachfragen. Nur einen Entwurf speichern. Versand und Terminierung bleiben in der App.
- **Überblick** über `pruefung_station_statistics`, `pruefung_clothing_stock`, `pruefung_shared_stock`, `pruefung_reminder_status` und `pruefung_course_deadlines`. Geteilte Bestände je Wache ausweisen. Geschätzte und gemessene Zeiten unterscheiden. Aus fehlenden Treffern keine Einsatzfreigabe ableiten.
- **Fristen und Ausbildung** über `pruefung_station_deadline_briefing`, `pruefung_training_due_summary` und `pruefung_training_course_summary`. Fehlende oder unvollständige Nachweise gesondert nennen. Keine medizinischen Schlüsse ziehen.

## Vorschau und Bestätigung der acht Wachenaufgaben

| Aufgabe | OAuth für die angegebene Suche | Vorschau | Speichern | OAuth für die Änderung |
| --- | --- | --- | --- | --- |
| my_reply | `pruefung.agenda.read` | `pruefung_prepare_my_reply` | `pruefung_save_my_reply` | `pruefung.agenda.reply` |
| event | `pruefung.events.read` | `pruefung_prepare_event` | `pruefung_save_event` | `pruefung.events.create` |
| event_attendance | `pruefung.events.attend` | `pruefung_prepare_event_attendance` | `pruefung_save_event_attendance` | `pruefung.events.attend` |
| drill | `pruefung.drills.plan` | `pruefung_prepare_drill` | `pruefung_save_drill` | `pruefung.drills.plan` |
| drill_attendance | `pruefung.drills.attend` | `pruefung_prepare_drill_attendance` | `pruefung_save_drill_attendance` | `pruefung.drills.attend` |
| trip | `pruefung.trips.add` | `pruefung_prepare_trip` | `pruefung_save_trip` | `pruefung.trips.add` |
| defect | `pruefung.read` | `pruefung_prepare_defect` | `pruefung_save_defect` | `pruefung.defects.add` |
| mail_draft | `pruefung.mail.draft` | `pruefung_prepare_mail_draft` | `pruefung_save_mail_draft` | `pruefung.mail.draft` |

Für die Gerätesuche über die Kennung dient `pruefung_get_equipment`. Eine bereits eindeutig bekannte Geräte-ID kann direkt für die Vorschau genutzt werden. Für die zulässigen Veranstaltungsgruppen gilt `pruefung.events.create`.

Bei diesen acht Paaren erst nach ausdrücklicher Bestätigung der aktuellen Vorschau speichern. Ausschließlich den unveränderten `review_token` und `confirmed: true` senden. Das Token ist zehn Minuten gültig. Niemals an den Chat ausgeben. Diese Parameter gelten ausschließlich für die acht Zeilen. Die Berechtigung zur Aufgabe hängt zusätzlich von der aktuellen Wache und dem konkreten Datensatz ab.

## Register

- Für Summen `pruefung_member_summary`, für eine nötige Zuordnung `pruefung_list_members` verwenden. Für eine beauftragte Korrektur `pruefung_get_member_for_edit` laden. Namens- oder Funktionsänderung mit vorherigem Wert zeigen und erst nach Bestätigung per `pruefung_update_member` mit geladener Revision speichern. Eine Funktionsbezeichnung vergibt keine Kontorechte.
- Für Fahrzeug und Beladung `pruefung_list_vehicles`, `pruefung_get_vehicle` und `pruefung_list_vehicle_due` verwenden. Vor Änderungen `pruefung_get_vehicle_for_edit` laden. `pruefung_update_vehicle` mit aktueller Revision oder `pruefung_create_vehicle` erst nach Bestätigung aufrufen. Fehlende Angaben weglassen. Nullwerte nur zum ausdrücklich gewünschten Löschen verwenden. Eine Umbenennung kann auch die Standortanzeige verknüpfter Geräte ändern.
