# Werkzeugreferenz für Geräte und Prüfungen

Diese Anleitung behandelt die Geräte- und Prüfwerkzeuge. Die im verbundenen Client tatsächlich entdeckten Werkzeuge und Schemas sind maßgeblich. Clientpräfixe bei Werkzeugnamen sind möglich. Keine eigenen REST-Endpunkte oder Verwaltungswerkzeuge erfinden.

## Lesewerkzeuge

`station_id` ist bei stationsgebundenen Aufrufen eine autorisierte positive ganze Zahl; bei mehreren Mitgliedschaften ausdrücklich auswählen. `identifier` ist die Gerätekennung, 2–50 Zeichen aus Buchstaben, Ziffern, Bindestrich oder Unterstrich, beginnend mit Buchstabe oder Ziffer.

| Werkzeug | Argumente | Antwort verwenden für |
|---|---|---|
| `pruefung_whoami` | keine | Aktuelle Person (`user.full_name`), Mitgliedschaften, Scopes und Entitlement; keine Schreibfreigabe allein daraus ableiten |
| `pruefung_list_due` | optional `station_id`, `within_days` 0–365, `category`, `limit` 1–50, `offset` | Fällige Geräte; begrenzt paginieren, Kategoriecode aus dem Kontext verwenden |
| `pruefung_get_equipment` | `identifier`; optional `station_id` | Gerät, Plan oder `plan:null`, Berechtigung und historischer Kontext |
| `pruefung_get_inspection_readiness` | `identifier`, optional `station_id` und je nach Schema `inspection_kind` | `ready`, `blockers`, Prüfart und verfügbare Vorschläge. Offener Anlass vor eindeutiger Fälligkeit. |
| `pruefung_get_checklist` | `identifier`; optional `station_id`, `inspection_kind` | Autoritative Legacy-/Compliance-Checkliste einschließlich Checksumme, Metadaten und Anforderungen |
| `pruefung_get_history` | `identifier`; optional `station_id`, `limit` 1–50 | Historische Prüfungen und vorhandene Evidenzhashes; kein `offset`-Argument |
| `pruefung_list_equipment_categories` | keine | Gültige Kategoriecodes und Bezeichnungen für Anlagen; `legacy_interval_months` ist nur ein Altbestands-Standard, kein Prüfplan oder Compliance-Intervall |
| `pruefung_suggest_equipment_plan` | `identifier`; optional `station_id` | Nur lesend: `candidate_profiles` mit Profil, Quelle/Revision und `schedule_limits[]`, `current_plan`, `equipment_version`, `plan_version`; `plan_version` ist eine opake Marke |

`candidate_profiles` und `schedule_limits[].maximum_months` sind Optionen und Grenzen, keine Empfehlung und keine Festlegung. Ein Kategoriename oder Gerätename begründet kein Profil. `current_plan: []` und `plan: null` bedeuten „kein Plan konfiguriert“.

Prüfarten je nach Schema und Profil sind `regular`, `load`, `initial`, `event`, `special`, `main` und `general`. Historische Zeitstempel oder Nachweise können fehlen; fehlende Daten nicht ergänzen. Ein lesbares Legacy-Template garantiert keinen für eine neue Compliance-Prüfung gültigen Plan.

## Schreibwerkzeuge

Nur verfügbar, wenn der Server Schreibfunktionen aktiviert und der angemeldete Zugang den passenden Scope besitzt: `pruefung.write` für Prüfentwürfe, `pruefung.equipment.manage` für Geräte- und Planverwaltung. Aktuelle Mitgliedschaft, Rolle, Qualifikation, Grant, Entitlement und Compliance werden unabhängig geprüft. Die Geräteabfragen der Tabelle benötigen `pruefung.read`. Andere Aufgaben haben eigene Zugriffsrechte.

### `pruefung_start_inspection`

Gerätekennung `identifier` angeben. Ohne ausdrückliche Prüfart `inspection_kind` nur weglassen, wenn das Schema dies erlaubt. Optional sind `station_id` und `client` als Objekt. Erzeugt nur einen Entwurf, keine abgeschlossene Prüfung. Die Antwort liefert `draft_id`, `expires_at` und `checklist` mit `checksum` sowie den anzuwendenden Punkten.

