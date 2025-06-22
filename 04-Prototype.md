


https://github.com/user-attachments/assets/a15dedf8-1fef-4b6c-9937-546c70fa9e71






# Anleitung und Test-Szenario zur Camping-App
Hier sind die Zugangsdaten für den Test:

Benutzer: [CampConnect@mail.com](mailto:CampConnect@mail.com)

Passwort: Camping!

## Startseite (Home)
Nach dem Login befinden Sie sich auf der Startseite. Hier finden Sie einen Schnellfilter, mit dem Sie nach dem Namen eines Campingplatzes, einem Maximalpreis oder einem Stadtnamen suchen können.
Aktuell sind 7 Campingplätze in der App verfügbar:
1.	Campingplatz Alpenblick
•	Adresse: Alpenstraße, 83734 Hausham, Germany
•	Stadt: Hausham
2.	Campingplatz Schliersee
•	Adresse: Westerbergstraße 27, 83727 Schliersee, Germany
•	Stadt: Schliersee
3.	Waldcamp Tegernsee
•	Adresse: Waldweg 8, 83703 Gmund am Tegernsee, Germany
•	Stadt: Gmund am Tegernsee
4.	Camp am Wank
•	Adresse: Parkplatz, Wankbahnstraße 2, 82467 Garmisch-Partenkirchen, Germany
•	Stadt: Garmisch-Partenkirchen
5.	Naturcamp Chiemsee
•	Adresse: Chiemseestraße 10, 83233 Bernau am Chiemsee, Germany
•	Stadt: Bernau am Chiemsee
6.	Campingplatz Sonnenwald
•	Adresse: Aschheim, 85609 Aschheim, Germany
•	Stadt: Aschheim
7.	Strandcamping Waging
•	Adresse: a. See 1, 83329 Waging am See, Germany
•	Stadt: Waging am See

## Erweiterte Suche & Detailansicht
Für eine detailliertere Suche können Sie oben rechts auf den Filter-Button klicken. Dort öffnet sich eine erweiterte Suchmaske mit folgenden Kategorien:
* Preis: Dient als Maximalwert. Ergebnisse werden erst angezeigt, sobald ein Wert eingegeben wird.
* Standort: Hier kann gezielt nach einer Stadt gesucht werden.
* Eigenschaften: Ermöglicht die Suche nach vorgefertigten Stichwörtern.

Wenn Sie auf eines der Angebote klicken, gelangen Sie zur Detailansicht. Dort sehen Sie ein Bild der aktuellen Lokation, wobei zukünftig eine Bildergalerie eingefügt wird. Direkt unter dem Bild wird die Anzahl der verfügbaren Stellplätze angezeigt. Darunter finden Sie auf den ersten Blick vier Hauptkategorien: Stromanschluss, Sanitäranlagen, WLAN und Tierfreundlichkeit.
Weiter unten folgt ein ausführlicher Text zur gesamten Ausstattung des Platzes. Im Anschluss werden die aktuell verfügbaren Stellplätze mit ihren Namen oder Nummern aufgelistet. Zukünftig könnte hier eine Karte der Anlage angezeigt werden, auf der die Lage des jeweiligen Stellplatzes markiert ist. Am Ende der Seite finden Sie Kommentare von früheren Besuchern.
## Buchungsprozess
Durch einen Klick auf einen Stellplatz gelangen Sie zum Bezahlvorgang. Hier müssen Sie noch die An- und Abreisedaten eintragen, woraufhin der Gesamtpreis automatisch berechnet wird. Ein Hinweistext informiert darüber, dass eine Buchung für maximal 9 Personen möglich ist. (Diese vereinfachte Lösung wurde für die erste Version gewählt und wird zukünftig noch angepasst.)
Da keine echte Bankverbindung hinterlegt ist, wird durch den Klick auf „Bezahlen“ die Buchung lediglich in der App bestätigt und unter dem Menüpunkt „Meine Reisen“ gespeichert.
## Meine Reisen & Bewertungen
Im Bereich „Meine Reisen“ können Sie Ihre Buchungen einsehen und einen Kommentar zum besuchten Platz für andere Nutzer verfassen. Um einen Kommentar zu veröffentlichen, muss eine Sterne-Bewertung von 1 bis 5 abgegeben werden.
## Entdecken
Unter dem Punkt „Entdecken“ können Sie die Campingplätze nach zwei spezifischen Eigenschaften filtern. Diese Methode wurde gewählt, da ein Multi-Dropdown-Menü technisch nicht umsetzbar war. Oben rechts gelangen Sie auch von hier aus zur erweiterten Suchmaske.
## Profil
Im Profil haben Sie folgende Möglichkeiten:
•	Profil bearbeiten: Ändern Sie Ihre persönlichen Daten.
•	Eigenen Stellplatz anbieten: Diese Funktion dient aktuell nur als Testkonzept, um zu zeigen, wie Privatpersonen zukünftig vielleicht ihre Garage oder einen anderen Platz anbieten könnten.
•	Ausloggen: Melden Sie sich von Ihrem Konto ab.


