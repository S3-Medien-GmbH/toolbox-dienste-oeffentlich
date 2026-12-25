# Nachrichten

Basisadresse: `https://nachrichten.toolbox.s3-medien.de`

Der Betreiber registriert das aufrufende Tool und vergibt dafür ein eigenes Dienstgeheimnis. Übermitteln Sie bei jedem Aufruf die folgenden Header ausschließlich vom Server:

```http
Authorization: Bearer <Dienstgeheimnis für Nachrichten>
X-Tool-Id: <registrierter Toolschlüssel>
X-User-Access-Token: Bearer <aktuelles Access Token des Benutzers>
```

## Auftrag erstellen

`POST /api/v1/messages` erwartet JSON. Der Wert von `sourceToolId` muss dem registrierten Aufrufer entsprechen. Beispiel mit fiktiven Daten:

```json
{
  "sourceToolId": "beispieldienst",
  "externalReference": "aufgabe-42-erinnerung-1",
  "recipients": [{"address": "beispiel@example.org"}],
  "subject": "Erinnerung an Aufgabe 42",
  "textBody": "Bitte prüfen Sie die offene Aufgabe."
}
```

Mit `scheduledFor` im ISO Zeitformat planen Sie einen späteren Versand. Für Wiederholungen desselben Auftrags behalten Sie die `externalReference` bei. Bei Annahme liefert der Dienst 202 und die Auftragskennung, bei einer erkannten Wiederholung 200. Der Standardkanal ist E-Mail. Web Push setzt zusätzlich die Freigabe der Firma, eine Geräteanmeldung und die Zuordnung jedes Empfängers über `subjectId` und Kontoadresse voraus.

## Status und Termin

| Aufruf | Ergebnis |
|---|---|
| `GET /api/v1/messages/<id>` | Status des eigenen Auftrags und Zustand der Empfänger lesen. |
| `PATCH /api/v1/messages/<id>` | Einen ausstehenden Auftrag mit `{"scheduledFor":"2027-01-08T09:00:00Z"}` verschieben. |
| `DELETE /api/v1/messages/<id>` | Einen ausstehenden Auftrag stornieren. |

## Freigegebenes Firmenpostfach lesen

Für `GET /api/v1/inbox` lässt der Betreiber das Tool zusätzlich als Leser zu. Der Firmenadmin gibt das Postfach für diesen Aufrufer frei. Auch der aktuelle Benutzer benötigt die Freigabe für beide Tools.

Die Antwort enthält unter `items` bis zu 100 Einträge mit `id`, `subject`, `sender`, `receivedAt` und `importedAt`. Ist `next` gesetzt, verwenden Sie für die nächste Seite `?vor=<next.at>&nachId=<next.id>`. Die Einzelabfrage `?id=<Mail-ID>` liefert zusätzlich den Klartext unter `textBody`. Ein ungültiger Cursor ergibt 400, fehlende Freigaben 403 und eine unbekannte Mailkennung 404.

[Zur Schnittstellenübersicht](../dienste-und-schnittstellen.md)

## Rechte des Anbieters

Der Client des Nutzertokens, der registrierte Toolschlüssel und das Dienstgeheimnis müssen demselben Tool zugeordnet sein. Die Plattformverwaltung gibt Anlegen, Statuslesen, Verschieben, Stornieren und Postfachlesen einzeln frei. Für jeden Aufruf müssen Quelltool und Nachrichtendienst für die angemeldete Person aktiv sein. Vor dem späteren Versand eines neuen Auftrags wird die Berechtigung erneut geprüft.