Bei unterstützten Verbindungen enthält `defaults` die Prüfart, `plan_context`, den optionalen `setup_suggestion` und die optionale `scope_item_id`. Eine Vorgabe der Wache hat Vorrang. Den Aufbau erst nach Bestätigung als tatsächlich durchgeführt dokumentieren.

### `pruefung_set_results`

Erforderlich: `draft_id`, `results` als Array. Jeder Ergebnisdatensatz nutzt die vom Server gelieferte `template_item_id` und die vorgesehenen Felder `passed` (true/false/null), `value_entered` (Zeichenfolge), `notes` (Zeichenfolge). Typ und Werte gemäß Checkliste erfassen; unbekannte IDs nicht erfinden.

- Anwendbare boolesche Punkte: `passed:true` oder `passed:false`; tatsächliche Mängel in `notes` beschreiben.
- Anwendbare numerische Punkte (`value`/`measurement`): ebenfalls die tatsächliche Bewertung true/false; `value_entered` enthält nur die Zahl als Zeichenfolge (Dezimalpunkt oder -komma), keine Einheit im Zahlenfeld. Einheit gemäß Checkliste nennen; die tatsächlich angewandte Grenze und Bewertungsgrundlage müssen in `notes` stehen. Ein Messwert mit `passed:null` wäre N/A und wird abgelehnt.
- Textpunkte: `passed:null` und nichtleerer tatsächlicher Text in `value_entered`.
- Zulässiges N/A bei Nicht-Textpunkten: `passed:null`, `value_entered:""` und eine tatsächliche Begründung in `notes`; keinen vorhandenen Messwert als N/A kennzeichnen.

Zusätzliche vorbereitete Angaben: `result`, `procedure_evidence`, `signature_name`, `notes`, `ladder_measurements` als Objekt und `language` (`de`/`en`). Die nötigen Messfelder ergeben sich aus den konkreten Anforderungen; keine generische Messstruktur erfinden. Alle erforderlichen Daten vor der Freigabe speichern.

Gesamtresultate: `ok`, `monitor`, `repair`, `retired`. Ein ausgefallener Pflichtpunkt kann eine strengere Entscheidung erfordern. Ein „reparieren“-Ergebnis nicht wählen, wenn die anwendbaren Regeln Aussonderung verlangen.

Prüfe `outstanding` und `warnings`. `confirmation_url` ist der Link zur persönlichen Prüfung, kein Freigabestatus. Bei neuen Verbindungen kann der bestätigte Aufbau schon ohne Gesamtresultat gespeichert werden. Für reine Ergänzungen ist `results: []` zulässig. `scope_notes` bleibt bei einer Neuberechnung erhalten. Bei `scope_summary.mode` sind `pending`, `automatic` und `manual` möglich. Bei `review_required` erst die Prüfperson entscheiden lassen, dann mit `scope_action: "keep"` den eigenen Text behalten oder mit `scope_action: "refresh"` ersetzen. Keine Textantwort im selben Aufruf mitschicken.

### Geräteverwaltung

Diese Werkzeuge verlangen `pruefung.equipment.manage`, Schreibzugriff und den serverseitigen Schreibschalter. Bei OAuth dürfen auch für die Gerätepflege eingeteilte Kräfte Geräte anlegen und bearbeiten. Planänderungen bleiben der Wachenverwaltung vorbehalten. Für eine Fahrzeugzuordnung den Ablauf zur Beladung im Wachendienst verwenden. Sie verleihen **keine** Prüfqualifikation.

- `pruefung_create_equipment`: nur `category_code` erforderlich; optional `identifier` (sonst generiert), Hersteller, Modell, Seriennummer, Daten, Fahrzeug, Fach, Notizen. Legt weder Prüfung noch Plan an.
- `pruefung_update_equipment`: `identifier` und die aktuelle `equipment_version` aus `pruefung_get_equipment` sind Pflicht; veraltete Versionen werden abgelehnt. Kategorie und Kennung sind unveränderlich.
- `pruefung_apply_equipment_plan`: siehe unten.

### `pruefung_apply_equipment_plan`

