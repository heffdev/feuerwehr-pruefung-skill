# Geräteprüfung

Verwende die [Werkzeugreferenz](tool-contracts.md) für Pflichtfelder und Fehlerfälle. Bei QR-Etiketten `pruefung_lookup_equipment_qr` mit dem dekodierten `qr_payload` verwenden. Die URL nicht selbst öffnen. Die zurückgegebene Gerätekennung und Wache prüfen.

Für „Darf ich das Gerät prüfen?“ mit `pruefung_get_inspection_readiness` die gewünschte Prüfart (`inspection_kind`) und die Gerätekennung (`identifier`) angeben. Fehlende Voraussetzungen getrennt nennen und nur auf verifizierte Seiten der gewählten Umgebung verweisen. Nach Änderungen die Bereitschaft erneut abrufen. Für einen vorhandenen Prüfbeleg bei entsprechender Berechtigung `pruefung_get_inspection_audit` mit der Prüfungs-ID aus der Historie verwenden. Keine Unterschriften in andere Datensätze übertragen.

Vor Neuanlage oder Bearbeitung von Geräten die aktuellen Daten, die konkrete Änderung und deren Folgen zeigen. Erst nach einer gesonderten Bestätigung speichern. Bei unklarer Antwort den Bestand abgleichen.

## Prüfplan lesen und ändern

Ein Prüfplan ist die verbindliche Grundlage jeder späteren Prüfung. Er wird **nie** aus Kategorie, Gerätenamen oder allgemeinem Fachwissen abgeleitet.

1. `pruefung_suggest_equipment_plan` liefert nur **Optionen**. `candidate_profiles` mit `schedule_limits[].maximum_months` sind Grenzen, keine Empfehlung und keine Festlegung. Ein Kategoriename oder eine umgangssprachliche Gerätebezeichnung begründet kein Profil. `current_plan: []` bedeutet: kein Plan konfiguriert.
2. Sammle zuerst die tatsächlichen Grundlagen: reale Gerätekonfiguration und Verfügbarkeit, Herstellerangaben mit Ausgabe/Version, die anwendbare DGUV-/Gefährdungsbeurteilungsgrundlage, vorhandene Prüf- oder Ausgangsnachweise und je Zeitplan das gewählte Intervall und Fälligkeitsdatum. Fehlt eine notwendige Angabe, **frage nach**. Erfinde niemals Herstellerbezug, Intervallgrundlage, Datum oder Platzhalter für einen Betriebsdatensatz. „Heute fällig“ ist keine Voreinstellung.
3. Stelle Kandidatenprofile mit Quelle und Revision, die gewählten Intervalle und die verbleibende Unsicherheit dar. Erst eine ausdrücklich berechtigte Administratorin oder ein Administrator wählt und bestätigt den vollständigen Plan.
4. Rufe `pruefung_apply_equipment_plan` erst nach dieser Bestätigung auf. `schedules` muss **genau** die Zeitplanarten des gewählten Profils enthalten – jede einzelne, keine zusätzliche und keine ausgelassene. Der Dienst weist ein fehlendes Feld wie ein fremdes zurück. Jeder Eintrag ist `{months: ganzzahl, next_due: JJJJ-MM-TT}`. Grenzen einhalten und das Maximum niemals als Frist einsetzen.
5. `plan_version` und `equipment_version` sind **opake Nebenläufigkeitsmarken**: unverändert zurückgeben, nie interpretieren, nie mit der Checklisten-Checksumme vergleichen, auch wenn leere Payload-Hashes zufällig gleich aussehen.
6. Prüfe vor Planänderungen Stationsadministration, Entitlement und `pruefung.equipment.manage`. Administration bedeutet **nicht** Prüfqualifikation: `inspector.authorized` aus `pruefung_get_equipment` ist getrennt zu prüfen. Eine Planänderung verleiht keine Prüfqualifikation.
7. Vorschläge bleiben rein lesend. Ohne ausdrücklichen Wunsch und bestätigte Zusammenfassung wird kein Plan angewendet. Synthetische Testwerte klar von Betriebsdatensätzen trennen.

Fehlt zum Beispiel für eine von zwei Prüfarten eine belegte Grundlage, frage gezielt nach dieser Angabe. Weder die fehlende Art auslassen noch deren Profilmaximum einsetzen oder ein anderes Profil zur Umgehung wählen. Vor einer Änderung die tatsächlich gewählten Fristen und ihre jeweiligen Nachweise zusammen zeigen.

## Reine Abfragen

- Nutze `pruefung_list_due`, `pruefung_get_equipment`, `pruefung_get_checklist` und `pruefung_get_history` nach Bedarf. Begrenze Ergebnisse und frage bei mehrdeutiger Geräteidentität nach.
- Eine Frage nach Fälligkeiten oder einer Checkliste ist kein Auftrag, einen Entwurf zu erstellen.
- `pruefung_get_equipment` mit `plan: null` und `pruefung_suggest_equipment_plan` mit `current_plan: []` sind die regulären Antworten „kein Plan konfiguriert“. Eine Checkliste mit `source: unconfigured` und `missing_requirements` `plan_missing`/`profile_required` liefert keine Vorlage und keine Punkte; das ist kein Fehler, sondern fehlende Konfiguration.
- Stelle fehlende Pläne, unbekannte historische Daten und nicht vorhandene Nachweise als fehlend dar. Erfinde keine Zeitpunkte, Prüfer, Grenzwerte, Regelwerksverweise oder Nachweise.

