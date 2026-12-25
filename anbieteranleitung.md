# Ein eigenes Tool in der Toolbox anbieten

Diese Anleitung richtet sich an Anbieter eigenständiger Anwendungen. Eine Installation kann mehrere Firmen bedienen. Jede neu freigeschaltete Firma erhält einen eigenen, anfangs leeren Arbeitsbereich. Die Partnerdemo Checkliste zeigt den Ablauf mit einer gemeinsamen Aufgabenliste.

## 1. Zugang einrichten

Vereinbaren Sie einen stabilen Toolschlüssel, Anzeigenamen, Betreiber, Supportkontakt und die HTTPS Adresse. Nennen Sie den Zweck, die benötigten Daten und für jede gewünschte Integration die Funktion in Ihrem Tool. Das Toolbox Team legt den Katalogeintrag und einen eigenen vertraulichen Keycloak Client an. Für mehrere Firmen verwenden Sie denselben Client. Für eine getrennte Testumgebung verwenden Sie eigene Zugangsdaten.

Registrieren Sie die exakte Adresse für Anmeldung, Rücksprung und Abmeldung. Die Partnerdemo verwendet `/api/auth/callback/keycloak` und `/abgemeldet`. Hinterlegen Sie Issuer, Portaladresse, Clientkennung und Secret in der Laufzeitumgebung. Die richtige Portaladresse lautet `https://toolbox.s3-medien.de`. Den Issuer erhalten Sie bei der Einrichtung. Die beiden Adressen haben unterschiedliche Aufgaben.

Beim Öffnen der Kachel startet der Dienst den Authorization Code Flow mit PKCE S256, State und Nonce. Der Callback prüft zunächst die Anmeldung. Der Dienst validiert das Access Token gegen die Schlüssel des vereinbarten Issuers, eigene Audience, Ablauf, Typ und den vereinbarten Client. Nur verifizierte Werte für `sub`, `role` und `kunde_id` verwenden. Der Browser erhält ein hostgebundenes Sitzungscookie. Tokens und Dienstgeheimnisse bleiben auf dem Server. Die Abmeldung beendet die lokale Sitzung und leitet zur zentralen Abmeldung weiter.

### Basisprofil der angemeldeten Person

Fordern Sie beim Login die Scopes `openid profile email` an. Das geprüfte ID Token liefert den Anzeigenamen (`name`), Vorname (`given_name`), Nachname (`family_name`), Mailadresse (`email`) und den Bestätigungsstatus (`email_verified`), soweit die Angaben im Konto hinterlegt sind. Die Plattform ordnet dem Anbieterclient dafür die Client Scopes `profile` und `email` zu. Die Partnerdemo stellt diese Angaben serverseitig über `currentUser()` bereit. Verwenden Sie für die dauerhafte Zuordnung in Ihrer eigenen Datenbank die Benutzerkennung `sub` des vereinbarten Issuers. Name und Mailadresse können sich ändern.

Das Basisprofil gehört zur aktuellen Anmeldung. Für weitere Personen oder Fachdaten verwenden Sie die für Ihr Tool freigegebenen [öffentlichen Schnittstellenbeschreibungen](dienste-und-schnittstellen.md).

## 2. Buchung prüfen und Daten trennen

Vor dem ersten Lesen und vor jeder Änderung fragt der Dienst mit dem aktuellen Access Token die persönliche Freigabe ab. Beispiel für die Partnerdemo:

```http
GET /api/entitlements?tool=partner-demo-checkliste HTTP/1.1
Host: toolbox.s3-medien.de
Authorization: Bearer <Access Token des angemeldeten Benutzers>
```

Nur HTTP 200 mit `{"berechtigt":true,"tool":"partner-demo-checkliste"}` erlaubt den Fachzugriff. Bei fehlender Freigabe oder nicht erreichbarem Portal den Zugriff sperren. Keine dauerhafte positive Antwort in der Sitzung speichern. Für die eigenen Fachrechte bleibt der Anbieter zuständig.

Ordnen Sie jedes Fachobjekt der verifizierten `kunde_id` zu. Auch bei einer einzelnen Objektkennung muss die Datenbankabfrage zusätzlich die Firma enthalten. Eine neue Firma sieht automatisch eine leere Liste. Der Firmenadmin regelt die persönliche Freigabe in der Toolbox.

## 3. Abhängigkeiten vor der Bestellung angeben

Übermitteln Sie dem Toolbox Team pro Abhängigkeit den stabilen Schlüssel des Zieltools, die Einordnung und die betroffene Funktion. In der Plattformverwaltung unter **Toolkatalog → Abhängigkeiten** lässt sich für jedes Zieltool die Auswahl speichern. Die Bestellkachel zeigt die Voraussetzungen mit Anzeigenamen und dem Buchungsstand der aktuellen Firma an.