Pflicht: `identifier`, `equipment_version`, `plan_version`, `profile`, `manufacturer_reference`, `schedule_basis`, `availability` (`present`/`missing`), `schedules`. Optional je Profil: `event_due`, `manufacture_year`, `belt_type`, `manufacturer_end_of_life`, `material`, `ladder_parts`.

- `schedules` muss **genau** die Zeitplanarten des gewählten Profils enthalten, jede einzelne. Der Dienst lehnt ein fehlendes Feld wie ein fremdes ab (`invalid_parameter`, `parameter: schedules`); jede Art ist `{months: ganzzahl, next_due: JJJJ-MM-TT}` und muss die eigene, belegte Intervallgrundlage dieser Art abbilden. `schedule_limits[].maximum_months` ist je Art die Obergrenze (Beispiel `sectional`: regular 12, load 24). Grenzen nicht überschreiten, das Maximum niemals als Frist einsetzen und keine Art weglassen – ohne Grundlage für eine Art wird der Plan nicht angewendet.
- `plan_version` und `equipment_version` unverändert übernehmen. Änderungen an Gerät oder Plan entwerten den Vorschlag (`equipment_changed`, `plan_changed`): neu laden und erneut bestätigen lassen.
- `manufacturer_reference` und `schedule_basis` sind tatsächlich belegte Angaben, keine Platzhalter. Ohne Herstellerangabe und Gefährdungsbeurteilung nicht aufrufen.
- Beispiel `sectional` (Steckleiter): `schedule_limits` regular 12 / load 24, also sind **beide** Arten Pflicht. Zulässig ist genau `{regular:{months:12,next_due:…}, load:{months:24,next_due:…}}`, und nur wenn beide Fristen je eigene belegte Grundlagen haben. `{regular:…}` allein wird mit `invalid_parameter` abgewiesen. Ohne Belastungsgrundlage wird `load` erfragt und der Plan bis dahin nicht angewendet – nicht auf 24 gesetzt, nicht weggelassen und kein Profilwechsel, um die Pflicht zu umgehen.
- `invalid_parameter` mit `parameter: schedules` heißt: die Menge der Zeitplanarten stimmt nicht mit dem Profil überein – fehlende und zusätzliche Arten werden gleich behandelt. `parameter: schedules.<art>` heißt: `months` oder `next_due` fehlt bzw. hat den falschen Typ.
- Mögliche Fehler: `forbidden_role`, `feature_unavailable`, `plan_changed`, `equipment_changed`, `invalid_parameter`, `tier_limit_reached`.

Wenn das Schema `setup_templates` anbietet, kann die Stationsverwaltung je zulässiger Prüfart einen Text für den Aufbau hinterlegen. Weggelassene Einträge bleiben bei gleicher Bauart erhalten. Ein leerer Text schaltet den Vorschlag ab, `null` stellt den Standard wieder her. Auch dafür den vollständigen Plan samt Vorlagenänderung vorlegen und ausdrücklich bestätigen lassen.

### `pruefung_list_inspection_drafts`

Nur lesend. Gleiche Berechtigungen wie beim Verwerfen. Bei mehreren Wachen `station_id` angeben. Optional nach `identifier` und `inspection_kind` filtern. `status` ist standardmäßig `open`, nur auf Wunsch `expired`. Pro Seite standardmäßig 10 Treffer, höchstens 50. Bei vorhandenem `next_offset` diesen als `offset` mit denselben Filtern übernehmen.

Die Antwort enthält `station_name` und die Liste `drafts` mit `draft_id`, `identifier`, `inspection_kind`, `created_at`, `updated_at` und `saved_items`. Nur eigene verwerfbare Prüfentwürfe sind sichtbar. Die ID intern für die Vorschau verwenden. Die Suche liefert keine Bestätigungsversion.

### `pruefung_discard_inspection_draft`

- Voraussetzung sind `pruefung.write`, aktives Schreibrecht, Rolle Prüfer oder Admin und aktuelle Beauftragung für Gerät und Prüfart. Auch Admins können nur eigene Entwürfe verwerfen. Die Wache ergibt sich aus dem Entwurf.
- Nur `draft_id` liefert `discarded: false`, `preview` und `discard_version`. Die Vorschau enthält `station_name`, `identifier`, `inspection_kind`, `created_at` und `saved_items`.
- Nach Bestätigung dieselbe `draft_id`, `confirm: true` und die unveränderte `discard_version` senden. Nur `discarded: true` bedeutet Erfolg. Änderungen machen die Vorschau ungültig.
- Auch abgelaufene eigene Entwürfe ohne Unterschriftsnamen, Freigabe, Einreichung und Nachweise sind zulässig. Keine Sammellöschung. Es gibt keinen Ersatzaufruf auf älteren Servern.

