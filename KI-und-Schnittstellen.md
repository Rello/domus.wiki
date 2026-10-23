<!--
SPDX-FileCopyrightText: 2026 Marcel Scherello
SPDX-License-Identifier: AGPL-3.0-or-later
-->

# KI und Schnittstellen

## Optionale KI-Vorschau für Jahresabrechnungen

Aktivieren Sie die KI-Dokumentprüfung unter Einstellungen → Nextcloud-Integrationscheck im gewünschten persönlichen oder Team-Bereich. Sie ist standardmäßig ausgeschaltet. Nextcloud Assistant, Aufgabenverarbeitung und ein verfügbarer Textanbieter müssen eingerichtet sein.

Bei der Auswahl einer PDF-Datei startet die Vorschau automatisch. Sie zeigt erkannte Einheiten, Belegseiten, Sicherheitshinweise und bearbeitbare Buchungsvorschläge zum Jahresende. Prüfen Sie Einheit, Abrechnungsjahr und Beträge anhand des Originals. Die Vorschau speichert selbst keine Buchung und keine Dokumentzuordnung. Formulare der Gebäudeverwaltung sind von diesem Ablauf ausgenommen.

Die Verarbeitung hängt vom konfigurierten Nextcloud-Anbieter ab. Dessen Datenverarbeitung und Betriebsweise bestimmen, wo die KI-Auswertung erfolgt.

## Schreibgeschützte OCS API

Externe Anwendungen und LLM-Werkzeuge können Einheiten-Stammdaten und die vorhandenen jährlichen Ertragsberechnungen abrufen:

- `GET /ocs/v2.php/apps/domus/api/v1/units`
- `GET /ocs/v2.php/apps/domus/api/v1/units/{id}/revenue`

Bei Nextcloud-Installationen in einem Unterverzeichnis muss dessen Pfad vorangestellt werden. Verwenden Sie ein Nextcloud-Konto mit App-Passwort und die Header `Accept: application/json` und `OCS-APIRequest: true`. Ergebnisse stehen in `ocs.data`.

`X-Domus-Team: Personal` wählt ausdrücklich den persönlichen Bereich; eine Team-ID wählt den berechtigten Team-Bereich. Ohne Angabe gilt die gespeicherte Bereichsauswahl. Die API beachtet die vorhandenen Zugriffsrechte.

Die vollständigen Parameter, Antwortfelder und Fehler sind in der [OpenAPI-Spezifikation](https://github.com/Rello/domus/blob/main/openapi.json) beschrieben. Ertragswerte verwenden die bestehenden Berechnungen der Oberfläche. Fehlende Ausgaben belegen keine Kostenfreiheit; Jahresmieten können zukünftige Monate enthalten. Tilgung, Restschulden und Marktwerte müssen externe Auswertungen ergänzen.