| Einordnung | Wann verwenden? | Verhalten im Dienst |
|---|---|---|
| Pflicht für den Betrieb | Der Hauptzweck ist ohne das Zieltool unmöglich. Beispiel wäre ein reiner Posteingangsbetrachter, der den Nachrichtendienst benötigt. | Vor dem Einstieg die Voraussetzung für den Benutzer prüfen. Bei fehlender Freigabe den Grund nennen und die Fachfunktion sperren. |
| Optionale Erweiterung | Das Tool bleibt eigenständig nutzbar. Beispiel sind Erinnerungen des Marketingkalenders über Nachrichten. | Nur die betroffene Funktion ausblenden oder mit Hinweis deaktivieren. Die übrigen Funktionen bleiben nutzbar. |
| Keine Abhängigkeit | Das Tool benötigt keine Fachfunktion eines anderen Tools. So ist die Partnerdemo Checkliste eingerichtet. | Die eigene Anmeldung und Freigabe wie üblich prüfen. |

Eine Bestellung erfasst das ausgewählte Tool. Zusätzliche Tools werden separat gebucht. Der Buchungsstand einer Firma und der persönliche Zugriff eines Mitarbeiters sind unterschiedliche Prüfungen. Vor Freischaltung einer Pflichtintegration auch Konfiguration, Dienstregistrierung und Fachrechte mit der Firma klären. Portal und SSO sind gemeinsame Infrastruktur und brauchen keinen eigenen Eintrag als Fachtool.

## 4. Eine vorhandene Schnittstelle nutzen

Im [öffentlichen Verzeichnis der Dienste und Schnittstellen](dienste-und-schnittstellen.md) stehen verfügbare Verträge, zulässige Aufrufer und Einschränkungen. Wählen Sie daraus das Ziel und vereinbaren Sie mit dessen Betreiber die Freigabe für Ihren Toolschlüssel. Ein funktionierender Endpunkt der Benutzeroberfläche allein ist keine Zusage für andere Dienste.

**Beispiel für das Lesen aus dem Firmenpostfach.** Der Betreiber des Nachrichtendienstes registriert das aufrufende Tool, hinterlegt dessen eigenes Geheimnis und erlaubt den Postfachzugriff. Der Firmenadmin schaltet das Postfach für diesen Aufrufer frei. Der Nutzer braucht die Freigaben für Quelltool und Nachrichtendienst. Anschließend erfolgt der Aufruf ausschließlich serverseitig:

```http
GET /api/v1/inbox HTTP/1.1
Host: nachrichten.toolbox.s3-medien.de
Authorization: Bearer <eigenes Dienstgeheimnis für Nachrichten>
X-Tool-Id: <registrierter Toolschlüssel>
X-User-Access-Token: Bearer <aktuelles Access Token des Benutzers>
```

Die Liste liefert bis zu 100 Einträge unter `items` und gegebenenfalls einen Cursor `next`. Die Folgeseite verwendet `vor=<next.at>&nachId=<next.id>`. Mit `?id=<Mail-ID>` kann der freigegebene Aufrufer den Klartext einer einzelnen Nachricht derselben Firma lesen. Ein 403 beendet den Zugriff. Bei 404 keinen Bezug auf fremde Daten offenlegen.

Verwenden Sie eine feste Zieladresse, ein kurzes Timeout und keine automatische Weiterleitung vertraulicher Header. Bei Schreibvorgängen mit Wiederholung den vereinbarten Idempotenzschlüssel beibehalten. Beim Nachrichtenversand dient `externalReference` als stabile Referenz. Bei HTTP 202 ist der Auftrag angenommen. Der endgültige Zustand wird über seine ID abgefragt. Für verzögerte Aufträge muss die Berechtigung auch zum Ausführungszeitpunkt gelten. Die zulässigen Verfahren dafür vereinbaren Sie mit dem Zieldienst. Ein abgelaufenes Benutzertoken eignet sich dafür nicht.

## 5. Eine eigene Schnittstelle bereitstellen

Legen Sie zuerst fest, welche fachliche Operation ein anderes Tool benötigt, welche Daten es mindestens braucht und wer sie abrufen darf. Stellen Sie eine versionierte Route bereit. Ein möglicher Vertrag für einen **neuen, bisher nicht angebotenen** Endpunkt der Checkliste sieht so aus:

| Vertragsfeld | Beispiel |
|---|---|
| Betreiber und Zweck | Betreiber der Checkliste. Ein registriertes Berichtstool liest die Anzahl offener Aufgaben. |
| Methode und Pfad | `GET /api/v1/task-summary`, ohne Firmenparameter |
| Antwort | HTTP 200 mit `{"open":3,"done":5}`. Beide Zahlen sind nichtnegative Ganzzahlen. |
| Aufrufer | Nur vereinbarte Quelltools mit eigenem Dienstnachweis und gültiger Nutzeridentität. Tokenprofil und Audience vorab mit der Plattform vereinbaren. |
| Fachprüfung | Registrierung des Quelltools, aktuelle Freigabe beider Tools, Rolle und eigene Firma vor der Zählung prüfen. |
| Fehler | 401 für ungültige Identität, 403 für fehlende Freigabe, 503 bei nicht prüfbarer Berechtigung. |
| Betrieb | Verantwortliche Kontaktstelle, Zeitlimit, Größenlimit, Version und Änderungen am Vertrag dokumentieren. |

