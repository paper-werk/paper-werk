# Fremdangebote einlesen

Der Workflow `fremdangebot-einlesen-claude` liest das PDF eines Lieferantenangebots mit
Claude und übergibt Kopf und Positionen an paper-werk. Dort vergleicht ein Benutzer
die Angaben mit dem Dokument und setzt „Geprüft“. Schnittstelle und Regeln der
Übernahme stehen in `docs/fremdangebote.md` von paper-werk-app.

## Start

| Eingang | Auslöser |
| --- | --- |
| Upload in paper-werk („Angebot einlesen“, „Erneut einlesen“) | Ereignisregel |
| Dokument in Paperless | Ablauf „Fremdangebot einlesen“, manuell gestartet |

Der Webhook antwortet sofort, weil beide Aufrufer nach fünf Sekunden abbrechen.

## Einrichten

1. **paper-werk:** `manage.py erfassung_rechte` gibt der Gruppe „Belegübernahme“ die
   Rechte für Fremdangebote. Der Dienstbenutzer hinter der Credential „Header Auth
   paper-werk“ gehört in diese Gruppe.
2. **Ereignisregel** in paper-werk (Verwaltung, Ereignisregeln): Ereignis
   „Fremdangebot“, Adresse `http://n8n:5678/webhook/fremdangebot-einlesen-claude`.
3. **n8n:** `fremdangebot-einlesen-claude`, `sub-fremdangebot-einlesen-claude` und
   `sub-fehler-tag` importieren und veröffentlichen. Credentials: „Header Auth
   paper-werk“, „Header Auth paperless“ und „Header Auth Anthropic“ (Header
   `x-api-key`).
4. **Paperless:** Der Ablauf steht im Starterpaket (`workflows.json`), der Tag `Fehler`
   in `tags.json`. Ist Paperless das Archiv, legt `manage.py paperless_einrichten` den
   Dokumenttyp „Fremdangebot“ an.

Eine Projektnummer im Zusatzfeld „Projektnummer“ ordnet das Angebot dem Projekt zu.

## Lesen

`claude-sonnet-5-6` liest die Seiten direkt, ohne eigene Texterkennung, und antwortet
nach einem festen JSON-Schema. Ein Angebot mit einer Seite kostet rund 1 bis 3 US-Cent.
Anweisung und Schema stehen im Knoten „Anfrage bauen“ des Unterworkflows, das Modell im
Knoten „Konfiguration“. `claude-haiku-5-5` las in Versuchen dieselben Zahlen zu einem
Bruchteil der Kosten, kürzte aber einen Firmennamen.

Steht über Positionen eine Zwischenüberschrift ohne Nummer („Dachrinne,
Titanzink:“), kommt sie vor die Bezeichnung jeder Position darunter.

Das vollständige PDF geht an die API von Anthropic und wird auch außerhalb der EU
verarbeitet. Dafür ist ein Auftragsverarbeitungsvertrag nötig.

## Fehler

`fehler-melden` schickt eine Mail. Bei einem Upload steht die Meldung zusätzlich am
Fremdangebot, bei Paperless bekommt das Dokument den Tag `Fehler`.

| Meldung | Ursache |
| --- | --- |
| „Das Dokument ist kein Angebot.“ | Rechnung, Lieferschein oder Prospekt |
| „Das Angebot ist zu lang …“ | Mehr Positionen, als eine Antwort des Modells fasst |
| „Claude hat das Angebot nicht gelesen: …“ | Antwort abgelehnt oder nicht nach Schema; erneut einlesen |
| Status 409 | Das Fremdangebot ist schon geprüft |
| Status 403 | Dem Dienstbenutzer fehlen die Rechte |
