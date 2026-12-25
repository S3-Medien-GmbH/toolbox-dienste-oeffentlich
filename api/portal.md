# Toolbox Portal

Basisadresse: `https://toolbox.s3-medien.de`

Alle drei Lesezugriffe erfolgen vom Server des registrierten Tools mit `Authorization: Bearer <Access Token des angemeldeten Benutzers>`. Die Firma ergibt sich aus der verifizierten Identität. Die [Anbieteranleitung](../anbieteranleitung.md) beschreibt, wie der Dienst über die zentrale Anmeldung das passende Token erhält.

## Persönliche Freigabe prüfen

`GET /api/entitlements?tool=<toolschlüssel>` prüft die Buchung und den persönlichen Zugriff. Vor jedem geschützten Fachzugriff ist genau eine positive Antwort für den angefragten Schlüssel erforderlich.

```json
{"berechtigt": true, "tool": "partner-demo-checkliste"}
```

Auch bei HTTP 200 kann `berechtigt` den Wert `false` haben. 401 bedeutet, dass der Nutzernachweis abgelehnt wurde. Bei einem unbekannten oder für die Firma unsichtbaren Schlüssel liefert der Dienst 404. Bei Fehlern oder Zeitüberschreitung bleibt der Zugriff gesperrt.

## Aktuellen Firmenkontext lesen

`GET /api/customer-context` liefert für einen angemeldeten Mitarbeiter oder Firmenadmin `kundeId`, `kundeName`, `userId`, `userName` und `userEmail`. Name und Mailadresse des Benutzers können leer sein (`null`). Die Antwort eignet sich etwa für die Anzeige der aktuell geöffneten Firma. Die fachliche Freigabe prüfen Sie separat.

## Benutzer für ein Tool auswählen

`GET /api/customer-users?tool=<toolschlüssel>` setzt den Nutzernachweis eines Firmenadmins und eine aktive Buchung des angegebenen Tools voraus. Verwenden Sie für die Auswahl den vereinbarten Toolschlüssel. Die Antwort ist ein Array mit `id`, `name`, `email`, `enabled` und `rolle` der aktiven, für dieses Tool berechtigten Personen der Firma. Eine leere Auswahl ergibt `[]`. Ein ungültiger Schlüssel ergibt 400, eine fehlende Buchung 403.

[Zur Schnittstellenübersicht](../dienste-und-schnittstellen.md)

## Rechte externer Clients

Ein registrierter Anbieter darf die persönliche Toolfreigabe nur für seinen eigenen Schlüssel prüfen. Firmenkontext und Benutzerverzeichnis erfordern getrennte, ausdrücklich aktivierte Anbieterrechte und die persönliche Toolfreigabe. Beim Benutzerverzeichnis ist genau ein Parameter `tool` mit dem eigenen Schlüssel erforderlich. Ein gültiger Nutzernachweis ohne die erforderliche Anbieterberechtigung liefert 403.