Implementieren Sie den Vertrag im besitzenden Dienst. Trennen Sie die Identität des aufrufenden Tools von der des Benutzers. Binden Sie das Dienstgeheimnis an den zugelassenen Toolschlüssel und die erlaubte Operation. Leiten Sie die Firma aus dem verifizierten Nutzernachweis ab. Stimmen Sie die akzeptierte Audience für fremde Aufrufer ausdrücklich ab. Übernehmen Sie die Header des Nachrichtenvertrags nur, wenn beide Seiten genau dieses Profil implementieren.

Dokumentieren Sie Anfrage, Antwort, Beispiel, Fehlerfälle, Berechtigungen und Ansprechpartner im Dienstrepository. Bei Listen zusätzlich Sortierung, Seitenlimit und Cursor festlegen. Bei Schreiben Wiederholungen und konkurrierende Aufrufe testen. Eine inkompatible Änderung braucht eine neue Version und einen Übergangszeitraum.

## 6. Veröffentlichen und abnehmen

1. Im Repository des Dienstes Vertrag, Tests und Implementierung zusammenführen. Mit zwei Firmen, mehreren Rollen, entzogenem Zugriff, falscher Objektkennung und ausgefallenem Zieldienst testen.
2. Im zentralen Portalrepository den Eintrag in `docs/dienste-und-schnittstellen.md` im selben Release pflegen. Das gilt für Schnittstellen eigener Tools, die weitere Anbieter nutzen oder für die sie sich registrieren lassen können. Dokumentieren Sie eine exklusive Verbindung zwischen zwei bestimmten Tools in den beteiligten Dienstrepositories. Sobald weitere Anbieter zugelassen werden können, nehmen Sie den Vertrag mit seinen Zugangsvoraussetzungen ins öffentliche Verzeichnis auf. Für jedes anbietende Tool eine eigene öffentliche Dokumentationsseite pflegen und aus der Übersicht verlinken. Methode, Zweck, Zugriff, Beispiele und Fehlerfälle aufnehmen. Quellcode, Quellarchive und Verweise auf Implementierungen bleiben privat. Interne Adressen, Secrets und Kundendaten gehören nicht ins öffentliche Verzeichnis.
3. Der vorhandene GitHub Workflow veröffentlicht Änderungen am zentralen Verzeichnis aus `main` im öffentlichen Repository. Der Anbieter prüft dort nach dem Release den Eintrag ohne Anmeldung. Ein neuer interner HTTP Handler allein löst keine Veröffentlichung aus.
4. Eine zweite Firma über die echte Kachel anmelden. Eine Testaufgabe in Firma A anlegen und in Firma B nachsehen. Die Freigabe für A entziehen und mit bestehender Sitzung erneut lesen und schreiben. Für Pflichtabhängigkeiten den gesperrten Betriebszustand testen. Bei einer optionalen Erweiterung muss der Kernablauf weiter funktionieren.

## 7. Anbieterzugang und Schnittstellen freischalten

Für jedes externe Tool richtet die Plattformverwaltung den vertraulichen Client `toolbox-<toolschlüssel>` ein. Die Anwendung braucht die eigene Clientkennung und die Portal Audience im Access Token. Der signierte ausstellungsberechtigte Client (`azp`) muss genau der vereinbarten Clientkennung entsprechen. Ein Anbieter mit mehreren Produkten erhält einen separaten Zugang pro Tool.

Öffnen Sie in der Plattformverwaltung **Toolkatalog → Anbieterzugang**, aktivieren Sie den Zugang und speichern Sie. Anfangs ist ausschließlich die Freigabeprüfung für das eigene Tool möglich. Wählen Sie zusätzliche Rechte einzeln aus, wenn die vereinbarte Funktion sie braucht. Das Firmenverzeichnis benötigt außerdem den eigenen Toolschlüssel im Parameter `tool` und einen Firmenadmin als angemeldete Person.

Der Nachrichtendienst unterscheidet Anlegen, Lesen, Verschieben, Stornieren und Postfachlesen. Neben der Registrierung beim Nachrichtendienst sind die persönliche Freigabe für beide Tools und das jeweilige Schnittstellenrecht erforderlich. Änderungen der Anbieterrechte wirken bei der nächsten Anfrage, auch bei einer laufenden Sitzung. Ein abgeschalteter Anbieterzugang sperrt auch die eigene Freigabeprüfung. Die Verwaltung der Firmenbuchungen und Mitarbeiterplätze bleibt separat.

Beim Öffnen der Kachel startet das Partnerwerkzeug automatisch in einem eigenen Tab. Das gilt auch bei der persönlichen Einstellung „In der Toolbox öffnen“. Für die Abnahme prüfen Sie für zwei Firmen die eigene Freigabe, eine fremde Toolkennung und jeweils eine erlaubte und eine gesperrte Funktion.