# Zukünftige und Fehlende Implementierungen der Camping-App
## 1. Personenanzahl & Preislogik: Vereinfachter Ansatz wegen technischer Grenzen
Aktuell wird die Anzahl der mitreisenden Personen lediglich über einen Hinweistext (max. 9 Personen) dargestellt, anstatt über ein echtes Eingabefeld oder eine dynamische Preisberechnung.

Grund: Adalo erlaubt keine komplexe mathematische Logik mit variablen Multiplikatoren. Ein Beispiel verdeutlicht das Problem:
Wenn ein Stellplatz pro Nacht 40 € kostet und eine Person mit einem Aufschlag (z. B. 9 %) berechnet wird, müsste man bei mehreren Personen rechnen:
→ 40 € × (1 × 1,09) = 43,60 €
→ bei 5 Personen = 40 € × (5 × 1,09) = 218 €
Solche Rechnungen sind mit Adalo aktuell nicht zuverlässig umsetzbar – daher wurde ein fixer Preis pro Nacht eingeführt, ohne automatische Anpassung nach Personenzahl.

## 2. Filterung nach Datum: Nicht realisierbar mit Adalo-Logik
Eine der größten Einschränkungen ist die fehlende Verfügbarkeitsprüfung auf Basis von Datum. Zwar können An- und Abreisedaten in der App eingetragen werden, doch es erfolgt keine echte Prüfung, ob der Stellplatz in diesem Zeitraum bereits gebucht ist.

Grund: Um eine solche Funktion abzubilden, müsste man für jeden einzelnen Tag und jeden Stellplatz eine Verfügbarkeitsregel in der Datenbank anlegen. Das wäre extrem aufwendig und mit Adalo nicht skalierbar umsetzbar. Zudem gibt es kein echtes Abrechnungssystem, das gebuchte Zeiträume blockiert – der Stellplatz bleibt auch nach „Bezahlung“ sichtbar und buchbar.

## 3. Eingeschränkte Filterfunktionen (kein Multi-Dropdown möglich)
Geplant war ursprünglich ein Multi-Dropdown-Menü, mit dem Nutzer mehrere Eigenschaften gleichzeitig filtern können (z. B. „WLAN + tierfreundlich + unter 30 €“).
Aktueller Stand: Es kann immer nur ein Kriterium gewählt werden.

Grund: Adalo unterstützt keine komplexen Kombinationen mehrerer Filter gleichzeitig. Die Filterlogik beschränkt sich auf einfache ODER-Verknüpfungen.

## 4. Keine echten Zahlungen möglich
Auch wenn der Button „Bezahlen“ existiert, führt dieser nicht zu einem echten Zahlungsdienstleister wie PayPal oder Stripe.

Grund: Die Integration von Bezahlsystemen über Adalo war zum Testzeitpunkt nicht zuverlässig möglich. Es fehlten Funktionen wie automatische Preisberechnung, sichere Weiterleitungen und Zahlungsbestätigung. Eine Buchung wird deshalb lediglich als „getätigt“ in der App gespeichert – ohne rechtliche oder finanzielle Verbindlichkeit.

## 5. Fehlende interaktive Karten & Lagepläne
In der Detailansicht der Stellplätze wird aktuell nur ein statisches Bild des Campingplatzes angezeigt. Eine interaktive Karte mit den genauen Stellplatzpositionen ist nicht enthalten.

Grund: Adalo unterstützt keine dynamischen Karten-Plugins oder eigene Lageplan-Komponenten. Eine spätere Umsetzung wäre denkbar mit einer individuell programmierten Lösung oder durch den Wechsel zu einer Plattform mit Karten-API-Support.

## 6. Eingeschränkte Community-Funktionen
Zwar können Nutzer Bewertungen mit Sternen abgeben und Kommentare schreiben, aber weiterführende Community-Funktionen wie Foto-Uploads, Antworten auf Rezensionen oder Nutzerprofile fehlen.

Grund: Die Community-Komponenten in Adalo sind funktional stark begrenzt. Eine Erweiterung wäre nur durch externe Tools oder individuelle API-Integrationen möglich.