### Persönliche Freigabe

Nur die vom Werkzeug gelieferte `confirmation_url` mit geprüftem Anwendungshost, Pfad und Entwurfs-ID anzeigen. Keinen Freigabelink konstruieren. Die Person bestätigt selbst mit ihrer Anwendungssitzung. Es gibt kein MCP-Werkzeug zum Erzeugen dieser Freigabe. Keine automatisierte Anmeldung oder Bestätigung durch den Agenten.

### `pruefung_submit`

Erforderlich: `draft_id`, `result`, `procedure_evidence`, `signature_name`, `confirm`, `checklist_checksum`, `idempotency_key`. Optional: `language`. Die übrigen vollständigen Prüfdaten wurden zuvor im Entwurf gespeichert und sind Teil der Freigabebindung. Die wiederholten Felder müssen exakt zum freigegebenen Entwurf passen.

- `confirm:true` drückt die Absicht aus, ersetzt aber keine serververifizierte persönliche Freigabe.
- `checklist_checksum`: unverändert aus der autoritativen Checkliste, maximal 64 Zeichen.
- `idempotency_key`: für diesen Einreichungsvorgang einmalig erzeugen, z. B. UUID, maximal 64 Zeichen; bei unklarem Ausgang mit demselben Inhalt wiederverwenden.
- `procedure_evidence`: tatsächlicher erforderlicher Verfahrensnachweis, kein Gesprächstranskript.
- `signature_name`: tatsächlicher vollständiger Name der angemeldeten prüfenden Person.

Erfolg enthält `inspection_id`, `result`, `next_due`, `evidence_sha256` und `pdf_available`. Nur vorhandene Daten berichten. Die Evidenzversiegelung und die atomare Speicherung erfolgen serverseitig.

## Umgang mit Ablehnungen

| Situation / mögliche Codes | Verhalten |
|---|---|
| `station_required` | Nach autorisierter Station fragen |
| `station_not_found`, `equipment_not_found` | Kennung und eigene Stationswahl klären; keine fremden Geräte enumerieren |
| `insufficient_scope`, `forbidden_role`, `no_authorization` | Stoppen, nötige Rechte/Qualifikation erklären; keine alternativen Zugangsdaten suchen |
| `plan_missing`, `profile_required` | Plan fehlt bzw. Profil nicht gewählt; berechtigte Person muss ihn mit belegten Grundlagen pflegen |
| `plan_changed`, `equipment_changed` | Vorschlag veraltet; neu laden, Werte erneut bestätigen lassen |
| `feature_unavailable` | Geräteverwaltung serverseitig nicht aktiv; stoppen, nicht umgehen |
| `confirmation_required` | Vollständige Daten erneut persönlich im ersten System bestätigen lassen |
| `checklist_changed` | Anforderungen neu laden, Unterschiede prüfen, erneut freigeben lassen |
| `draft_expired`, `draft_not_found`, `already_submitted` | Status/Historie klären, nicht blind neuen Entwurf einreichen |
| `procedure_evidence_required`, `value_out_of_range`, `mandatory_item_failed`, `retire_required`, `invalid_results` | Tatsächliche Angaben und konkrete Anforderungen prüfen; keine Werte zur Annahme erfinden |
| Entitlement-/Abrechnungsfehler | Berechtigte Person auf Kontoverwaltung verweisen; Abfragen nutzen, soweit erlaubt |
| `rate_limited` | Wartehinweis respektieren, keine parallelen Wiederholungen zur Umgehung |

Dies ist keine abschließende Liste. Ein unbekanntes oder nicht angebotenes Werkzeug darf nicht durch direkte Endpunktaufrufe ersetzt werden. Bei unklarem Fehler die konkrete Aktion stoppen und einen bereinigten Fehlerbericht anbieten.
