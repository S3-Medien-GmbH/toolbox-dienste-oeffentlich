# Toolbox: Dienste und Schnittstellen für Demonstratoren

Stand: 25.12.2026. Diese Übersicht richtet sich an Frank und alle, die einen
Demonstrator für die Toolbox entwickeln. Sie zeigt, was man verwenden oder
fachlich einplanen kann und wo die verbindlichen technischen Verträge stehen.
Der Stand beschreibt die gesichteten Repositories und Dokumente, keine Prüfung
jeder produktiven Installation. Vor einem Live-Test Freischaltung, Zugang und
aktuelle Bereitstellung mit dem Toolbox-Team klären.

**Wichtig:** Es gibt derzeit noch kein allgemeines zentrales API-Verzeichnis,
Gateway oder universellen Datenaustausch zwischen Tools. Diese Seite ist ein
manuell gepflegter Wegweiser, kein automatisch abfragbarer Dienstkatalog. Ein
vorhandener Endpunkt bedeutet nicht automatisch, dass er als Schnittstelle für
andere Tools freigegeben oder in der jeweiligen Umgebung verfügbar ist.

## Was ein Demonstrator bereits nutzen kann

| Baustein | Wofür? | Zugang und Stand |
|---|---|---|
| Toolbox-Portal | Einstieg über eine Kachel, Tool-Katalog und Freischaltung für Firmen und Nutzer. | Portal: [toolbox.s3-medien.de](https://toolbox.s3-medien.de). Ein Eintrag oder eine Kachel allein gewährt noch keinen Datenzugriff. |
| Zentrale Anmeldung (Keycloak/SSO) | Benutzer melden sich mit ihrem Toolbox-Konto an; ein angemeldeter Nutzer kann ohne erneute Passworteingabe in einen entsprechend eingerichteten Dienst wechseln. | Jeder Dienst benötigt einen eigenen OIDC-Client und eine passende Konfiguration. Nutzeridentität, Rolle und Firmenbindung werden serverseitig geprüft. [Integrationsvertrag](https://github.com/S3-Medien-GmbH/toolbox-service-template/blob/main/docs/INTEGRATION.md#anmeldung-und-autorisierung). |
| Tool-Freigabe / Entitlements | Vor einer geschützten Aktion prüfen, ob Firma und Nutzer für das Tool freigeschaltet sind. | `GET /api/entitlements?tool=<tool-key>` am Portal mit dem Benutzer-Access-Token; nur eine gültige positive Antwort erlaubt den Zugriff. [Vertrag](https://github.com/S3-Medien-GmbH/toolbox-service-template/blob/main/docs/INTEGRATION.md#anmeldung-und-autorisierung). |
| Firmen-Benutzerverzeichnis | Ein Kunden-Admin kann bei Bedarf Personen seiner eigenen Firma auswählen, z. B. für dienstinterne Rollen. | `GET /api/customer-users` am Portal, ausschließlich serverseitig mit dem Token des angemeldeten Kunden-Admins. [Vertrag](https://github.com/S3-Medien-GmbH/toolbox-service-template/blob/main/docs/INTEGRATION.md#benutzer-und-service-spezifische-berechtigungen). |
| Firmenkontext | Anzeige der zum angemeldeten Nutzer gehörenden Firma und eigener Nutzerangaben. | `GET /api/customer-context` am Portal mit gültigem Benutzer-Access-Token; nur der eigene Kontext. [Implementierung](https://github.com/S3-Medien-GmbH/toolbox/blob/main/app/api/customer-context/route.ts). |
| Nachrichtendienst (`nachrichten`) | Ein Tool kann E-Mail-Aufträge einreichen, terminieren, Status abfragen und ausstehende Aufträge verschieben oder stornieren. | Eigener Dienst; Registrierung und eigenes Tool-Secret sowie das Access-Token des Nutzers sind nötig. SMTP ist der erste unterstützte Versandweg. [Nachrichtenvertrag](https://github.com/S3-Medien-GmbH/toolbox-service-template/blob/main/docs/INTEGRATION.md#nachrichten-api-konkreter-dienstvertrag). Andere Provider/Kanäle sind nicht automatisch verfügbar. |
| KI-Chat (`ki`) | Chat über eine Firmenverbindung zu OpenAI, Claude, Gemini oder Mistral. | [Dienst](https://ki.toolbox.s3-medien.de/). Die Browser-API umfasst `POST /api/chat`, `POST /api/connection/models`, `PUT /api/connection`, `DELETE /api/connection` und `GET /api/health`. Der Dienst prüft Sitzung und Toolfreigabe. Verbindungsverwaltung erfordert die Firmenadminrolle. Diese Browserendpunkte sind für die eigene Oberfläche bestimmt. Zwei gesonderte Integrationen für das Projektmanagement stehen unten. |
| Test-Service (`test-service`) | Anmeldung, Firmenbindung und Freischaltung anhand eines einfachen Dienstes nachvollziehen. | [Test-Service-Repository](https://github.com/S3-Medien-GmbH/test-service); tatsächliche Verfügbarkeit und Freischaltung für den Test vorher klären. |
| Partnerdemo Checkliste (`partner-demo-checkliste`) | Lauffähige Vorlage für externe Anbieter. Neue Firmen erhalten getrennte Aufgabenlisten. | [Beispielprojekt mit Quellcode und Startanleitung](https://github.com/S3-Medien-GmbH/toolbox-partner-demo-checkliste) (Zugriff über das Toolbox Team). Für die interaktive Nutzung sind ein eigener Testclient und eine Freigabe je Firma erforderlich. |

### Verträge zwischen Diensten

| Anbieter | Methode und Pfad | Zulässige Nutzung |
|---|---|---|
| Nachrichten | `POST /api/v1/messages`, `GET /api/v1/messages/:id`, `PATCH /api/v1/messages/:id`, `DELETE /api/v1/messages/:id` | Registrierte Dienste können im Benutzerkontext Aufträge anlegen, Status lesen und ausstehende Aufträge verschieben oder stornieren. Eindeutige Quellreferenz für Wiederholungen verwenden. Web Push setzt zusätzliche Firmenfreigabe und Empfängerzuordnung voraus. |
| Nachrichten | `GET /api/v1/inbox`, optional mit `id` oder Cursor | Postfachliste oder Einzelmail. Eigene Dienstregistrierung, Zulassung als Leser, persönliche Freigabe beider Tools und Postfachfreigabe durch den Firmenadmin erforderlich. |
| KI | `POST /api/v1/project-mail-triage`, `POST /api/v1/project-mail-draft` | Spezifisch für das registrierte Projektmanagement. Vorsortierung von Nachrichten und Vorschlag für eine Aufgabe. Erfordert Firmenverbindung und die Freigaben für Projektmanagement, Nachrichten und KI. |
| Portal | `GET /api/project-management-scope` | Spezifisch für das Projektmanagement zur Bestätigung des Firmenkontexts einer berechtigten Plattformverwaltung. |

Die [Anbieteranleitung](https://github.com/S3-Medien-GmbH/toolbox-dienste-oeffentlich/blob/main/anbieteranleitung.md) erklärt Anmeldung, Pflichtabhängigkeiten, optionale Erweiterungen und die Schritte für eigene Schnittstellen.

Der Nachrichtendienst ist **kein allgemeiner Datenaustausch** für Kunden,
Dateien oder beliebige Fachobjekte. Aufträge laufen über `POST /api/v1/messages`;
Details zu Authentifizierung, Feldern und Änderungen stehen nur im oben
verlinkten Vertrag. Erinnerungen und spätere Aufträge benötigen zusätzliche
Prüfungen; der dort beschriebene Stand unterscheidet Marketingkalender und
andere Integrationen.

## Weitere Dienste und mögliche Anknüpfungspunkte

| Tool | Was es fachlich bietet | Für Demonstratoren beachten |
|---|---|---|
| [Marketingkalender](https://github.com/S3-Medien-GmbH/toolbox-marketingkalender) (`marketingkalender`) | Kampagnen, Maßnahmen und Termine planen; Erinnerungen über den Nachrichtendienst. | Ein Dienst mit eigener Oberfläche und eigenen Fach-APIs. Nicht annehmen, dass dessen interne APIs als allgemeiner Integrationsvertrag für fremde Tools freigegeben sind. |
| [Urlaubsplaner](https://github.com/S3-Medien-GmbH/urlaubsplaner) (`urlaubsplaner`) | Abwesenheiten und Personalplanung. Die Arbeitsansicht liegt unter `/`, Firmen-Einstellungen unter `/?ansicht=einstellungen`. Beim Öffnen aus der Toolbox startet der Planer den SSO-Übergang erneut, damit ein Kontowechsel sofort wirksam wird. | Eigene Anwendung und Datenhaltung; vorhandene interne Endpunkte sind keine automatisch freigegebene Schnittstelle für andere Tools. |
| [Kundenmanagement / CRM](https://github.com/S3-Medien-GmbH/toolbox-crm) (`crm`) | Kundenverwaltung und CSV-Import sind im Repository angelegt; weitergehendes CRM ist als gemeinsame Basis vorgesehen. | Der README-Stand und der vorhandene Code weichen beim Umsetzungsstand voneinander ab. Deployment und freigegebene Tool-zu-Tool-API vor Nutzung klären; keine allgemeine CRM-API voraussetzen. |
| [Cloud-Speicher](https://github.com/S3-Medien-GmbH/toolbox-cloud-speicher) (`cloud-speicher`) | Mandantengetrennter Dateizugriff über ausdrücklich freigegebene Bereiche. Arbeitsansicht unter `/`, Firmen-Einstellungen unter `/?ansicht=einstellungen`. | Die vorhandenen Datei-Endpunkte bilden keine allgemein freigegebene Tool-zu-Tool-Schnittstelle. |
| E-Mail → Auftrag (`email-zu-auftrag`) und Wissensmanagement (`wissensmanagement`) | Fachlich vorgesehene weitere Tools. | Planung, keine hier nachgewiesene allgemein nutzbare Schnittstelle. [Fachliche Entscheidung](https://github.com/S3-Medien-GmbH/toolbox/blob/main/docs/decisions/toolbox-business-modules.md). |

Für alle Dienste gilt: Betrieb, Buchung, persönliche Freigabe und Bereitstellung
sind jeweils gesondert zu prüfen. Eine geplante Abhängigkeit ist noch kein
implementierter Schnittstellenvertrag.

## So passt ein Demonstrator in die Toolbox

1. **Zweck und Grenzen festlegen:** Zielgruppe, gezeigten Ablauf, benötigte Daten,
   echte Integrationen und bewusst simulierte Funktionen dokumentieren. Ein Mock
   muss als solcher sichtbar sein; keine erfundenen Dienste als funktionierend
   darstellen. Für Präsentationen möglichst fiktive Daten verwenden.
2. **Eigenständiges Tool vorsehen:** Eigenes Repository und Deployment sowie
   einen stabilen, eindeutigen Tool-Schlüssel festlegen. Das Portal verlinkt das
   Tool über eine Kachel; Fachlogik und Fachdaten bleiben im Dienst.
3. **SSO und Rechte einplanen:** Für eine echte Integration eigenen Keycloak-Client
   verwenden; Benutzer, Rolle und Firmen-ID aus verifizierter Identität ableiten.
   Vor jedem geschützten Zugriff die eigene Tool-Freigabe und zusätzlich die
   fachlichen Rechte prüfen. Eine Kachel oder eine reine UI-Sperre reicht nicht.
4. **Abhängigkeiten prüfen:** Benötigt eine Funktion ein anderes Tool, dessen
   Freigabe serverseitig prüfen. Bei geplanten Aufträgen die Berechtigung zur
   Ausführungszeit erneut prüfen. Unverfügbare Funktionen verständlich erklären.
5. **Daten und Schnittstellen:** Nur freigegebene APIs nutzen; niemals direkt auf
   die Datenbank eines anderen Dienstes zugreifen. Jede Datenabfrage auf die
   verifizierte Firma begrenzen. Secrets und Tokens nicht im Browser, in URLs,
   Logs oder im Repository ablegen.
6. **Oberfläche und Abnahme:** Deutsche Oberfläche; echte Anmelde-, Fehler- und
   Abmeldezustände anzeigen. Fragen, ob eine Statusübersicht gewünscht ist. Den
   tatsächlichen SSO-Einstieg, direkte Aufrufe, fehlende Freigaben und mindestens
   zwei getrennte Firmen prüfen, soweit der Demonstrationsumfang das vorsieht.
7. **Einbindung abstimmen:** Tool-Schlüssel, URL, eigener OIDC-Client, Kacheleintrag
   und Testkunden mit dem Toolbox-Team abstimmen. Produktive Ressourcen oder
   Freischaltungen erst im ausdrücklich beauftragten Umfang einrichten.

Die verbindlichen Details für neue Dienste stehen im [Service-Template](https://github.com/S3-Medien-GmbH/toolbox-service-template), insbesondere im [Integrationsvertrag](https://github.com/S3-Medien-GmbH/toolbox-service-template/blob/main/docs/INTEGRATION.md), im Briefing und in der Abnahmeliste. Diese Übersicht ersetzt keine technischen Verträge.

## Pflege dieser Übersicht

Bei neuen oder geänderten Diensten, Integrationsverträgen, Zugangswegen oder
Verfügbarkeiten wird diese Datei im selben Arbeitsauftrag mitgeprüft und bei
Bedarf aktualisiert. Technische Vertragsdetails bleiben an ihrer jeweiligen
verbindlichen Stelle; hier werden Zweck, Status, Voraussetzungen und Links
nachgeführt. Die Pflicht ist auch im Service-Template verankert. Die [öffentlich lesbare Übersicht](https://github.com/S3-Medien-GmbH/toolbox-dienste-oeffentlich/blob/main/dienste-und-schnittstellen.md) wird bei Änderungen dieser Datei auf `main` automatisch über GitHub Actions aktualisiert. Der Inhalt der Übersicht ist öffentlich; verlinkte private Repositories erfordern weiterhin Zugriff.