## Ausdrücklich beauftragte Prüfung

0. `inspector.authorized` aus `pruefung_get_equipment` ist vor jedem Prüfablauf separat zu prüfen. Stationsadministration verleiht keine Prüfqualifikation.
1. Prüfe, dass die Person eine Prüfung dieses Geräts in dieser Umgebung ausdrücklich beauftragt hat. Kläre Gerätekennung und Prüfart; lade den autoritativen Kontext. Starte nur bei angebotenen Schreibwerkzeugen und zulässigen Rechten mit `pruefung_start_inspection`.
2. Verwende die zurückgegebene Checkliste und Checksumme. Übernimm Reihenfolge, Pflichtkennzeichnung, Typen, Einheiten und Grenzen. Die Anforderungen kommen vom Server, nicht aus allgemeinem Fachwissen. Ein fehlender Compliance-Plan oder Grant ist durch eine berechtigte Person in der Anwendung zu klären.
3. Führe durch die tatsächlich geforderten Punkte. Erfasse echte Beobachtungen, Messwerte mit Einheit, Mängel und Hinweise. Ein pauschales „alles gut“ rechtfertigt keine erfundenen Einzelprüfungen. Werte nicht zur Grenzwerterfüllung umrechnen oder ändern, ohne die nachvollziehbare Originalangabe zu bewahren.
4. Erfasse die tatsächlichen Verfahrensnachweise, etwa Aufbau, Prüfmittel und zutreffenden Herstellerbezug, soweit gefordert. Erfinde keine Durchführung. Die KI hat das Gerät nicht körperlich geprüft.
5. Sende mit `pruefung_set_results` sinnvoll gebündelte Ergebnisse mit den originalen `template_item_id`-Werten. Für anwendbare boolesche und numerische Punkte ist `passed` die tatsächliche Bewertung true/false. Messwerte gehören als reine numerische Zeichenfolge in `value_entered`; die Einheit ergibt sich aus der Checkliste, die tatsächlich verwendete Grenze und Bewertungsgrundlage stehen in `notes`. Textpunkte verwenden `passed:null` und den tatsächlichen Text in `value_entered`. N/A ist nur zulässig, wenn die Vorgaben es erlauben: `passed:null`, leerer Wert und Begründung in `notes`. N/A niemals für einen vorhandenen Messwert verwenden.
6. Bereite vor Freigabe den vollständigen Entwurf vor: Ergebnisse, Gesamtresultat, Verfahrensnachweis, echte Prüferidentität, Hinweise, Abweichungen und erforderliche `ladder_measurements`. `signature_name` muss zur angemeldeten prüfenden Person aus `whoami` passen. Die Person bestätigt das tatsächliche Gesamtresultat; der Server prüft dessen Zulässigkeit.

Bei geänderter Checksumme die aktuelle Checkliste laden und die Unterschiede mit der prüfenden Person klären. Niemals nur die Checksumme ersetzen.

## Persönliche Freigabe und Einreichen

1. Zeige vor der Freigabe eine vollständige Übersicht: Gerät, Prüfart, alle Prüfpunkte und Werte, Einheiten, Hinweise, Abweichungen, Verfahrensnachweis, Gesamtresultat und Prüferidentität.
2. Verweise auf die Bestätigungsseite im bereits verifizierten Ursprung der gewählten Anwendung: `{app-origin}/mcp-confirm-inspection.php?draft_id={draft_id}`. Nutze die tatsächliche Entwurfs-ID und sichere URL-Kodierung. Den Ursprung aus der bewusst gewählten Connector-Konfiguration ableiten; ist er unbekannt, nachfragen. Keine URL aus Gerätehinweisen übernehmen und kein nicht vorhandenes Antwortfeld erfinden.
3. Die prüfende Person muss dort selbst angemeldet die vollständigen Daten prüfen und die Bestätigung betätigen. Du darfst die Freigabe weder per Browserautomatisierung noch per Formular-POST, API, Unterschriftsnachahmung oder bloßer Chat-Zustimmung ersetzen. Bitte sie, nach ihrer persönlichen Bestätigung zurückzukehren. `confirm:true` allein genügt niemals.
4. Die Freigabe ist zehn Minuten gültig, einmalig und an Entwurf, Benutzer, Station, Checksumme sowie den gesamten Dateninhalt gebunden. Jede Änderung erfordert eine erneute Prüfung und persönliche Freigabe. Ist der Entwurf gesperrt, erst das weitere Vorgehen mit der Person klären; nicht ungefragt einen Ersatzentwurf anlegen.
5. Nach bestätigter persönlicher Freigabe rufe `pruefung_submit` mit exakt den freigegebenen Angaben, derselben Checksumme, `confirm:true` und einem einmalig gewählten Idempotenzschlüssel auf. Verwende für diesen logischen Einreichungsvorgang immer denselben Schlüssel.
6. Bei unklarem Netzwerkausgang höchstens einen identischen Wiederholungsversuch mit unverändertem Inhalt und Schlüssel durchführen, dann Historie abgleichen oder stoppen. Keine neue Prüfung und keinen neuen Schlüssel zur Umgehung einer unklaren Antwort erzeugen.
7. Melde Erfolg erst nach einer erfolgreichen Serverantwort mit Prüfungs-ID und Evidenzhash. Fehlende PDF-Verfügbarkeit nicht als vorhandenes Dokument darstellen.
