# CHATROOM – PlayStation-Integration (Vorbereitung)

Stand: 8. Dezember 2026

## Ziel

CHATROOM soll als bestehende Website weiterlaufen und – falls Sony eine passende offizielle Schnittstelle und Freigabe erteilt – einen Sprachchat-Zugang auf PlayStation ermöglichen. Gewünschtes Nutzererlebnis:

- PS5-Spieler und PS4-Spieler können gemeinsam in CHATROOM-Sprachräumen sprechen.
- Audio läuft über das an der Konsole verwendete Headset und Mikrofon.
- Stummschalten, Teilnehmerliste und Lautstärke bleiben verfügbar.
- Website-Nutzer auf iPhone, iPad und PC können weiterhin teilnehmen.
- Bestehende Konten, Gruppen, Nachrichten und Rollen bleiben erhalten.

## Wichtige technische Grenze

Eine gewöhnliche Website kann auf PS4/PS5 nicht auf das Systemmikrofon, den Systemton oder den nativen Konsolen-Sprachchat zugreifen. Ein Web-Login, QR-Code oder Kopplungscode würde diese Berechtigung nicht herstellen.

Discords PS5-Sprachchat ist das Ergebnis einer speziellen Zusammenarbeit und Integration mit Sony. Daraus folgt kein öffentlich verfügbares SDK, das CHATROOM einfach übernehmen kann.

Die öffentliche PlayStation-Partners-Seite richtet sich an Spieleentwickler, Publisher, Middleware-Anbieter und akademische Teams. Eine Partnerschaft oder die Registrierung allein garantiert weder Zugang zu einer allgemeinen Sprachchat-API noch eine Freigabe für CHATROOM. Sony muss ausdrücklich bestätigen, ob ein solches Produkt und der gewünschte Anwendungsfall unterstützt werden.

## Plattformen getrennt bewerten

- **PS5:** Zielplattform für eine mögliche offizielle Integration. Erforderlich ist eine von Sony bestätigte technische Lösung und Freigabe.
- **PS4:** Separat prüfen. Eine PS5-Freigabe oder Discord-Funktion bedeutet nicht automatisch PS4-Unterstützung.
- **Web:** Bestehender Web-Sprachchat bleibt der unabhängige Zugang für iPhone, iPad und PC.

## Vorgeschlagene Architektur – erst nach Freigabe umsetzen

1. **CHATROOM-Konto:** Bestehende Anmeldung bleibt bestehen.
2. **Kontoverknüpfung:** Nur einen von Sony dokumentierten OAuth-/Account-Linking-Ablauf verwenden, falls Sony ihn für diesen Zweck bereitstellt. Keine Passwörter oder PSN-Zugangsdaten in CHATROOM abfragen.
3. **Identitätszuordnung:** Serverseitig eine separate, widerrufbare Zuordnung zwischen CHATROOM-Konto und einer von Sony genehmigten Plattformidentität speichern. Nur notwendige IDs und Berechtigungen speichern; Tokens verschlüsseln und nie an Browser-Logs ausgeben.
4. **Sprachraum-Zuordnung:** Eine genehmigte Konsolenintegration muss einen CHATROOM-Sprachraum sicher einer autorisierten Sitzung zuordnen können.
5. **Audio-Transport:** Ausschließlich die von Sony freigegebene Audio-/Voice-Schnittstelle verwenden. Das bestehende WebRTC-System nicht als vermeintlichen PS-Systemaudio-Zugriff ausgeben.
6. **Berechtigungen und Sicherheit:** Gruppenmitgliedschaft, Einladungen, Blockieren, Melden, Stummschalten und Rollen serverseitig prüfen. Verknüpfungen müssen jederzeit widerrufbar sein.
7. **Kompatibilität:** PS5 und PS4 getrennt testen; keine Unterstützung anzeigen, bevor Sony-Freigabe und echte Gerätetests vorliegen.

## Vor einer Implementierung von Sony schriftlich klären

- Ist ein eigenständiger plattformübergreifender Sprachchat-Dienst wie CHATROOM überhaupt zulässig?
- Gibt es eine offizielle API/SDK für Drittanbieter-Sprachräume und Konsolen-Mikrofon-/Headset-Audio?
- Sind PS5 und PS4 unterstützt? Falls ja, welche Mindest-Systemsoftware und Einschränkungen gelten?
- Welche Anforderungen gelten für PSN-Authentifizierung, Datenschutz, Moderation, Kinderschutz, Sicherheit und Datenaufbewahrung?
- Ist eine Firmen-/Studio-Registrierung, ein Vertrag, ein NDA oder ein genehmigtes Konsolenprodukt erforderlich?
- Welche Testgeräte und Zertifizierungen sind erforderlich?

## Nächste Schritte

1. Projektbeschreibung und gewünschtes Nutzererlebnis fertigstellen.
2. Gemeinsam mit einem Erziehungsberechtigten prüfen, wer eine mögliche geschäftliche/vertragliche Anfrage an Sony stellen darf. Keine Alters- oder Identitätsangaben umgehen.
3. Über das offizielle PlayStation-Partners-Portal anfragen, ob Sony diesen konkreten Drittanbieter-Voice-Chat-Anwendungsfall unterstützt.
4. Erst nach einer konkreten schriftlichen technischen Antwort einen Adapter, eine Authentifizierung oder Konsolen-Audiofunktionen implementieren.

## Status

- [x] Anforderungen und Plattformziele dokumentiert
- [x] Grenzen einer normalen Website dokumentiert
- [x] PS4 und PS5 als getrennte Prüfziele festgehalten
- [x] Sicherheits- und Datenschutzanforderungen festgehalten
- [ ] Sony bestätigt eine geeignete offizielle Schnittstelle
- [ ] Berechtigung/Vertrag und technische Unterlagen liegen vor
- [ ] Konsolen-Adapter implementiert und auf echten Geräten getestet

**Wichtig:** Bis die offenen Punkte geklärt sind, bleibt CHATROOM eine Website mit Web-Sprachchat. Es wird keine funktionierende PlayStation-Verbindung behauptet oder durch einen bloßen „Verbinden“-Button vorgetäuscht.
